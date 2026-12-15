# Firmware installieren

Prüfe zuerst das [Boardmodell](hardware.md). Die Firmware ist nur für das **Waveshare ESP32-S3-Touch-LCD-4.3B mit 16 MB Flash** vorgesehen. Wenn RaceDisplay bereits läuft, überspringe die USB-Installation und nutze das Update per WLAN oder microSD weiter unten, damit deine Einstellungen erhalten bleiben.

## Neues Board per USB

**Die USB-Installation löscht den gesamten Flash einschließlich Einstellungen und Gerätezugang.** Lass das Fahrzeug getrennt. Verbinde nur das neue Board per USB-Datenkabel mit dem Rechner.

### Online

1. Öffne den [Web-Installer](https://racedisplay.an-ri.com/install) am Rechner in Chrome oder Edge. Die Seite nennt das unterstützte Board und die Version, die installiert wird. Vergleiche das Board mit deinem.
2. Klicke auf **USB-Installation vorbereiten** und warte auf die Paketprüfung. Falls kein Paket verfügbar ist, nutze die Offline-Installation mit einer veröffentlichten Version.
3. Bestätige das Löschen. Klicke auf **USB-Gerät auswählen und installieren** und wähle das Board im Dialog des Browsers aus. Es erscheint als **USB JTAG/serial debug unit**. Bleibt die Liste leer, probiere ein anderes Kabel oder einen anderen USB-Anschluss. Ein reines Ladekabel zeigt kein Gerät.

### Offline

1. Lade auf der [Installationsseite](https://racedisplay.an-ri.com/install) das Offline-Paket herunter. Speichere die angezeigte Version und die SHA-256-Prüfsumme zusammen mit dem ZIP, bevor du die Internetverbindung trennst.
2. Prüfe das ZIP wie unten beschrieben. Entpacke es vollständig und öffne `Installation.html` in Chrome oder Edge. Lass `usb.js` im selben Ordner.
3. Prüfe Board und Version, bestätige das Löschen und wähle das USB-Gerät aus. Falls Web Serial fehlt, hilft `USB.txt` im ZIP.

Lass bei beiden Verfahren das Kabel angeschlossen, bis die Installation abgeschlossen ist und das Board neu startet. Prüfe anschließend Anzeige, Touch und Karte in [Schritt 3 des Tischtests](bauanleitung.md).

### ZIP vor dem Entpacken prüfen

Ersetze `DATEI.zip` durch den tatsächlichen Dateinamen. Führe im Downloadordner unter Windows in PowerShell `Get-FileHash -Algorithm SHA256 "DATEI.zip"` aus, unter macOS `shasum -a 256 "DATEI.zip"` oder unter Linux `sha256sum "DATEI.zip"`. Vergleiche die vollständige Prüfsumme mit der gespeicherten SHA-256-Angabe. Bei Abweichung abbrechen und das Paket samt Prüfsumme erneut abrufen.

Bei [GitHub Releases](https://github.com/Asdoos/RaceDisplay/releases) kann eine ältere Version liegen. Nutze dort das RaceDisplay-ZIP unter **Assets** und den Eintrag für genau diesen Dateinamen in `SHA256SUMS` desselben Releases. Version 592 hat einen deutschen Installer.

## Update per WLAN

Mit der öffentlichen Firmware kannst du ohne Konto und ohne Portal-Kopplung nach Updates suchen. Verbinde das Display im Stand mit einem WLAN mit Internetzugang. Öffne **Menü → Dienst → Nach Update suchen**. Prüfe die Version vor dem Bestätigen. Lass das Display während des Neustarts und des Selbsttests eingeschaltet. Falls die Suche fehlschlägt, nutze die Anleitung für microSD.

## Update per microSD

1. Sichere die Karte. Lade das Offline-ZIP herunter und prüfe es wie oben beschrieben. Fahre nur fort, wenn die Version neuer ist als die auf dem Display. Entpacke es und kopiere nur `firmware.bin` aus der obersten Ebene des ZIPs direkt auf die Karte. Das Display bietet auch `.bin`-Dateien aus einem Ordner `update` an, den ein früherer Download angelegt haben kann. Verschiebe solche Dateien auf den Rechner, damit nur die neue angeboten wird.
2. Trenne das Display vom Strom, setze die Karte ein und stecke es wieder an. Öffne **Menü → Dienst → Update von SD**. Solange die Anzeige noch auf Englisch steht, heißt der Weg **Menu → Service → Update from SD**.
3. Prüfe die Version und tippe auf **Installieren**. Lass das Display während des Updates, des Neustarts und des Selbsttests eingeschaltet.
4. Prüfe nach etwa 30 Sekunden unter **Dienst** die Version und kontrolliere deine Einstellungen. Ist noch die alte Version aktiv, prüfe Datei und Stromversorgung. Weitere Hinweise findest du in der [Fehlersuche](faq.md).

Liegt auf der Karte die Version, die bereits läuft, meldet das Display das und du kannst das Update überspringen. Direkt nach einer USB-Installation gibt es nichts Neueres zu installieren.

Weiter zur [Einrichtung](einrichtung.md).
