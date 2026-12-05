# LoS-Planer

**Die englische Beschreibung folgt weiter unten:** [English version below](#english-version).

Grafisches Windows-Tool zur ersten Prüfung von Funk-Sichtverbindungen (Line of Sight). Standorte auf einer Karte setzen, benennen und zu einer Route verbinden. Das Höhenprofil zeigt Gelände, effektive Erdkrümmung, Sichtlinie und 60 % der ersten Fresnelzone für jeden Funkabschnitt.

## Vorschau

Beispielroute im Raum Bonn mit drei Standorten, Karte und durchgehendem Höhenprofil. Die Vorschauen lassen sich für die vollständige Ansicht anklicken.

| Hellmodus | Darkmode |
| --- | --- |
| [<img src="los-planer-light.jpg" alt="LoS-Planer im Hellmodus mit Karte, Route und Höhenprofil" width="460">](los-planer-light.jpg) | [<img src="los-planer-dark.jpg" alt="LoS-Planer im Darkmode mit Karte, Route und Höhenprofil" width="460">](los-planer-dark.jpg) |

## Download und Start

Die aktuelle Windows-Version liegt unter **[Releases](https://github.com/MeisterQ/LoS-Planer/releases/latest)**. Die ZIP-Datei herunterladen und entpacken; anschließend `Sichtlinie-LoS-Planer-1.10.exe` starten. Eine bereits laufende ältere Version vorher über deren Startfenster beenden.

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

## Profilansichten ab Version 1.10

Über **„Darstellung“** direkt über dem Diagramm zwischen zwei gleichwertigen Ansichten wechseln:

- **Gelände über MSL** (Standard): Das Gelände zeigt seine tatsächlichen Höhen über dem mittleren Meeresspiegel. Der Funkpfad und die Fresnelzone werden um die effektive Erdwölbung nach unten verschoben. Die Senke des Funkpfads entsteht durch den Höhenbezug; sie ist keine maßstäbliche Flugbahn im Raum.
- **Gelände mit Erdwölbung**: Das Gelände enthält die effektive Erdwölbung, während die Sichtlinie gerade bleibt. Diese Profilhöhen entsprechen entlang der Strecke nicht den tatsächlichen MSL-Höhen.

In der MSL-Ansicht lässt sich über die Checkbox **„Referenz ohne Erdkrümmung“** in der Legende eine graue gestrichelte Gerade zwischen den Antennenspitzen einblenden. Sie lässt die Erdkrümmung weg und dient ausschließlich dem Vergleich. **Die Bewertung und die Fresnelzone beziehen sich weiterhin auf den berechneten farbigen Funkpfad.** Bei einer Route hat jeder Funkabschnitt seine eigene Referenzlinie.

Am roten Punkt zeigt eine senkrechte Messlinie die stärkste Sichtblockade in Metern. Die Hinweisfenster unterscheiden Gelände, Funkpfad, Referenzhöhe und Erdwölbungskorrektur. Ansichts- und Referenzauswahl bleiben lokal gespeichert; beide Ansichten liefern denselben Sicht- und Fresnelabstand.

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

Orte, Route, Frequenz, Sprache, Profilansicht, Referenzlinie und Farbauswahl bleiben im lokalen Speicher des verwendeten Browsers. Bei gelöschten Website-Daten gehen ungesicherte Einstellungen verloren. Andere Browser und die gehostete Browserfassung haben eigene Speicherbereiche. Zum Übertragen die JSON-Sicherung verwenden; es gibt keine Cloud-Synchronisierung.

Karten- und Höhendatenanbieter erhalten die Anfragen der benötigten Kacheln. Eigene Ortslisten und Sicherungen gehören nicht zu diesem Repository oder den Release-Dateien.

## Bereitstellung

Dieses Repository enthält die Dokumentation und fertige Release-Dateien. Der Entwicklungsquellcode wird hier nicht veröffentlicht. Die EXE enthält die für den Betrieb benötigte Browseranwendung; deren ausgelieferte Dateien sind technisch auslesbar.

Verwendete Drittanbieter und Lizenzhinweise: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

---

## English version

LoS-Planer is a graphical Windows tool for an initial assessment of radio line-of-sight links. Place and name sites on a map, then connect them as a route or a star network. The elevation profile shows terrain, effective Earth curvature, the line of sight and 60% of the first Fresnel zone for each radio link.

### Preview

An example route near Bonn with three sites, a map and a continuous elevation profile. Click either preview to open the full image.

| Light mode | Dark mode |
| --- | --- |
| [<img src="los-planer-light.jpg" alt="LoS-Planer in light mode with map, route and elevation profile" width="460">](los-planer-light.jpg) | [<img src="los-planer-dark.jpg" alt="LoS-Planer in dark mode with map, route and elevation profile" width="460">](los-planer-dark.jpg) |

### Download and launch

Download the latest Windows version from **[Releases](https://github.com/MeisterQ/LoS-Planer/releases/latest)**. Extract the ZIP file, then run `Sichtlinie-LoS-Planer-1.10.exe`. Close any older version using its launcher window first.

The interface opens in your default browser at `http://127.0.0.1:41739/`. Keep the small launcher window open or minimized. Close it to stop the application. The local server is accessible only from your own computer.

No installation, administrator privileges or Node.js required. Requires Windows with .NET Framework 4.x. Internet access is needed for maps, terrain elevations and the optional font; the application is not fully offline. The executable is not digitally signed.

### Features

- Small map markers with an X marking the exact location. Set antenna height above ground level (AGL) or above mean sea level (MSL). Both values are shown for each site and can be changed later using Edit.
- Save named sites locally and export or import JSON backups.
- Connect multiple sites sequentially as a route and reorder them using ↑ / ↓, or connect them in a star network around a selectable central site.
- View the complete route profile or individual radio links. In star mode, select each link separately below the map.
- Switch between German and English at the top right. Your language choice is saved; custom site names remain unchanged.
- Account for Earth curvature with adjustable atmospheric refraction (k = 1, 4/3 or 2/3).
- Set the Fresnel-zone frequency in MHz or GHz; the default is 868 MHz.
- Track the corresponding position on the map when hovering over the profile; export profile data as CSV.
- Switch between light and dark mode for the interface, map and chart. Your choice is saved; otherwise, the system preference is used.

### Profile views in version 1.10

Use **Display** directly above the chart to switch between two equivalent views:

- **Terrain above MSL** (default): Terrain retains its actual elevation above mean sea level. The radio path and Fresnel envelope are shifted down by the effective Earth bulge. The dip results from the elevation reference; it is not a to-scale trajectory in space.
- **Terrain with Earth bulge**: Terrain includes effective Earth bulge while the line of sight stays straight. These profile heights do not represent actual MSL elevations along the path.

In MSL view, the **Reference without Earth curvature** checkbox in the legend adds a grey dashed straight line between the antenna tips. It omits Earth curvature and is for comparison only. **The assessment and Fresnel zone still apply to the calculated coloured radio path.** Each radio link in a route has its own reference line.

A vertical measurement line at the red dot shows the greatest obstruction in metres. Tooltips distinguish terrain, radio path, reference height and Earth bulge correction. View and reference preferences are saved locally; both views preserve the same line-of-sight and Fresnel clearance.

### Getting started

1. Choose the option to add a new site, click the map, enter a name and antenna height, and save. Select either height above ground or height above MSL as the reference. Terrain data provides the conversion; the chosen reference is retained when moving a site.
2. Add more sites. Click saved markers or select them in the site list.
3. Choose a sequential route or star network in the connection mode selector. In route mode, use ↑ and ↓ to change the order. In star mode, the first site becomes the centre; use the central-site selector to choose another selected site.
4. In route mode, inspect the complete profile or an individual link. In star mode, select a profile using the selector below the map, a target marker or a connection card.
5. Adjust frequency and refraction as needed. Export backups regularly.

The detailed German user guide is available in [ANLEITUNG.txt](ANLEITUNG.txt), and the German change history in [CHANGELOG.md](CHANGELOG.md).

### Interpreting the results and limitations

Green indicates a clear line of sight and a clear 60% Fresnel zone. Orange indicates an obstructed Fresnel zone with a clear line of sight; red indicates a blocked line of sight. A red dot marks the greatest terrain obstruction of the line of sight for each link, including Earth curvature. Its explanation gives the position and obstruction in metres. Additional obstacles may be present.

Each route segment is a separate radio link between adjacent sites; in star mode, each link connects the centre to a target. A complete route profile does not imply a continuous line of sight through intermediate sites. The tool does not calculate received signal strength or a link budget.

Buildings and vegetation are not reliably represented. Terrain data may contain errors or gaps; small obstacles between sample points may be missed. The display is intended for preliminary assessment and does not replace a site survey or complete radio-link planning.

### Storage and data

Sites, routes, frequency, language, profile-view, reference-line and appearance settings are stored locally in the browser you use. Clearing website data removes settings that have not been backed up. Other browsers and the hosted browser version use separate storage. Use a JSON backup to transfer your data; there is no cloud synchronization.

Map and elevation providers receive requests for the required tiles. Your personal site lists and backups are not included in this repository or the release files.

### Distribution

This repository contains documentation and ready-to-run release files. The development source code is not published here. The executable contains the browser application needed to run the tool; its bundled files can technically be extracted.

Third-party components and license notices: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
