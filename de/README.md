# RaceDisplay selbst bauen

[English](../README.md)

Mit RaceDisplay kannst du auf einem 4,3-Zoll-Touchscreen deine Runde verfolgen und später im Fahrerportal auswerten. Für Rundenzeiten mit einer RaceBox brauchst du keine OBD-Verbindung. Welche Motordaten du zusätzlich einblenden kannst, hängt von deinem Fahrzeug ab.

Das Projekt ist für Trackdays und den privaten, nichtkommerziellen Nachbau gedacht. Firmware und Portal sind kostenlos. Der Quellcode bleibt privat. Es gelten die [Lizenz und Nutzungsbedingungen](LICENSE.md).

> **Öffentliche Beta** · Die Firmware für fabrikneue Boards ist freigegeben und lässt sich per USB installieren. Teste das Board zuerst am Tisch. Der feste Einbau am Zündungsplus wird noch geprüft und ist nicht freigegeben.

Für das **Waveshare ESP32-S3-Touch-LCD-4.3B (16 MB Flash)** kannst du den [Web-Installer](https://racedisplay.an-ri.com/install) nutzen. Auf derselben Seite findest du das Offline-ZIP und seine SHA-256-Prüfsumme für USB-Installation und microSD-Updates. Die [Installationsanleitung](installation.md) erklärt beide Wege.
Auf [GitHub Releases](https://github.com/Asdoos/RaceDisplay/releases) kann eine ältere Version liegen. Prüfe das ZIP von dort mit der zugehörigen Datei `SHA256SUMS`.

## Was möchtest du ausprobieren?

| Ziel | Was du dafür brauchst |
|---|---|
| Anzeige und Touch am Tisch testen | Board, USB-Datenkabel und Rechner. Für den Speichertest zusätzlich eine microSD-Karte. |
| Fahrzeugwerte anzeigen | Zusätzlich passendes Fahrzeugprofil, OBD-Kabel und Stromversorgung |
| Rundenzeiten und Delta sehen | RaceBox Mini oder Mini S mit Satellitenempfang und das passende Streckenlayout |
| Fahrten und Bestzeiten speichern | microSD-Karte |

## Vom Einkauf bis zur ersten Fahrt

1. Prüfe [Fahrzeug und Messwerte](fahrzeuge.md), bevor du Teile bestellst.
2. Vergleiche die [Hardwarevarianten](hardware.md) und rechne mit der [Einkaufsliste](einkaufsliste.md) deinen Bedarf aus.
3. Folge der [Bauanleitung](bauanleitung.md) und [installiere die Firmware](installation.md).
4. [Richte das Display ein](einrichtung.md) und probiere die [Bedienung](bedienung.md) im Stand aus.
5. Prüfe vor dem Trackday, [was offline funktioniert](offline.md). Bei Problemen hilft die [Fehlersuche](faq.md). Die [Roadmap](roadmap.md) zeigt, was verfügbar und was geplant ist.

## Ansichten aus dem Simulator

![Rundenzeiten](../bilder/seite-1.png)
![Temperaturen](../bilder/seite-2.png)
![Zeitvergleich](../bilder/seite-3.png)

Die Anzeigen verwenden Beispieldaten. Installationspakete findest du unter **Releases**.
Wähle unter **Issues** die Vorlage für Nachbauprobleme oder Fahrzeugtests.
