# AI-LOG – Noah Wagner

**Projekt:** Cornetto Heidelbeere
**Aufgabe:** Schritt 4 – AI-Workflow & Dokumentation
**Verantwortungsbereich:** Aufgabe B – Blockierung und Nachweis des Lint-Gates, Zusammenführen der Reflexionen im README


---

## Eintrag 1 – Abgleich von Aufgabenstellung und Repo-Stand

- **Datum:** 13.12.2026
- **Tool:** Claude (Claude-Desktop-App, Zugriff auf den lokalen Projektordner)
- **Prompt:**

  > Ich habe ein neues Assignment. Kannst du mir helfen zu verstehen, was noch zu tun ist? Im Nachhinein bräuchte ich auch deine Hilfe bei der Umsetzung. Im PDF steht die Aufgabe und hier ist mein Aufgabenteil:
  > Blockierung und Nachweis, Aufgabe B:
  >
  > - Den Lint-Befehl als Pre-Commit-Hook oder CI-Check integrieren.
  > - Für einen einfachen, eindeutigen Nachweis würde ich einen Pre-Commit-Hook wählen: Ein fehlerhafter Commit muss tatsächlich scheitern.
  > - Gemeinsam den Fehlerfall und anschließend den erfolgreichen Fall durchführen; Screenshot oder Log sichern.
  > - Die individuell geschriebenen Reflexionen im README zusammenführen, mit erkennbaren Namen.
  >
  > Der Stand sollte auch der letzte sein und auch schon einen großteil der Aufgabe beinhalten.
  > Lass uns also erst einmal besprechen was noch zu tun ist.

  Zusätzlich wurde die Aufgabenstellung (PDF) nachgereicht.

- **Zweck:** Herausfinden, welche Teile von Aufgabe B nach Simons Einrichtung des Linters schon erledigt sind und was für meinen Teil noch fehlt.

- **Übernommen:** Die Liste der offenen Punkte: Husky war bei mir lokal nicht aktiv (`node_modules` veraltet, `core.hooksPath` nicht gesetzt), `.github/workflows/lint.yml` war eine leere Datei, `docs/schritt 4/assets` war eine leere Datei statt eines Ordners (der Screenshot aus Simons AI-LOG fehlte dadurch), der Ordnername wich mit Leerzeichen von `docs/schritt4/` aus der Aufgabenstellung ab, und im README fehlten meine Reflexionsantworten und die gemeinsame Schlussbemerkung.

- **Korrigiert/Abgelehnt:** Die erste Analyse entstand, bevor das PDF vorlag, und stützte sich nur auf das Repo und Simons AI-LOG. Erst mit dem PDF ließ sich prüfen, welche Dateinamen und welche Ordnerstruktur verlangt sind.

- **Prüfmethode:** Abgleich mit dem Abschnitt „Abgabe“ im PDF. Nach `npm install` lokal geprüft: `git config core.hooksPath` liefert `.husky/_`, der Hook ist also aktiv.

---

## Eintrag 2 – Prüfen, ob `npm run lint` fehlerfrei durchläuft

- **Datum:** 13.12.2026
- **Tool:** Claude (Claude-Desktop-App)
- **Prompt:**

  > Wie kontrolliere ich denn, ob der npm run lint cmd grün durchläuft

  Folgeprompt: die Terminal-Ausgabe von `npm run lint` (eine `ExperimentalWarning` von Node.js) ohne weiteren Text.

- **Zweck:** Bevor der Hook getestet wird, muss der bestehende Code fehlerfrei durch ESLint laufen, sonst würde der Hook jeden Commit blockieren und der Test wäre nicht aussagekräftig. Außerdem wollte ich wissen, ob die Ausgabe ein Fehler ist.

- **Übernommen:** Ablauf `npm install`, `npm run lint`, danach `echo $?` für den Exit-Code. Die Erklärung, dass nur `error` blockiert und `warning` nicht.

- **Korrigiert/Abgelehnt:** Die Node-Warnung habe ich zuerst für einen Fehler gehalten. Sie ist eine Laufzeitwarnung von Node und kein Lint-Fehler. Ich habe sie nicht unterdrückt, sondern lasse sie in den Logs stehen und erkläre sie im Nachweis. Claude hat darauf hingewiesen, `npm install` nicht über den eigenen Zugriff auszuführen, weil die Pakete sonst für Linux statt für macOS installiert würden. Deshalb habe ich alle Befehle selbst im eigenen Terminal ausgeführt.

- **Prüfmethode:** `npm run lint` ohne Fehlerausgabe, `echo $?` ergab `0`.

---

## Eintrag 3 – Fehlerfall und Erfolgsfall des Pre-Commit-Hooks

- **Datum:** 13.12.2026
- **Tool:** Claude (Claude-Desktop-App)
- **Prompt:**

  > Alles klar. Sollte soweit passen. Lass uns mal eine Testdatei testen? Führe mich hier bitte Schritt für Schritt durch, damit wir hier effizient bald fertig sind

- **Zweck:** Nachweisen, dass das Lint-Gate einen fehlerhaften Commit wirklich blockiert und einen korrekten Commit durchlässt, mit Log und Screenshot als Beleg.

- **Übernommen:** Die Testdatei `app/utils/lint-test.ts` mit zwei absichtlichen Verstößen (`any` und unbenutzte Variable) und die Befehlsblöcke, die vor und nach dem Commit-Versuch `git log --oneline -1` ausgeben, den Exit-Code anzeigen und alles per `tee` in eine Datei schreiben.

- **Korrigiert/Abgelehnt:** Die Logs wurden zuerst als `.log` gespeichert. Beim Prüfen fiel auf, dass unsere `.gitignore` `*.log` ausschließt. Die Nachweise wären also nie im Repository gelandet. Deshalb habe ich die Dateien in `.txt` umbenannt. Vor dem Test wurde außerdem die durch `npm install` veränderte `package-lock.json` zurückgesetzt, damit sie nicht in den Test-Commit gerät.

- **Prüfmethode:** Gemeinsamer Test mit Leo und Simon per Bildschirmfreigabe.
  - Fehlerfall: 2 Fehler, `husky - pre-commit script failed (code 1)`, Exit-Code 1, Commit-Hash vorher und nachher gleich (`1e66a33`).
  - Erfolgsfall: keine Fehler, Exit-Code 0, neuer Commit `aa86cd6`.
  - Details, Logs und Screenshots: [lint-gate-nachweis.md](lint-gate-nachweis.md)

---

## Eintrag 4 – Nachweis-Dokument und CI-Workflow

- **Datum:** 13.12.2026
- **Tool:** Claude (Claude-Desktop-App)
- **Prompt:**

  > Beide Fälle sind wie erwartet gelaufen. Wie geht es jetzt weiter?

- **Zweck:** Den Test sauber dokumentieren und die leere CI-Datei ersetzen, damit das Gate nicht nur lokal wirkt.

- **Übernommen:** `docs/schritt4/lint-gate-nachweis.md` sowie `.github/workflows/lint.yml`, das bei Push auf `main` und bei Pull Requests `npm ci` und `npm run lint` ausführt. Der Grund: Ein Pre-Commit-Hook lässt sich mit `git commit --no-verify` umgehen, der CI-Check nicht. Außerdem der Aufräum-Commit: Testdatei entfernt, `docs/schritt 4/` nach `docs/schritt4/` verschoben, `.md`-Endungen ergänzt.

- **Korrigiert/Abgelehnt:** Ein zusätzlicher TypeScript-Check (`nuxt typecheck`) in der CI wurde vorerst weggelassen, weil er am bestehenden Code noch nicht getestet war. 

- **Prüfmethode:** Der Aufräum-Commit `f2ce0f9` lief selbst durch den Pre-Commit-Hook. Nach dem Push schlug der Workflow „Lint“ in GitHub Actions jedoch fehl (siehe Eintrag 5). Nach der Korrektur in Commit `68cffd0` lief er grün durch.

---

## Eintrag 5 – CI scheitert an nicht synchroner `package-lock.json`

- **Datum:** 13.12.2026
- **Tool:** Claude (Claude-Desktop-App)
- **Prompt:** Die Fehlerausgabe aus GitHub Actions, eingeleitet mit „Das kriege ich auf Github:“. Die entscheidenden Zeilen:

  ```
  npm error `npm ci` can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync.
  npm error Missing: crossws@0.4.17 from lock file
  Error: Process completed with exit code 1.
  ```

- **Zweck:** Herausfinden, warum der neue CI-Check scheitert, obwohl Lint lokal fehlerfrei läuft.

- **Übernommen:** Lokal `npm install` ausführen, damit die `package-lock.json` neu erzeugt wird, und die aktualisierte Datei committen.

- **Korrigiert/Abgelehnt:** Die Ursache ging auf einen früheren KI-Vorschlag zurück. Vor dem Hook-Test hatte Claude empfohlen, die durch `npm install` geänderte `package-lock.json` mit `git restore` zurückzusetzen. Die Änderung wurde als unwichtig eingeschätzt, tatsächlich hatte sie aber die Lock-Datei repariert, die schon im Repo nicht zur `package.json` passte. Lokal fiel das nicht auf, weil `npm install` fehlende Einträge stillschweigend ergänzt. `npm ci` in der CI verlangt dagegen eine exakt passende Lock-Datei.

- **Prüfmethode:** Workflow „Lint“ in GitHub Actions nach Commit `68cffd0` grün. Der Fehler wurde erst durch den CI-Check sichtbar, nicht durch den lokalen Hook.

---

## Bewusst ohne KI umgesetzte Projektstelle
Die Designentscheidungen mit Farben, Schema, Font wurden ohne KI-getroffen. Die Entscheidung der Design-Tokens wurde somit per Hand getroffen, wobei bei der Erstellung wiederum die Hilfe einer KI besanprucht wurde. Bei Designentscheidungen ist es mir ganz wichtig ohne KI zu arbeiten, da so die individuelle ästhetische Leistung nicht verloren geht. Den Code schreibt im Grunde gleich, aber wie er umgesetzt wird und was er darstellen soll, sollten immer noch Menschen entscheiden!
