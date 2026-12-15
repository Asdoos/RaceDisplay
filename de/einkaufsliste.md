# Einkaufsliste

Beginne mit dem Tischtest. Für Rundenzeiten ergänzt du eine RaceBox, für Fahrzeugwerte ein OBD-Kabel. Beides lässt sich kombinieren. Die Halterung kannst du auch nach dem Tischtest kaufen.

## Kostenrahmen für Deutschland · Dezember 2026

| Aufbau | Geschätzte Summe | Enthalten |
|---|---|---|
| Tischtest | 45–85 € | Board, microSD und USB-Datenkabel, je nach vorhandenem Zubehör |
| Leon-Referenzaufbau ohne GPS | 125–220 € | Teile für den Tischtest, ProClip, selbst gedrucktes Gehäuse mit Adapterplatte, Befestigungsmaterial und OBD-Kabel |
| Gleicher Aufbau mit GPS | 315–540 € | Referenzaufbau und eine RaceBox Mini oder Mini S |

Die Spannen dienen zur Orientierung und basieren auf den unten verlinkten Angeboten. Am unteren Ende rechnen wir mit vorhandenem Zubehör, am oberen mit dem Kauf einer [500-g-Spule PA12-CF](https://filamentsdb.com/de/filaments/fiberlogy-pa12-cf-black). Versand, Rechner, Kartenleser, Werkzeug, Drucker, Fahrzeugverkabelung, Stromversorgung und Werkstattkosten kommen je nach Bedarf hinzu. Wenn du Druckteile benötigst, frage den Preis separat an.

## Tischtest

| Menge | Teil | Auswahl und Bezugsquelle |
|---|---|---|
| 1 | [Waveshare ESP32-S3-Touch-LCD-4.3B](https://www.waveshare.com/esp32-s3-touch-lcd-4.3b.htm) | **27848**, 16 MB Flash, ohne Gehäuse. [Herstellerangaben](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3B). Prüfe vor dem Nachkauf, ob die 16-polige Schraubklemme beiliegt. Siehe [Boardvarianten](hardware.md). |
| 1 | USB-Datenkabel | USB-C am Display, passender Stecker am Rechner. Ein reines Ladekabel eignet sich nicht für die Installation. |
| 1 | microSD-Karte | 8–32 GB empfohlen, FAT32 oder exFAT. Für Speichertest, Offline-Streckenimport, Aufzeichnungen und Kartenupdates. [Beispielkarten](https://www.berrybase.de/multimedia-office/speicherkarten-usb-sticks/) |
| 1 | Rechner mit internem oder externem Kartenleser | Chrome oder Edge für die USB-Installation. Mit dem Kartenleser überträgst du Dateien. |

## Gehäuse und Halterung

**Mechanischer Bausatz auf Anfrage.** Schreib an [admin@race-display.com](mailto:admin@race-display.com). Enthalten sind Gehäuse mit USB-Kragen, eine Adapterplatte nach Wahl, montierte Gewindeeinsätze und passende Schrauben. Display, Elektronik und Fahrzeughalter beschaffst du selbst. Mit dem Bausatz kannst du die ersten drei Zeilen überspringen. Die Druckdateien sind noch nicht veröffentlicht. Sie folgen nach dem Probedruck, siehe [Roadmap](roadmap.md).

| Menge | Teil | Referenzaufbau |
|---|---|---|
| 1 Satz | Gehäuse mit USB-Kragen | Front, Rückdeckel und Kragen aus PA12-CF. Drucke den Kragen separat. Der Probedruck der neuen Dateien steht noch aus. |
| 1 | Adapterplatte | Am Referenzfahrzeug sind 15° montiert. Alternativen sind die gerade Platte und 10°. Du brauchst nur eine Variante. |
| 4 Paar | [ruthex RX-M2x4](https://www.ruthex.de/collections/gewindeeinsatze/products/ruthex-gewindeeinsatz-m2-70-stuck-rx-m2x4-messing-gewindebuchsen) und Schrauben M2 × 16 mm | Für die vier Gehäuseecken. Prüfe, ob die Schraubenköpfe in die Senkungen mit Ø 4,2 mm und 2,5 mm Tiefe passen. |
| 1 | [Brodit ProClip 804891](https://www.brodit24.de/Brodit-ProClip/Seat/Leon/Brodit-ProClip-804891-fuer-Seat-Leon.html) | Seat Leon 5F, links vom Lenkrad. Prüfe Modelljahr und Armaturenbrett. Die Platte wird direkt auf den Clip geschraubt. Vergleiche andere Halter mit der [Maßzeichnung](bauanleitung.md). |
| 1 Satz | Schrauben für Platte und ProClip | Anzahl, Länge und Kopfform sind noch ungeklärt. Die vier M2 × 16 mm sind ausschließlich für das Gehäuse vorgesehen. |

Am Referenzdisplay war das Klebeband bereits angebracht. Prüfe vor dem Kauf von zusätzlichem Klebeband den Lieferumfang deines Displays.

Du brauchst zu den Schraubenköpfen passende Schraubendreher. Für den Eigendruck benötigst du zusätzlich einen für PA12-CF geeigneten Drucker und Werkzeug zum Einsetzen der Gewindeeinsätze.

## Optionale Funktionen und Fahrzeugeinbau

| Menge | Zweck | Auswahl |
|---|---|---|
| 1 | GPS-Rundenzeiten und Live-Delta | [RaceBox Mini oder Mini S](https://racebox-shop.eu/) und das passende [Streckenlayout](offline.md). OBD ist optional. |
| 1 | [Fahrzeugwerte](fahrzeuge.md) | 16-poliger J1962-Stecker mit offenen Leitungsenden und dokumentierter Belegung. Miss den Kabelweg aus. [KDS 38072-D5](https://kds-online.de/de/obd-2-kabel-offen-l-d3-5-0m-hiq-plus-j1962m-typ-b-offen.html) zeigt nur die Kabelart. Dieses Modell und seine Länge sind nicht erprobt. |
| 1 Satz | Fahrzeugversorgung und Kabelschutz | Anschlussteile, Sicherung, Leitungen, Isolierung, Scheuerschutz und Zugentlastung einplanen. Die Auswahl übernimmt ein Kfz-Fachbetrieb. Lies vor dem Kauf den [Prüfstand zum Anschluss](anschlussplan.md). |

Weiter zu [Aufbau und Tischtest](bauanleitung.md).
