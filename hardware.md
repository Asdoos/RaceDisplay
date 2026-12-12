# Welches Display passt?

Prüfe die **vollständige Modellbezeichnung** im Angebot. Die Zahl 4.3 allein beschreibt die Größe. Für den Referenzaufbau ist der Zusatz **B** entscheidend.

| Waveshare-Modell | Artikelnummer | Auswahlhilfe |
|---|---|---|
| ESP32-S3-Touch-LCD-4.3B | 27848 | Referenzboard ohne Gehäuse. Plane ein passendes Gehäuse ein. |
| ESP32-S3-Touch-LCD-4.3B-BOX | 28141 | Variante mit Gehäuse. Prüfe vor dem Kauf den Platz für Kabel und Halter. Der Einbau dieser Variante ist noch nicht erprobt. |

Das Referenzboard kombiniert ein Touchdisplay mit 800 × 480 Pixeln, einen ESP32-S3 mit 16 MB Flash und 8 MB PSRAM, einen CAN-Anschluss und einen microSD-Steckplatz. Der CAN-Transceiver ist bereits auf der Platine. Ein ELM327-Bluetooth-Adapter ist für diesen Aufbau ungeeignet.

## Anschlüsse erkennen

| Beschriftung | Verwendung |
|---|---|
| USB-C | Daten und 5-V-Versorgung am Tisch |
| TF | microSD-Karte für Aufzeichnungen und Updates |
| CANH und CANL | Diagnoseverbindung zum Fahrzeug |
| VIN und GND | Separater Gleichspannungseingang für die Fahrzeugversorgung |

Vergleiche deine Platine mit der [Waveshare-Abbildung der Anschlüsse](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3B). Der Hersteller nennt für den Gleichspannungseingang 7–36 V. Diese Angabe allein belegt keine Eignung für Spannungsspitzen im Fahrzeug.

Weiter zur [Einkaufsliste](einkaufsliste.md).
