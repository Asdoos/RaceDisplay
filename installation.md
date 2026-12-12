# Firmware installieren

## Fabrikneues Waveshare-Board

Verwende ausschließlich das freigegebene ZIP für **Waveshare ESP32-S3-Touch-LCD-4.3B mit 16 MB Flash**. Solange kein Paket angeboten wird, lass die Werkssoftware auf dem Gerät.

**Die Erstinstallation löscht den gesamten Flash einschließlich Einstellungen und Gerätezugang.** Für ein bestehendes RaceDisplay nutze das SD-Update unten.

1. Vergleiche die SHA-256-Prüfsumme der ZIP-Datei mit der Downloadseite (Windows PowerShell `Get-FileHash DATEI.zip`, Linux `sha256sum DATEI.zip`). Bei Abweichung abbrechen.
2. Entpacke das gesamte Paket. Verbinde nur das vorgesehene Board am Tisch per USB-Datenkabel. Schließe Programme, die den seriellen Anschluss verwenden.
3. Öffne `Installation.html` in Chrome oder Edge am Rechner. Das funktioniert nach dem Entpacken auch ohne Netz. Vergleiche Modell und Version. Die automatische Prüfung kann Chip und Speichergröße erkennen, die Displayvariante musst du selbst prüfen.
4. Bestätige das Löschen, wähle den Anschluss und warte bis zum Abschluss. Nach dem Neustart sollte das RaceDisplay-Logo erscheinen.
5. Fehlt der Anschluss, prüfe Kabel und USB-Treiber. Nutze bei Bedarf den Download-Modus laut Board-Anleitung. Bei unterbrochener Installation wiederhole den Vorgang mit dem vollständigen Paket. Eine Alternative mit esptool steht in `USB.txt`.

## Vorhandenes RaceDisplay per microSD aktualisieren

Voraussetzung ist eine für dein Board freigegebene Update-Datei. Sichere die Karte vor dem Update und sorge für eine durchgehende Stromversorgung.

1. Kopiere die Datei als `firmware.bin` direkt auf die oberste Ebene der Karte. Entferne ältere Update-Dateien aus dem Ordner `update` nach einer Sicherung.
2. Setze die Karte bei ausgeschaltetem Display ein. Starte das Gerät.
3. Öffne **Menü → Dienst → Update von SD**. Vergleiche die angezeigte Version mit deiner Auswahl.
4. Bestätige mit **Installieren**. Lass das Gerät während des Schreibens, des Neustarts und des anschließenden Selbsttests eingeschaltet.
5. Prüfe nach dem Selbsttest unter **Dienst** die installierte Version. Normalerweise dauert der Selbsttest etwa 30 Sekunden.

Erscheint wieder die alte Version, kann das Gerät nach einem fehlgeschlagenen Selbsttest zurückgewechselt haben. Prüfe Datei und Stromversorgung vor einem neuen Versuch.

Weiter zur [Einrichtung](einrichtung.md).
