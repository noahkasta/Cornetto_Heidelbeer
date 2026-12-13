**Datum:** 11.12.2026  
**Getestet von:** Leo Bürger  
**Browser:** Firefox  
**Adresse:** http://localhost:3000/

## Ziel

Geprüft wurde, ob der Skiplink „Zum Hauptinhalt“ die Header-Navigation überspringt und die Tastaturbedienung im Inhalt der aktuellen Seite fortgesetzt werden kann.

## Testablauf

Die jeweilige Seite wird ohne angehängtes `#main-content` geöffnet. Mit Tab wird der Skiplink erreicht und mit Enter aktiviert. Anschließend wird mit einem weiteren Tab geprüft, ob der Fokus innerhalb des Hauptinhalts weitergeht.

## Beobachtete Ergebnisse

Auf „Mein Programm“ funktionierte der Fokuswechsel zum Hauptinhalt. Der fehlende sichtbare Scrollsprung allein war kein Nachweis für einen Fehler.

Auf der Speaker-Seite funktionierte der Ablauf ebenfalls: Der Skiplink wurde mit Shift+Tab erreicht und mit Enter aktiviert. Der nächste Tab führte zu einem Speaker-Link im Hauptinhalt.

Nach einem normalen Klick auf „Speaker“ führte Tab zunächst zu „Mein Programm“. Das entspricht der Reihenfolge der Header-Links und ist kein Fehler des Skiplinks, habe dann Shift+Tab benutzt um zu dem Skiplink zu kommen.

Session-Übersicht: der Fokusrahmen erscheint und scrollt wie erwartet nach unten, danach skipt man mit tab wie gewohnt durch die einzelnen Einträge.

Fokusdarstellung: Der Rahmen erscheint und verschwindet wie erwartet beim rausklicken.

Produktions-Build: `npm run build` wurde erfolgreich abgeschlossen. Es wurden keine Fehlermeldungen ausgegeben.

