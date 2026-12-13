# Firmware installieren

## Neues Board per USB

Nur für das **Waveshare ESP32-S3-Touch-LCD-4.3B mit 16 MB Flash**. Die Erstinstallation löscht alle Daten auf dem Board, auch Einstellungen und Gerätezugang.

1. Öffne diese Seite am Rechner in Chrome oder Edge. Verbinde nur das neue Board per USB-Datenkabel.
2. Klicke auf **USB-Installation vorbereiten**. Prüfe Modell und Version, bevor du dem Löschen zustimmst.
3. Wähle das USB-Gerät aus. Lass das Kabel angeschlossen, bis die Installation abgeschlossen ist und das Display neu startet.

**Offline installieren:** Prüfe die SHA-256-Prüfsumme des freigegebenen ZIP-Pakets. Bei Abweichung abbrechen. Entpacke das ZIP vollständig und öffne `Installation.html` in Chrome oder Edge. Bei USB-Problemen hilft `USB.txt` im Paket.

## Update per microSD

Wenn RaceDisplay schon läuft, nutze das SD-Update. Sichere vorher deine Karte.

1. Kopiere die freigegebene `firmware.bin` direkt auf die Karte, nicht in einen Ordner. Entferne alte Update-Dateien aus dem Ordner `update`.
2. Setze die Karte bei ausgeschaltetem Display ein. Schalte es ein und öffne **Menü → Dienst → Update von SD**.
3. Prüfe die Version und tippe auf **Installieren**. Lass das Display während des Updates, des Neustarts und des Selbsttests eingeschaltet.

Prüfe nach dem Selbsttest (etwa 30 Sekunden) die Version unter **Dienst**. Ist noch die alte Version aktiv, prüfe Datei und Stromversorgung.

Weiter zur [Einrichtung](einrichtung.md).
