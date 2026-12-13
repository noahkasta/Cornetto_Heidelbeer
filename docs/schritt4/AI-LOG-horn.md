# AI-LOG – Simon Horn

**Projekt:** Cornetto Heidelbeer  
**Aufgabe:** Schritt 4 – AI-Workflow & Dokumentation  
**Verantwortungsbereich:** ESLint, Qualitäts-Gate und Cross-Review

---

## Eintrag 1 – Einrichtung von ESLint und Husky

- **Datum:** 13.12.2026
- **Tool:** ChatGPT
- **Prompt:**

  > Simon – Linter konfigurieren, Aufgabe B:
  >
  > - ESLint oder Biome passend zum bestehenden Nuxt-/Vue-Projekt einrichten.
  > - Mindestens eine Regel gegen any beziehungsweise fehlende Typen und eine gegen typische Code-Smells konfigurieren, beispielsweise unbenutzte Variablen.
  > - Verstöße als Fehler behandeln und einen gemeinsamen Lint-Befehl bereitstellen.
  > - Optional einen TypeScript-Check ergänzen. Jeder behebt anschließend bestehende Fehler in seinem eigenen Bereich.
  > - Jede Person – Aufgaben C und D:
  >   - Eine eigene Datei unter docs/schritt4/AI-LOG-\<nachname>.md führen, mit mindestens drei echten Einträgen.
  >   - Je Eintrag dokumentieren: Datum, Tool, wörtlicher Prompt, Zweck, Übernommen, Korrigiert/Abgelehnt und Prüfmethode.
  >   - Eine konkrete Projektstelle nennen, die bewusst selbst ohne KI erstellt wurde, einschließlich Begründung.
  >   - Alle drei Reflexionsfragen selbst beantworten, jeweils ungefähr 80–150 Wörter. Das sind bei euch insgesamt neun Einzelantworten.
  >
  > Testing und Cross-Review:
  > - Simon prüft Leo: Funktion der Erweiterung und dazugehöriges AI-Log.

  Zusätzlich wurden das bestehende Projekt als ZIP-Datei und die offizielle Aufgabenstellung als PDF bereitgestellt.

- **Zweck:** Eine zum bestehenden Nuxt-/Vue-Projekt passende ESLint-Konfiguration entwickeln und ein automatisches Qualitäts-Gate einrichten, das fehlerhaften Code vor einem Commit erkennt.

- **Übernommen:** Die Verwendung von ESLint in Kombination mit dem offiziellen Nuxt-ESLint-Modul. Außerdem wurden die Regeln `@typescript-eslint/no-explicit-any` und `@typescript-eslint/no-unused-vars` als Fehler konfiguriert. Für die automatische Überprüfung vor einem Commit wurde Husky eingerichtet. Ein gemeinsamer Lint-Befehl wurde in der `package.json` ergänzt.

- **Korrigiert/Abgelehnt:** Die ursprünglich vorgeschlagene Einrichtung funktionierte nicht unmittelbar. Insbesondere der standardmäßig generierte Husky-Hook und die fehlende automatisch generierte Nuxt-ESLint-Konfiguration mussten in weiteren Schritten korrigiert werden.

- **Prüfmethode:** Ausführung von `npm run lint` und Durchführung eines absichtlich fehlerhaften Git-Commits. Beide konfigurierten ESLint-Regeln wurden im abschließenden Test erfolgreich ausgelöst.

---

## Eintrag 2 – Fehlerbehebung beim Husky Pre-Commit-Hook

- **Datum:** 13.12.2026
- **Tool:** ChatGPT
- **Prompt:** Ausschließlich ein Screenshot der Terminal-Ausgabe, ohne zusätzlichen Text. Die relevanten Fehlermeldungen lauteten:

  ```
  fatal: pathspec 'app/utils/lint-test.ts' did not match any files

  npm error Missing script: "test"

  husky - pre-commit script failed (code 1)
  ```

- **Zweck:** Herausfinden, weshalb der Pre-Commit-Hook den Commit blockiert, obwohl noch keine ESLint-Regelverletzungen angezeigt werden.

- **Übernommen:** Die Änderung des Befehls in `.husky/pre-commit` von `npm test` zu `npm run lint`. Zusätzlich wurde die Erstellung einer temporären TypeScript-Testdatei über PowerShell vorgeschlagen.

- **Korrigiert/Abgelehnt:** Der standardmäßig von Husky eingerichtete Befehl `npm test` wurde ersetzt, da im Projekt kein entsprechendes Test-Script vorhanden war. Der erste blockierte Commit wurde nicht als gültiger Nachweis für das ESLint-Qualitäts-Gate gewertet, weil die Blockierung nicht durch einen Lint-Fehler verursacht wurde.

- **Prüfmethode:** Erneute Ausführung von `git commit` und Kontrolle der Terminal-Ausgabe. Der Pre-Commit-Hook führte anschließend tatsächlich ESLint aus. Dabei wurde allerdings ein weiteres Konfigurationsproblem sichtbar.

---

## Eintrag 3 – Analyse der fehlenden Nuxt-ESLint-Konfiguration

- **Datum:** 13.12.2026
- **Tool:** ChatGPT
- **Prompt:** Ausschließlich ein Screenshot der Terminal-Ausgabe, ohne zusätzlichen Text. Die zentrale Fehlermeldung lautete:

  ```
  Error [ERR_MODULE_NOT_FOUND]:
  Cannot find module '.nuxt/eslint.config.mjs'
  ```

  In der Ausgabe wurde außerdem ESLint 10.17.0 als installierte Version angezeigt.

- **Zweck:** Die Ursache dafür identifizieren, dass ESLint trotz Installation und eingerichtetem Pre-Commit-Hook den Quellcode nicht überprüfen konnte.

- **Übernommen:** Die Analyse, dass die eigene ESLint-Konfiguration eine automatisch von Nuxt generierte Datei importiert, die zu diesem Zeitpunkt nicht vorhanden war. Als Lösung wurden die Überprüfung der Moduleinbindung in `nuxt.config.ts` und die erneute Generierung der Nuxt-Konfiguration mit `npx nuxt prepare` vorgeschlagen.

- **Korrigiert/Abgelehnt:** Der bisherige Commit-Test wurde erneut nicht als gültiger Nachweis akzeptiert, da ESLint aufgrund eines Konfigurationsfehlers abbrach. Ein möglicher Wechsel auf ESLint 9 wurde ebenfalls vorgeschlagen. Ob ein Versionskonflikt tatsächlich die Ursache war, konnte anhand der Fehlermeldung nicht eindeutig festgestellt werden.

- **Prüfmethode:** Überprüfung der generierten Dateien im `.nuxt`-Verzeichnis und anschließende Kontrolle mit `Test-Path .nuxt/eslint.config.mjs`.

---

## Eintrag 4 – Generierung der fehlenden Konfigurationsdatei

- **Datum:** 13.12.2026
- **Tool:** ChatGPT
- **Prompt:** Ausschließlich ein Screenshot des geöffneten `.nuxt`-Verzeichnisses in Visual Studio Code. Auf dem Screenshot waren die generierten Nuxt- und TypeScript-Dateien sichtbar, jedoch keine `eslint.config.mjs`.

- **Zweck:** Überprüfen, ob die benötigte ESLint-Konfigurationsdatei tatsächlich fehlt oder lediglich an einer falschen Stelle gesucht wurde.

- **Übernommen:** Die Überprüfung der automatisch generierten Konfiguration sowie die erneute Ausführung von `npx nuxt prepare`. Zusätzlich wurde der PowerShell-Befehl `Test-Path` verwendet, um die Existenz der benötigten Datei eindeutig zu überprüfen.

- **Korrigiert/Abgelehnt:** Die fehlende Datei wurde nicht manuell im `.nuxt`-Verzeichnis erstellt. Stattdessen wurde die automatische Generierung durch Nuxt verwendet, da es sich bei diesem Verzeichnis um generierte Projektdateien handelt.

- **Prüfmethode:**

  ```
  npx nuxt prepare
  Test-Path .nuxt/eslint.config.mjs
  ```

  Tatsächliches Ergebnis:

  ```
  True
  ```

  Anschließend wurde `npm run lint` ausgeführt. ESLint konnte den Quellcode erfolgreich überprüfen und meldete einen bestehenden Fehler in `useMyProgram.ts`.

---

## Eintrag 5 – Behebung einer redundanten Variablenzuweisung

- **Datum:** 13.12.2026
- **Tool:** ChatGPT
- **Prompt:** Ausschließlich ein Screenshot der ESLint-Ausgabe, ohne zusätzlichen Text. Die Fehlermeldung lautete:

  ```
  app/composables/useMyProgram.ts

  67:9 error The value assigned to 'stored' is not
  used in subsequent statements
  no-useless-assignment

  1 problem (1 error, 0 warnings)
  ```

- **Zweck:** Den bestehenden Lint-Fehler analysieren und beheben, ohne die Funktionalität der Speicherung von Sessions im persönlichen Programm zu verändern.

- **Übernommen:** Die vorgeschlagene Entfernung der überflüssigen Initialisierung der Variable `stored`.

  Vorher:

  ```typescript
  let stored: unknown = []
  ```

  Nachher:

  ```typescript
  let stored: unknown
  ```

  Die ursprüngliche Initialisierung war überflüssig, da der Variable sowohl im `try`- als auch im `catch`-Block ein neuer Wert zugewiesen wird.

- **Korrigiert/Abgelehnt:** Auf eine Deaktivierung der ESLint-Regel wurde verzichtet. Stattdessen wurde die Ursache des Fehlers direkt im Quellcode behoben. Die bestehende Fehlerbehandlung sollte dabei erhalten bleiben.

- **Prüfmethode:** Beim späteren Test des Qualitäts-Gates wurde das gesamte Projekt erneut durch ESLint überprüft. Dabei wurden ausschließlich die beiden absichtlich erzeugten Fehler in der temporären Testdatei angezeigt. Der ursprüngliche Fehler in `useMyProgram.ts` trat nicht mehr auf.

  Ein zusätzlicher manueller Funktionstest der Speicherung und Wiederherstellung von Sessions ist separat zu dokumentieren.

---

## Eintrag 6 – Vorbereitung der Git-Commits

- **Datum:** 13.12.2026
- **Tool:** ChatGPT
- **Prompt:**

  > ok wie machen wir jetzt weiter

  Anschließend wurde ein Screenshot der Ausgabe von `git status` bereitgestellt.

- **Zweck:** Den aktuellen Projektstand überprüfen, die für Aufgabe B relevanten Änderungen identifizieren und die nächsten Schritte für die Versionierung planen.

- **Übernommen:** Die Aufteilung der weiteren Arbeit in einen abschließenden Lint-Check, einen Nachweis des Qualitäts-Gates, die Vorbereitung eines Git-Commits und die Erstellung eines separaten AI-LOGs für Schritt 4.

  Folgende Dateien wurden als relevant für Aufgabe B identifiziert:

  - `nuxt.config.ts`
  - `package.json`
  - `package-lock.json`
  - `eslint.config.mjs`
  - `.husky/pre-commit`
  - `.github/workflows/lint.yml`
  - `app/composables/useMyProgram.ts`

- **Korrigiert/Abgelehnt:** Anstelle eines pauschalen `git add .` wurde das gezielte Hinzufügen der relevanten Dateien vorgeschlagen. Dadurch soll verhindert werden, dass unbeabsichtigte Änderungen oder die temporäre Testdatei in den regulären Commit gelangen.

- **Prüfmethode:** Manuelle Überprüfung der Ausgabe von `git status`. Die geänderten und neu erstellten Konfigurationsdateien waren sichtbar. Der erfolgreiche reguläre Commit und Push sind noch separat zu bestätigen.

---

## Eintrag 7 – Erfolgreicher Test des ESLint-Qualitäts-Gates

- **Datum:** 13.12.2026
- **Tool:** ChatGPT
- **Prompt:** Ausschließlich der hochgeladene Screenshot `TestAusgabe.png`, ohne zusätzlichen Text. Der Screenshot zeigte die Ausgabe eines absichtlich fehlerhaften Git-Commits.

- **Zweck:** Nachweisen, dass die beiden für Aufgabe B eingerichteten ESLint-Regeln tatsächlich greifen und Regelverstöße als Fehler statt als Warnungen behandelt werden.

- **Übernommen:** Das vorgeschlagene Testverfahren mit einer temporären TypeScript-Datei unter `app/utils/lint-test.ts`.

  Inhalt der Testdatei:

  ```typescript
  const unusedVariable: any = 'Test'
  ```

  Dieser Code verletzt absichtlich beide konfigurierten ESLint-Regeln.

  Verwendete Befehle:

  ```powershell
  Set-Content app/utils/lint-test.ts "const unusedVariable: any = 'Test'"
  git add app/utils/lint-test.ts
  git commit -m "test: verify lint quality gate"
  ```

- **Korrigiert/Abgelehnt:** Die vorherigen fehlgeschlagenen Commit-Versuche wurden nicht als gültiger Nachweis gewertet, da sie durch ein fehlendes npm-Script beziehungsweise eine fehlende Konfigurationsdatei verursacht wurden. Erst die tatsächliche Erkennung der beiden Regelverstöße wurde als erfolgreicher Linter-Test gewertet.

- **Prüfmethode:** Durchführung eines absichtlich fehlerhaften Git-Commits und Kontrolle der ESLint-Ausgabe.

  Tatsächliches Ergebnis:

  ```
  1:7   error  'unusedVariable' is assigned a value but never used.
               @typescript-eslint/no-unused-vars

  1:23  error  Unexpected any. Specify a different type.
               @typescript-eslint/no-explicit-any

  2 problems (2 errors, 0 warnings)
  ```

  Beide Regeln wurden erfolgreich ausgelöst. Der Screenshot dokumentiert, dass ESLint im Rahmen des Commit-Vorgangs ausgeführt wurde und beide Verstöße als Fehler erkannte.

  Die abschließende Husky-Meldung beziehungsweise der Exit-Code ist auf dem vorhandenen Screenshot nicht sichtbar und kann durch einen zusätzlichen Terminal-Nachweis ergänzt werden.

### Screenshot des Qualitäts-Gates

![Nachweis des ESLint-Qualitäts-Gates](assets/lint-gate-test.png)

---

## Bewusst ohne KI umgesetzte Projektstelle

**Projektstelle:** [Eigenständig erstellte Projektstelle ergänzen]

**Umsetzung:** [Beschreiben, welcher konkrete Code oder welche technische Lösung selbstständig erstellt wurde.]

**Begründung:** [Erklären, weshalb bei dieser Projektstelle bewusst auf KI-Unterstützung verzichtet wurde.]

---

## Zusammenfassung des AI-Einsatzes

ChatGPT wurde hauptsächlich zur technischen Einrichtung des ESLint-Qualitäts-Gates, zur Analyse von Fehlermeldungen und zur Unterstützung bei der Fehlerbehebung eingesetzt.

Die vorgeschlagenen Lösungen mussten mehrfach anhand der tatsächlichen Projektumgebung überprüft werden. Insbesondere die Einrichtung von Husky und die Generierung der Nuxt-ESLint-Konfiguration funktionierten nicht unmittelbar.

Durch die wiederholte Überprüfung der Terminal-Ausgaben konnte zwischen Konfigurationsfehlern und tatsächlichen Lint-Fehlern unterschieden werden. Der abschließende Test zeigte, dass sowohl die Verwendung von `any` als auch eine unbenutzte Variable zuverlässig als Fehler erkannt wurden.

Die Erstellung und Zusammenfassung dieses AI-LOGs wurde ebenfalls durch ChatGPT unterstützt. Die dokumentierten technischen Ergebnisse basieren auf den tatsächlich bereitgestellten Terminal-Ausgaben.