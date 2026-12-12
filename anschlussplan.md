# Anschlussplan für den Referenzaufbau

**Planungsstand für den Kfz-Fachbetrieb** · Der Aufbau ist für den Seat Leon Cupra 5F vorgesehen. Vor dem Einbau fehlen noch die Tests der Versorgung über Zündungsplus. Die Tabelle zeigt Signalnamen und keine Ansicht der Steckerfront.

| Quelle | Ziel am Waveshare-Board | Funktion |
|---|---|---|
| OBD-II, Kontakt 6 | CANH | CAN High |
| OBD-II, Kontakt 14 | CANL | CAN Low |
| Zündungsplus, Klemme 15, über eigene Sicherung | VIN | Geschaltete Versorgung |
| Geeigneter Fahrzeugmassepunkt | GND | Rückleitung der Versorgung |
| OBD-II, Kontakt 16 | Frei lassen und isolieren | Batteriespannung, kann bei ausgeschalteter Zündung anliegen |

**Klemme 15** ist die Bezeichnung für geschaltetes Plus im Bordnetz. Sie bezeichnet hier keinen Kontakt am OBD-Stecker.

## Vor dem Anschluss klären

- Den fahrzeugspezifischen Stromlaufplan und die Beschriftung der Schraubklemme prüfen. Die Ansicht von der Kabelseite kann gegenüber der Steckseite gespiegelt sein. Die Kontaktbelegung am abgezogenen Kabel durchmessen. Aderfarben sind herstellerabhängig.
- Masseführung für Versorgung und CAN anhand des Fahrzeugplans bestimmen. OBD-Kontakt 4 ist Fahrzeugmasse, Kontakt 5 Signalmasse. Keine pauschale Brücke zwischen beiden vorsehen.
- Leitungsquerschnitt, Sicherung, Abgriff und Schutz gegen Spannungsspitzen für das Fahrzeug auslegen. Der Wert der Sicherung ist noch nicht festgelegt.
- Die Stellung des CAN-Abschlussschalters für den Fahrzeugbus prüfen. Die Abschlusswiderstände eines separaten Prüfstands lassen sich nicht pauschal auf das Fahrzeug übertragen.
- Ungenutzte Adern einzeln isolieren und gegen Zug und Scheuern sichern. USB beim geplanten Fahrzeugbetrieb getrennt lassen.

## Noch ausstehende Prüfungen

Vor der Freigabe müssen Versorgung und Neustartverhalten beim Anlassen sowie bei Start-Stopp dokumentiert werden. Zusätzlich ist ein Test mit 100 Abschaltungen während der Aufzeichnung und anschließender Dateisystemprüfung vorgesehen.

Grundlagen sind die [Anschlussübersicht von Waveshare](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3B) und die [OBD-II-Belegung von CSS Electronics](https://www.csselectronics.com/pages/obd2-explained-simple-intro). Für das konkrete Fahrzeug ist der Stromlaufplan maßgeblich.

Zurück zur [Bauanleitung](bauanleitung.md).
