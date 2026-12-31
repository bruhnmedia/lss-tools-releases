# BRUHN MEDIA | Deutsche Versionshinweise

Für jede öffentliche neue Tools-Manager-Version wird ein eigener Abschnitt ergänzt.

## 1.6.1
- **Fuhrpark-TÜV korrigiert:** Fahrzeugtypen werden mit ihrem Namen angezeigt. Bisher stand beim LF 20 „Typ unbekannt“ und bei anderen Fahrzeugen nur eine Nummer. Auch die Suche findet jetzt Fahrzeuge nach Typ, zum Beispiel „RTW“.

## 1.6.0
- **Wachen-Check – Ersatzfahrzeuge:** Du legst fest, welches Fahrzeug ein anderes ersetzen darf, zum Beispiel ein HLF 20 für ein LF 20. Jedes Fahrzeug zählt pro Wache nur einmal.
- **Wachen-Check – mehrere Vorlagen:** Je Wachentyp sind mehrere Vorlagen möglich. Sie gelten für Wachen mit einer bestimmten Erweiterung, mit einem Text im Namen oder nach Auswahl von Hand.
- **Einzelne Wachen:** In der Auswertung lässt sich jeder Wache eine andere Vorlage zuordnen oder die Prüfung abschalten.
- **Bestehende Vorlagen bleiben erhalten** und heißen jetzt „Standardwache“.
- **Behoben:** Ein Klick auf „Vorlage speichern“ direkt nach dem Ändern einer Anzahl konnte verloren gehen.

## 1.5.0
- **Neu: Wachen-Check** als neuntes Modul im BRUHN MEDIA Appstore. Er zeigt, welcher Wache Fahrzeuge oder Erweiterungen fehlen und was insgesamt fehlt.
- **Eigene Vorlagen:** Je Wachentyp eine Vorlage aus einer Musterwache übernehmen oder selbst zusammenstellen. Kleinwachen haben eigene Vorlagen.
- **Übersichtlich:** Filter nach Leitstelle, Zustand und Name. Erweiterungen im Bau zählen nicht als fehlend, deaktivierte sind gekennzeichnet.
- **Nur lesend:** Das Modul kauft und baut nichts. Es ist standardmäßig deaktiviert und wird im Appstore eingeschaltet.
- **Hinweis:** Gleichwertige Fahrzeuge werden nicht verrechnet. Ein HLF 20 ersetzt in der Auswertung kein LF 20.

## 1.4.1
- **Dashboard korrigiert:** Leitstellen und Polizeischulen werden richtig benannt. Alle Gebäudetypen und acht weitere Fahrzeugtypen haben jetzt eine Bezeichnung.
- **Weniger Berechtigungen:** Der Tools Manager darf außerhalb des Spiels nur noch die Standortdatenbank und den Fahrzeugkatalog von LSS-Manager abrufen.

## 1.4.0
- **Neu: Leitstellenstatus** als achtes Modul im BRUHN MEDIA Appstore. Leitstellen lassen sich direkt in der Wachenliste einzeln aktivieren und deaktivieren.
- **Sichere Bedienung:** Grüne und rote Statusbuttons zeigen den aktuellen Zustand. Beim Deaktivieren gibt es eine Sicherheitsabfrage. Nach dem Umschalten wird die Seite für eine Kontrolle neu geladen.
- **Selbstbestimmt:** Das Modul ist standardmäßig deaktiviert und muss im Appstore ausdrücklich eingeschaltet werden. Die übrigen sieben Module und bestehende Einstellungen bleiben erhalten.
- **Geprüft:** Beide Umschaltrichtungen und die Integration in den Tools Manager wurden im Spiel getestet; die Release-Dateien sind automatisch validiert.
- **Hinweis:** Eine zuvor separat installierte Leitstellenstatus-Beta sollte in Tampermonkey deaktiviert werden, um doppelte Schalter zu vermeiden.

## 1.3.1
- Neuer Look: Appstore und Modulfenster erhalten einheitliche Kopfzeilen, klare Karten und übersichtliche Aktionen.
- Dashboard und Verband: Neue Kennzahlen, scrollbare Tabellen und separate Verlaufskarten. Gespeicherte Verbandswerte sind klar gekennzeichnet.
- Karten und Favoriten: Standardfavorit mit Position und Zoom auf einen Blick, hervorgehobene Favoriten und übersichtliche Layout-Auswahl.
- Zuverlässige Abfragen: Fuhrpark und Ausbauplaner stoppen laufende Abrufe beim Schließen beziehungsweise Minimieren. Veraltete Antworten überschreiben keine neuen Ergebnisse.
- Feinschliff: Bündige Suchfelder, angepasste Freigabe-Buttons und bessere Darstellung auf schmalen Bildschirmen.

## 1.3.0
- Kartenfavoriten: Bis zu 30 Orte mit Name und Zoom speichern, auswählen und verwalten. Der gewählte Standard ist über das Zielkreuz erreichbar.
- Weniger doppelte Abfragen: Identische laufende API-Abrufe werden geteilt. Dashboard, Verband und manuelle Kartenzentrierung stoppen beim Schließen oder Wechseln.
- Die bisher gespeicherte Kartenposition wird automatisch als Favorit übernommen. Favoriten bleiben lokal im Browser gespeichert.
- Zielkreuz und Favoriten-Stern stehen untereinander. Die Seitenleiste erhält klarere Symbole für Einsätze, Wachen, Chat und Funk.

## 1.2.1
- Die Kartensteuerung bietet einen zusätzlichen Zielkreuz-Button, der gespeicherte Kartenposition und Zoom direkt und ohne Benachrichtigung wiederherstellt.
- Karten-Layouts: Die Seitenleiste zeigt verlässliche SVG-Symbole, verdeckt geöffnete Einsätze nicht und die vier Spalten nutzen die verfügbare Fensterhöhe.

## 1.2.0
- Dashboard, Verbandsverwaltung und Kartensteuerung offiziell veröffentlicht.
- Der BRUHN MEDIA Appstore enthält jetzt alle sieben Module.

## 1.1.0
- Das Modul Karten-Layouts mit fünf verschiedenen Ansichten veröffentlicht.
- Volle Fensterhöhe, Scrollbereiche und Seitenleisten-Icons verbessert.

## 1.0.2
- Gemeinsame Schalter im Tools Manager unabhängig vom BOS Ausbauplaner verbessert.
