# Anschlussplan für den Referenzaufbau

| Quelle | Ziel am Waveshare-Board | Funktion |
|---|---|---|
| OBD-II, Kontakt 6 | CANH | CAN High |
| OBD-II, Kontakt 14 | CANL | CAN Low |
| Zündungsplus, Klemme 15, über eigene Sicherung | VIN | Geschaltete Versorgung |
| Geeigneter Fahrzeugmassepunkt | GND | Rückleitung der Versorgung |
| OBD-II, Kontakt 16 | Frei lassen und isolieren | Batteriespannung, kann bei ausgeschalteter Zündung anliegen |

**Klemme 15** ist die Bezeichnung für geschaltetes Plus im Bordnetz. Sie bezeichnet hier keinen Kontakt am OBD-Stecker.

Grundlagen sind die [Anschlussübersicht von Waveshare](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3B) und die [OBD-II-Belegung von CSS Electronics](https://www.csselectronics.com/pages/obd2-explained-simple-intro). Für das konkrete Fahrzeug ist der Stromlaufplan maßgeblich.

Zurück zur [Bauanleitung](bauanleitung.md).
