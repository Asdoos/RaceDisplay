# Ohne Internet auf die Strecke

Ein eingerichtetes RaceDisplay kann Fahrzeugdaten anzeigen, die RaceBox per Bluetooth empfangen und Sessions auf microSD speichern. Für Rundenzeiten muss das passende Streckenlayout bereits auf dem Gerät sein.

## Vor der Abfahrt

1. Schalte WLAN am Display aus und starte es erneut.
2. Prüfe unter **Strecke**, ob das gewünschte Layout vorhanden ist.
3. Prüfe Speicherkarte, Uhrzeit und RaceBox-Empfang im Freien.

## Eigene Rundkurse ohne Portal

Lade den [Offline-Editor](../downloads/strecken.html) herunter und öffne die gespeicherte HTML-Datei lokal. Öffne die Datei auf GitHub und wähle **Download raw file**. Im entpackten Installationspaket steht sie unter `docs/downloads/`. Trage für jeden Rundkurs einen Namen, die beiden Endpunkte der Start-Ziel-Linie und die Mindestzeit ein. Nutze selbst ermittelte Koordinaten. Speichere alle gewünschten Strecken gemeinsam als `index.json`. Für diese Linien brauchst du keine Umrissdateien. Der Editor arbeitet ohne Netz und speichert keine Eingaben nach dem Schließen.

Für einen reinen Importtest gibt es ein [Beispielpaket](../downloads/index.json) mit einer erfundenen Linie. Die Strecke „Demo - nur Importtest“ ist für die Funktionsprüfung gedacht.

**Sichere die bestehende Auswahl.** Der Import ersetzt das bisherige Paket. Ein späterer Portalabgleich kann eigene Strecken wieder ersetzen. Bewahre die Originaldatei auf. Kopiere vor dem nächsten Import den Ordner `racedisplay/tracks` von der Karte auf den Rechner. Ist `index.json.done` noch vorhanden, enthält sie den letzten erfolgreichen Kartenimport. Der nächste Import ersetzt diese Datei. Zum erneuten Import kopiere sie als `index.json` zusammen mit den zugehörigen `.rdol`-Dateien zurück. Spätere Änderungen aus dem Portal sind in dieser Kopie nicht enthalten.

## Strecken von der Karte übernehmen

Kopiere deine eigene `index.json` oder das Beispiel so auf die Karte, dass die Datei vom Kartenstamm aus unter `racedisplay/tracks/index.json` liegt. Lege auf einer leeren Karte zuerst die Ordner `racedisplay` und `tracks` an. Wenn du ein vollständiges RaceDisplay-Streckenpaket bekommen hast, lege dessen Umrissdateien mit der Endung `.rdol` neben die Indexdatei. Behalte die Dateinamen bei.

Trenne das Display vom Strom, setze die Karte ein und stecke es wieder an. Beim Start prüft das Gerät das Paket. Die Liste unter **Strecke** zeigt danach deine Rundkurse. Beim Beispiel steht dort „Demo - nur Importtest“. Eine einzelne GPS-Aufzeichnung ersetzt das Paket nicht.

Nach erfolgreichem Import heißt die Datei auf der Karte `index.json.done`. Ist der Name unverändert und die Liste gleich geblieben, hat das Display die Datei nicht übernommen. Erstelle sie mit dem Editor neu. Die Firmware enthält keine vorinstallierten Strecken. Eine bereits installierte Firmware lässt sich [per Karte aktualisieren](installation.md).

Zurück zur [Übersicht](README.md).
