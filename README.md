# Cornetto Heidelbeere

Konferenz-App für die fiktive zweitägige Web-Frontend-Konferenz "FrontendNow" in Wien. Entstanden im Kurs Next Generation Web Frontends (FH Technikum Wien) als Teamprojekt.

Die App zeigt alle Sessions mit Filtern, Session-Detailseiten, Speaker-Profile und einen persönlichen Zeitplan ("Mein Programm"). Es gibt kein Backend: Die Daten kommen aus `data/conference_data.json`, das persönliche Programm wird im Browser (localStorage) gespeichert.

## Stand

Schritt 1 (Planung und Architekturentscheidungen): Branding, Design Tokens, Architektur-ADRs, State-Konzept und lauffähiges Grundgerüst. Features wie Filter und "Mein Programm" folgen in den nächsten Schritten. Wir haben das projekt gemeinsam aufgesetzt und während einer Discord Session zusammen erstellt, die Commit history bildet unsere gemeinsam erarbeiteten Inhalte ab.

Schritt 2 (Rendering-Strategie und Kernfunktionen): Session-Übersicht mit kombinierbaren Filtern, Detailseiten für alle 20 Sessions, Profile für alle 18 Speaker und "Mein Programm" mit Persistenz über einen Reload hinweg.

## Voraussetzungen

- Node.js 22 oder neuer (aktuelle LTS-Version empfohlen)
- npm

Mit nvm genügt im Projektordner `nvm use`, falls eine `.nvmrc` vorhanden ist.

## Setup

```bash
git clone <Repository-URL>
cd cornetto_heidelbeer
npm install
npm run dev
```

Danach läuft die App unter http://localhost:3000.

Weitere Befehle:

```bash
npm run build     # Produktions-Build (rendert Übersicht und Speaker-Seiten vor)
npm run preview   # Build lokal ansehen, http://localhost:3000
```

Im Dev-Modus (`npm run dev`) rendert Nuxt jede Seite auf Anfrage. Vorrendern und Cache greifen dort nicht. Die Rendering-Strategie sieht man nur mit `npm run build` und `npm run preview`.

## Rendering-Strategie (Schritt 2)

Pro Anwendungsteil festgelegt in [ADR Rendering-Strategie](docs/schritt2/01-rendering-strategie-adr.md), umgesetzt über `routeRules` in `nuxt.config.ts`:

| Route | Teil | Strategie | Umsetzung |
|---|---|---|---|
| `/` | Session-Übersicht mit Filtern | SSG, Filtern im Browser | `prerender: true`, `useSessionFilters()` |
| `/sessions/[id]` | Session-Details | ISR (Simulation) | `swr: 60` |
| `/speakers`, `/speakers/[id]` | Speaker-Liste und -Profile | SSG | `prerender: true`, Routen aus dem Datensatz |
| `/my-program` | Mein Programm | CSR | `ssr: false`, `useMyProgram()` mit localStorage |

ISR prüfen: Nach `npm run build` und `npm run preview` eine Detailseite direkt aufrufen (z. B. `/sessions/s05`) und neu laden. Unten steht, wann die Seite erzeugt wurde. Innerhalb von 60 Sekunden bleibt die Zeit gleich, weil die Seite aus dem Cache kommt.

## Projektstruktur

```
tokens/tokens.css          Design Tokens (primitiv und semantisch)
data/conference_data.json  Gemeinsamer Datensatz (schreibgeschützt)
docs/schritt1/             Dokumentation zu Schritt 1
docs/schritt2/             Dokumentation zu Schritt 2
app/
  pages/                   Seiten: index, sessions/[id], speakers/index, speakers/[id], my-program
  layouts/                 Seitenlayouts
  components/
    base/                  Allgemeine UI-Bausteine
    layout/                Header, Container
    feature/               Sessions, Speaker, Programm
  composables/             Logik: useConferenceData, useSessionFilters, useMyProgram
  plugins/                 my-program.client.ts (Rehydration aus localStorage)
  types/                   Typen für den Datensatz
  utils/                   Formatierung von Datum und Uhrzeit
  assets/css/              Globale Styles
```

Die Struktur folgt ADR 02. Die Komponenten stellen nur dar, die Logik liegt in den Composables.

## Dokumentation (Schritt 1)

- [Branding und Design Tokens](docs/schritt1/01-branding-design-tokens.md)
- [Architektur-ADR: Komponenten- und Ordnerstruktur](docs/schritt1/02-architektur-adr.md)
- [State-Management-Konzept](docs/schritt1/03-state-management-konzept.md)
- [Technologie-ADR: Projekt-Setup mit Nuxt](docs/schritt1/04-technologie-adr.md)

## Dokumentation (Schritt 2)

- [Rendering-Strategie-ADR](docs/schritt2/01-rendering-strategie-adr.md)
- AI-LOGs: [Leo Bürger](docs/schritt2/AI-LOG-buerger.md), [Noah Wagner](docs/schritt2/AI-LOG-wagner.md), [Simon Horn](docs/schritt2/AI-LOG-horn.md)

## Dokumentation (Schritt 3: PWA und Offline)

- [PWA-Setup](docs/schritt3/01-pwa-setup.md)
- [Offline-Strategie: Konzept](docs/schritt3/02-offline-strategie-konzept.md)
- [Entscheidungsprotokoll mit Testszenarien](docs/schritt3/03-entscheidungsprotokoll.md)
- [Verifikations-Nachweis](docs/schritt3/04-verifikations-nachweis.md)

Der Service Worker (`public/sw.js`) wird nur im Produktionsmodus registriert. Offline testen: `npm run build`, `npm run preview`, Seite einmal laden, neu laden, dann in den DevTools unter Network auf „Offline“ stellen.

## Team

Team Cornetto Heidelbeere: Leo Bürger, Noah Wagner, Simon Horn

## AI-Reflexion

### Leo Bürger
- Was hat dich beim KI-Einsatz überrascht?
Das Sie so schnell genau wusste was benötigt ist und den code sehr schnell generiert, geliefert hat. mit genauen anweisungen wo das reinmuss.
- Welchen Vorschlag hast du bewusst abgelehnt oder stark verändert – und warum?
Den Design vorscshlag, er war zu unpassend die CSS Farbwerte habe ich manuell angepasst. Der Skiplink sah nicht so schön aus.
- Wo würdest du künftig bewusst keine KI einsetzen?
Generell bei Design fragen, vllt. kann man dort KI als Inspiration verwenden aber die tatsächliche Komposition sollte man selber machen. Des weiteren würde ich Ki immernur Schritt für Schritt einsetzen bzw. Fragen und nicht ein allgemeines Ziel oder ein ganzes projekt als Prompt geben.

### Simon Horn
- Was hat dich beim KI-Einsatz überrascht?
Mich hat vor allem überrascht, dass die von der KI vorgeschlagene Einrichtung von ESLint und Husky zunächst relativ einfach aussah, bei der tatsächlichen Umsetzung aber mehrere Probleme auftraten. Beispielsweise fehlte die automatisch generierte ESLint-Konfiguration von Nuxt und der Pre-Commit-Hook verwendete zunächst einen Testbefehl, der in unserem Projekt nicht existierte. Positiv fand ich, dass die KI anhand der konkreten Fehlermeldungen bei der Eingrenzung der Probleme helfen konnte. Interessant war auch, dass ESLint nach der erfolgreichen Einrichtung direkt eine überflüssige Variablenzuweisung in unserem bestehenden Code gefunden hat. Dadurch wurde mir deutlich, dass KI zwar bei der Implementierung unterstützen kann, die vorgeschlagenen Lösungen aber nicht automatisch funktionieren und immer in der tatsächlichen Projektumgebung überprüft werden müssen.
- Welchen Vorschlag hast du bewusst abgelehnt oder stark verändert – und warum?
Eine konkrete Stelle war die ursprüngliche Einrichtung des Qualitäts-Gates mit Husky. Nach der Installation wurde der Commit zwar blockiert, allerdings nicht aufgrund eines Lint-Fehlers, sondern weil das standardmäßig verwendete npm-Test-Script in unserem Projekt nicht existierte. Deshalb musste der Pre-Commit-Hook angepasst und durch den gemeinsamen Lint-Befehl ersetzt werden. Auch der nächste fehlgeschlagene Commit war aufgrund der fehlenden Nuxt-Konfiguration noch kein sinnvoller Nachweis. Diese Ergebnisse wurden deshalb nicht als erfolgreicher Test gewertet. Stattdessen wurde die Konfiguration weiter angepasst und anschließend eine temporäre TypeScript-Datei mit zwei absichtlichen Regelverstößen erstellt. Erst als ESLint sowohl die unbenutzte Variable als auch den Typ any als Fehler erkannte, war der eigentliche Zweck des Tests erfüllt.
- Wo würdest du künftig bewusst keine KI einsetzen?
Ich würde KI künftig bewusst nicht als Ersatz für die abschließende Überprüfung der Funktionalität einer Anwendung einsetzen. Gerade bei unserem Konferenzprojekt gibt es Funktionen wie die Offline-Verfügbarkeit, die Speicherung des persönlichen Programms und die Navigation, deren tatsächliches Verhalten im Browser überprüft werden muss. Die KI kann zwar sinnvolle Testfälle vorschlagen und bei der Interpretation von Fehlermeldungen helfen, aber daraus lässt sich noch nicht ableiten, dass eine Funktion tatsächlich wie vorgesehen funktioniert. Auch bei Entscheidungen über die grundlegende Projektarchitektur würde ich die Verantwortung nicht vollständig an eine KI abgeben. Mir ist wichtig, dass ich die verwendeten Technologien und den eigenen Code verstehe, damit ich Fehler später selbstständig beheben und die getroffenen Entscheidungen gegenüber anderen Teammitgliedern begründen kann.

### Noah Wagner
- Was hat dich beim KI-Einsatz überrascht?
Ich dachte, das Lint-Gate sei schon fertig. ESLint und Husky waren eingerichtet, aber bei mir lief der Hook gar nicht, weil mein `node_modules` veraltet war. Die `lint.yml` war leer, und der Ordner für den Screenshot war in Wirklichkeit eine leere Datei. Außerdem schließt unsere `.gitignore` alle `.log`-Dateien aus, die Test-Logs wären also nie im Repo gelandet. Gefunden hat das die KI beim Abgleich mit der Aufgabenstellung, und zwar ziemlich schnell. Ich hätte den Stand sonst einfach so abgegeben, weil auf den ersten Blick alle Dateien da waren.

- Welchen Vorschlag hast du bewusst abgelehnt oder stark verändert – und warum?
Claude hat mir geraten, die durch `npm install` geänderte `package-lock.json` vor dem Test zurückzusetzen. Das habe ich gemacht. Nach dem Push ist dann der CI-Check gescheitert, weil `npm ci` eine Lock-Datei verlangt, die genau zur `package.json` passt. Die Änderung, die ich für unwichtig gehalten hatte, war eigentlich die Reparatur. Ich habe den Vorschlag rückgängig gemacht, `npm install` noch einmal ausgeführt und die Datei committet. Lokal ist mir das nicht aufgefallen, weil `npm install` fehlende Einträge einfach ergänzt. Künftig schaue ich mir vorher mit `git diff` an, was ich da eigentlich verwerfe.

- Wo würdest du künftig bewusst keine KI einsetzen?
Beim Nachweis selbst. Die KI kann die Testdatei und die Befehle vorbereiten, aber ob ein fehlerhafter Commit wirklich blockiert wird, will ich in meinem eigenen Terminal sehen. Deshalb habe ich alle Commits selbst ausgeführt. Einen Nachweis, den die KI für mich erzeugt, würde ich als Prüfer auch nicht ernst nehmen. Vorsichtiger bin ich außerdem bei Vorschlägen, die im Repo etwas zurücksetzen oder löschen. Die Lock-Datei hat gezeigt, dass so ein Fehler oft erst viel später auffällt. Was ins Repository kommt, entscheide ich lieber selbst.

### Gemeinsame Schlussbemerkung
Wir sind uns einig, dass KI beim Einrichten und bei der Fehlersuche schnell weiterhilft, ihre Vorschläge aber in der echten Projektumgebung geprüft werden müssen: Bei Simon funktionierte das Husky-Setup nicht auf Anhieb, bei Noah verursachte ein KI-Vorschlag den Fehler in der CI, und Leo hat den Skiplink manuell im Browser getestet. Unterschiedlich sehen wir, wo die Grenze liegt: Leo vor allem bei Design-Entscheidungen, Simon bei Architektur und Funktionstests, Noah bei Nachweisen und Eingriffen ins Repository.
