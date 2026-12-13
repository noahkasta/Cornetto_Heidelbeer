# Nachweis: Lint-Gate blockiert fehlerhafte Commits

**Datum:** 13.12.2026
**Durchgeführt von:** Noah Wagner (gemeinsam mit Leo Bürger und Simon Horn per Bildschirmfreigabe)
**Einrichtung des Gates:** Simon Horn, siehe [AI-LOG-horn](AI-LOG-horn.md)

## Aufbau

| Datei | Aufgabe |
|---|---|
| [`eslint.config.mjs`](../../eslint.config.mjs) | `@typescript-eslint/no-explicit-any` und `@typescript-eslint/no-unused-vars` als `error` |
| [`package.json`](../../package.json) | gemeinsamer Befehl `npm run lint` (`eslint .`), Husky über `"prepare": "husky"` |
| [`.husky/pre-commit`](../../.husky/pre-commit) | führt vor jedem Commit `npm run lint` aus |
| [`.github/workflows/lint.yml`](../../.github/workflows/lint.yml) | gleicher Check in GitHub Actions bei Push und Pull Request |

Der Hook blockiert, weil ESLint bei einem Verstoß der Stufe `error` mit Exit-Code 1 endet. Husky bricht den Commit dann ab. Warnungen würden nicht blockieren, deshalb stehen beide Regeln auf `error`.

## Testablauf

Eine temporäre Datei `app/utils/lint-test.ts` mit zwei absichtlichen Verstößen wurde gestaged und committet. Vor und nach dem Commit-Versuch wurde mit `git log --oneline -1` geprüft, ob ein neuer Commit entstanden ist. Anschließend wurde die Datei korrigiert und erneut committet.

| | Inhalt von `lint-test.ts` | Erwartet | Ergebnis |
|---|---|---|---|
| Fehlerfall | `const unusedVariable: any = 'test'` | 2 Fehler, Commit blockiert | 2 Fehler, `husky - pre-commit script failed (code 1)`, Exit-Code 1, kein neuer Commit |
| Erfolgsfall | `export const lintTestValue = 42` | keine Fehler, Commit läuft durch | keine Fehler, Exit-Code 0, Commit `aa86cd6` |

### Fehlerfall

```
$ git log --oneline -1
1e66a33  AI log, reflection and cross-review

$ git commit -m "test: absichtlich fehlerhafter Commit"

> lint
> eslint .

app/utils/lint-test.ts
  1:7   error  'unusedVariable' is assigned a value but never used. Allowed unused vars must match /^_/u  @typescript-eslint/no-unused-vars
  1:23  error  Unexpected any. Specify a different type                                                   @typescript-eslint/no-explicit-any

✖ 2 problems (2 errors, 0 warnings)

husky - pre-commit script failed (code 1)
Exit-Code: 1

$ git log --oneline -1
1e66a33  AI log, reflection and cross-review
```

Der Commit-Hash ist vor und nach dem Versuch gleich. Der Commit wurde also tatsächlich nicht angelegt.

![Fehlerfall: Commit wird blockiert](assets/lint-gate-fehlerfall.png)

Vollständiges Log: [lint-gate-fehlerfall.txt](assets/lint-gate-fehlerfall.txt)

### Erfolgsfall

```
$ git commit -m "test: Lint-Gate Erfolgsfall mit korrigierter Testdatei"

> lint
> eslint .

[main aa86cd6] test: Lint-Gate Erfolgsfall mit korrigierter Testdatei
 1 file changed, 1 insertion(+)
 create mode 100644 app/utils/lint-test.ts
Exit-Code: 0

$ git log --oneline -2
aa86cd6 test: Lint-Gate Erfolgsfall mit korrigierter Testdatei
1e66a33  AI log, reflection and cross-review
```

![Erfolgsfall: Commit läuft durch](assets/lint-gate-erfolgsfall.png)

Vollständiges Log: [lint-gate-erfolgsfall.txt](assets/lint-gate-erfolgsfall.txt)

## Hinweise

- In beiden Logs erscheint zusätzlich eine `ExperimentalWarning` von Node.js (ein ESLint-Plugin wird per `require()` als ES-Modul geladen). Das ist eine Laufzeitwarnung von Node, kein Lint-Fehler, und hat keinen Einfluss auf den Exit-Code. In den Auszügen oben ist sie ausgelassen, in den vollständigen Logs enthalten.
- Die Testdatei wurde nach dem Test im nächsten Commit wieder entfernt.
- Ein Pre-Commit-Hook lässt sich lokal mit `git commit --no-verify` umgehen. Deshalb läuft derselbe Check zusätzlich in GitHub Actions.
