# Änderungen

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
