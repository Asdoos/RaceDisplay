# Ohne Internet auf die Strecke

Ein eingerichtetes RaceDisplay kann Fahrzeugdaten anzeigen, die RaceBox per Bluetooth empfangen und Sessions auf microSD speichern. Für Rundenzeiten muss das passende Streckenlayout bereits auf dem Gerät sein.

## Vor der Abfahrt

1. Schalte WLAN am Display aus und starte es erneut.
2. Prüfe unter **Strecke**, ob das gewünschte Layout vorhanden ist.
3. Prüfe Speicherkarte, Uhrzeit und RaceBox-Empfang im Freien.

## Eigene Rundkurse ohne Portal

Lade den [Offline-Editor](downloads/strecken.html) herunter und öffne die gespeicherte HTML-Datei lokal. Im entpackten Installationspaket steht sie unter `docs/downloads/`. Trage für jeden Rundkurs einen Namen, die beiden Endpunkte der Start-Ziel-Linie und die Mindestzeit ein. Nutze selbst ermittelte Koordinaten. Speichere alle gewünschten Strecken gemeinsam als `index.json`. Für diese Linien brauchst du keine Umrissdateien. Der Editor arbeitet ohne Netz und speichert keine Eingaben nach dem Schließen.

Für einen reinen Importtest gibt es ein [Beispielpaket](downloads/index.json) mit einer erfundenen Linie. Die Strecke „Demo - nur Importtest“ ist für die Funktionsprüfung gedacht.

**Sichere die bestehende Auswahl.** Der Import ersetzt das bisherige Paket. Ein späterer Portalabgleich kann eigene Strecken wieder ersetzen. Bewahre die Originaldatei auf.

## Strecken von der Karte übernehmen

Wenn du bereits ein kompatibles RaceDisplay-Streckenpaket besitzt, kopiere seinen Inhalt so auf die Karte, dass die Indexdatei vom Kartenstamm aus unter `racedisplay/tracks/index.json` liegt. Lege die mitgelieferten Umrissdateien mit der Endung `.rdol` daneben. Behalte die Dateinamen bei.

Setze die Karte bei ausgeschaltetem Display ein. Beim Start prüft das Gerät das Paket. Kontrolliere danach die Liste unter **Strecke**. Eine einzelne GPS-Aufzeichnung ersetzt das Paket nicht.

Nach erfolgreichem Import heißt die Datei normalerweise `index.json.done`. Die Firmware enthält keine vorinstallierten Strecken. Eine bereits installierte Firmware lässt sich [per Karte aktualisieren](installation.md).

Zurück zur [Übersicht](README.md).
