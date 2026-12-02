# LoS-Planer

Grafisches Windows-Tool zur ersten Prüfung von Funk-Sichtverbindungen (Line of Sight). Standorte auf einer Karte setzen, benennen und zu einer Route verbinden. Das Höhenprofil zeigt Gelände, effektive Erdkrümmung, Sichtlinie und 60 % der ersten Fresnelzone für jeden Funkabschnitt.

## Vorschau

Beispielroute im Raum Bonn mit drei Standorten, Karte und durchgehendem Höhenprofil. Die Vorschauen lassen sich für die vollständige Ansicht anklicken.

| Hellmodus | Darkmode |
| --- | --- |
| [<img src="los-planer-light.jpg" alt="LoS-Planer im Hellmodus mit Karte, Route und Höhenprofil" width="460">](los-planer-light.jpg) | [<img src="los-planer-dark.jpg" alt="LoS-Planer im Darkmode mit Karte, Route und Höhenprofil" width="460">](los-planer-dark.jpg) |

## Download und Start

Die aktuelle Windows-Version liegt unter **[Releases](https://github.com/MeisterQ/LoS-Planer/releases/latest)**. Die ZIP-Datei herunterladen und entpacken; anschließend `Sichtlinie-LoS-Planer-1.9.exe` starten. Eine bereits laufende ältere Version vorher über deren Startfenster beenden.

Die Oberfläche öffnet sich im Standardbrowser unter `http://127.0.0.1:41739/`. Das kleine Startfenster geöffnet lassen oder minimieren. Zum Beenden das Startfenster schließen. Der lokale Server ist nur auf diesem PC erreichbar.

Keine Installation, Administratorrechte oder Node.js erforderlich. Voraussetzung: Windows mit .NET Framework 4.x. Internet wird für Karten, Geländehöhen und die optionale Schrift benötigt; das Programm ist nicht vollständig offline. Die EXE ist nicht digital signiert.

## Funktionen

- Kleine Kartenmarker mit X für den genauen Standort und einstellbare Antennenhöhe über Gelände oder über MSL (mittlerer Meeresspiegel). Beide Werte werden am Ort angezeigt und sind über „Bearbeiten“ nachträglich änderbar.
- Benannte Orte dauerhaft lokal speichern; Sicherungen als JSON exportieren und importieren.
- Mehrere Orte sequentiell zu einer Route verbinden und mit ↑ / ↓ umordnen oder sternförmig von einem wählbaren Mittelpunkt aus verbinden.
- Gesamtprofil der Route und Detailansicht einzelner Funkabschnitte. Im Sternmodus wird jede Verbindung einzeln unter der Karte ausgewählt.
- Sprachumschaltung zwischen Deutsch und Englisch oben rechts; Auswahl bleibt gespeichert. Eigene Ortsnamen bleiben unverändert.
- Erdkrümmung mit einstellbarer atmosphärischer Refraktion (k = 1, 4/3 oder 2/3).
- Fresnelzone mit frei wählbarer Frequenz in MHz oder GHz; Standard 868 MHz.
- Positionsanzeige auf der Karte beim Bewegen über das Profil; CSV-Export.
- Umschaltbarer Darkmode für Oberfläche, Karte und Diagramm. Die Auswahl wird gespeichert; ohne eigene Auswahl gilt die Systemeinstellung.

## Erste Planung

1. „Neuen Ort setzen“ wählen, auf die Karte klicken, Name und Antennenhöhe eingeben und speichern. Unter „Höhenbezug“ zwischen Höhe über Gelände und Höhe über MSL wählen. Die Geländedaten liefern die Umrechnung; der gewählte Bezug bleibt beim Verschieben erhalten.
2. Weitere Orte anlegen. Gespeicherte Marker anklicken oder in der Ortsliste anhaken.
3. Unter „Verbindungsmodus“ die sequentielle Route oder den Stern wählen. Im Routenmodus mit ↑ und ↓ die Reihenfolge festlegen. Im Sternmodus ist der erste Ort der Mittelpunkt; über „Mittelpunkt“ kann ein anderer ausgewählter Ort zentral gesetzt werden.
4. Im Routenmodus das Gesamtprofil oder eine Teilstrecke prüfen. Im Sternmodus über die Auswahl unter der Karte, einen Zielmarker oder eine Verbindungskarte das einzelne Profil öffnen.
5. Frequenz und Refraktion bei Bedarf anpassen. Regelmäßig eine Sicherung exportieren.

Die vollständige Bedienung steht in [ANLEITUNG.txt](ANLEITUNG.txt), Änderungen in [CHANGELOG.md](CHANGELOG.md).

## Interpretation und Grenzen

Grün bedeutet freie Sicht und freie 60-%-Fresnelzone; Orange kennzeichnet eine belegte Fresnelzone bei freier Sicht, Rot eine blockierte Sichtlinie. Ein roter Punkt im Profil markiert je Abschnitt die stärkste Überdeckung der Sichtlinie durch das Gelände einschließlich Erdkrümmung. Die Erläuterung nennt Position und Überdeckung in Metern. Weitere Hindernisse können vorhanden sein.

Jede Teilstrecke ist eine eigene Funkverbindung zwischen zwei benachbarten Standorten. Das Gesamtprofil bedeutet keine durchgehende Sichtlinie über Zwischenstandorte hinweg. Es wird kein Empfangspegel oder Linkbudget berechnet.

Gebäude und Vegetation werden nicht zuverlässig erfasst. Geländedaten können Fehler oder Lücken enthalten; kleine Hindernisse zwischen Rasterpunkten können fehlen. Die Anzeige dient einer ersten Vorprüfung und ersetzt keine Vermessung oder vollständige Funkplanung.

## Speicherung und Daten

Orte, Route, Frequenz und Farbauswahl bleiben im lokalen Speicher des verwendeten Browsers. Bei gelöschten Website-Daten gehen ungesicherte Einstellungen verloren. Andere Browser und die gehostete Browserfassung haben eigene Speicherbereiche. Zum Übertragen die JSON-Sicherung verwenden; es gibt keine Cloud-Synchronisierung.

Karten- und Höhendatenanbieter erhalten die Anfragen der benötigten Kacheln. Eigene Ortslisten und Sicherungen gehören nicht zu diesem Repository oder den Release-Dateien.

## Bereitstellung

Dieses Repository enthält die Dokumentation und fertige Release-Dateien. Der Entwicklungsquellcode wird hier nicht veröffentlicht. Die EXE enthält die für den Betrieb benötigte Browseranwendung; deren ausgelieferte Dateien sind technisch auslesbar.

Verwendete Drittanbieter und Lizenzhinweise: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
