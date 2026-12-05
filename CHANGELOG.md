# Änderungen

## 1.10.0 — 05.12.2026

- Reguläre Veröffentlichung der freigegebenen Profilansichten und Referenzlinie.
- MSL-Ansicht als Standard: tatsächliche Geländehöhen und ein um die effektive Erdwölbung verschobener Funkpfad samt Fresnelzone.
- Umschaltbare bisherige Ansicht mit aufgewölbtem Gelände und gerader Sichtlinie; Sicht- und Fresnelabstand bleiben identisch.
- Einblendbare graue Referenzlinie ohne Erdkrümmung in der MSL-Ansicht. Sie dient ausschließlich dem Vergleich und ändert weder Bewertung noch Fresnelzone.
- Referenz pro Funkabschnitt im Gesamtprofil sowie in Direkt- und Sternverbindungen; Ansicht und Referenzauswahl werden lokal gespeichert.
- Senkrechte Messlinie am roten Punkt mit der stärksten Überdeckung in Metern. Klarere Achsen, Legenden und Hinweisfenster in Deutsch und Englisch.
- 33 automatisierte Prüfungen bestanden; Ansichtswechsel, Referenz-Schalter, Speicherung, Gesamtprofil, Sternmodus, Sprache und Dunkelmodus im Browser geprüft. Windows-Start und eingebettete Dateien geprüft.

## 1.9.0 — 02.12.2026

- Sternmodus mit einem wählbaren Mittelpunkt und direkten Verbindungen zu mehreren Zielen.
- Im Sternmodus auswählbare Einzelprofile unter der Karte; Profilwahl auch per Zielmarker, Kartenlinie oder Verbindungskarte.
- Bisheriger sequentieller Routenmodus mit Gesamtprofil bleibt verfügbar.
- Sprachschalter EN / DE oben rechts für Deutsch und Englisch; Auswahl bleibt gespeichert. Eigene Ortsnamen bleiben unverändert.
- Verbindungsmodus, Mittelpunkt und aktive Verbindung werden lokal gespeichert und in JSON-Sicherungen übernommen. Alte Sicherungen behalten ihre sequentielle Bedeutung.
- 30 automatisierte Prüfungen bestanden. Mittelpunktwechsel, Marker-Auswahl, Neustart und Sprachumschaltung wurden im Browser geprüft. Die lokale Testversion wurde vom Nutzer freigegeben.

## 1.8.0 — 02.12.2026

- Höhenbezug beim Erstellen und Bearbeiten gespeicherter Orte wählbar: über MSL (mittlerer Meeresspiegel) oder über Gelände.
- Beide Antennenhöhen in Ortsliste und Kartenhinweisen; Live-Umrechnung im Ortsdialog mit Geländehöhe.
- Beim Verschieben bleibt der gewählte Bezug erhalten. MSL hält die absolute Höhe, Geländebezug hält den Abstand über Gelände.
- LoS-Profile rechnen den gewählten Bezug mit den Geländedaten um. Ungültige Höhen oder fehlende Daten erhalten keine Freigabe.
- Bestehende Orte und JSON-Sicherungen bleiben kompatibel; alte Höhen werden als Meter über Gelände übernommen.
- 25 automatisierte Prüfungen bestanden; Anlegen, Bearbeiten, Umrechnen, Koordinatenänderung und Neustart im Browser geprüft.

## 1.7.0 — 02.12.2026

- Darkmode-Schalter oben in der Oberfläche; Auswahl bleibt lokal gespeichert.
- Dunkle Darstellung für Karte, Höhenprofil, Eingabefelder und Ortsdialoge.
- Ohne eigene Farbauswahl wird die Systemeinstellung übernommen.

Enthaltene Funktionen der aktuellen Fassung:

- 50 % höhere Karte mit direkt anschließendem Höhenprofil.
- Routenreihenfolge mit Pfeilen nach oben und unten ändern.
- Hinweisfenster folgt der Maus und wechselt am rechten Profilrand nach links.
- Benannte gespeicherte Orte, mehrteilige Routen und durchgehendes Gesamtprofil.
- Frequenzeingabe in MHz oder GHz, standardmäßig 868 MHz.
- Erdkrümmung, Refraktion, 60-%-Fresnelzone und Erläuterung der größten Sichtblockade.
- Lokale JSON-Sicherung und CSV-Export.

Windows-Ausgabe ohne Installationsschritt. Karten und Höhendaten benötigen Internet.
