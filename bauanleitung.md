# Zusammenbau und Tischtest

Beginne auf einer sauberen, trockenen, nichtleitenden Unterlage. Lass das Fahrzeug während des gesamten Tischtests getrennt. Du brauchst das [passende Board](hardware.md), ein USB-Datenkabel und eine microSD-Karte.

## 1. Teile prüfen

1. Vergleiche Modell und Anschlüsse mit der [Hardwareübersicht](hardware.md). Kontrolliere die Platine auf lose oder verbogene Teile.
2. Halte das Display probeweise ins Gehäuse. Prüfe, ob die Schraubklemme Platz hat und die Karte entnommen werden kann. Lass die Rückseite für den Test zugänglich.
3. Sichere vorhandene Kartendaten am Rechner. Verwende eine Karte mit FAT32 oder exFAT. Formatieren löscht die vorhandenen Daten.
4. Setze die Karte bei stromlosem Display entsprechend der Markierung am TF-Steckplatz ein. Bei Widerstand die Ausrichtung prüfen.

**Kontrolle** · Die Karte sitzt im Steckplatz. USB-C ist frei zugänglich. An den Schraubklemmen liegt keine Spannung an.

## 2. USB-Verbindung prüfen

Verbinde das Board direkt mit dem Rechner. Prüfe, ob ein neues USB-Gerät erscheint und beim Abziehen wieder verschwindet. Bleibt die Geräteliste unverändert, teste ein anderes Datenkabel und einen anderen USB-Port.

**Bei einem fabrikneuen Board endet der Test vorerst hier.** Das vorinstallierte Herstellerprogramm kann eine andere Anzeige zeigen. Lies vor dem Löschen des Boards die [Installationshinweise](installation.md).

## 3. RaceDisplay am Tisch testen

Mit bereits installierter RaceDisplay-Firmware kannst du Folgendes prüfen.

- [ ] Nach dem Einschalten erscheinen Logo und Startseite.
- [ ] Das Symbol oben links öffnet das Menü. Zurück führt wieder zur Anzeige.
- [ ] Die Karte löst keine dauerhafte Fehlermeldung aus. Bei Kartenfehlern hilft die [Fehlersuche](faq.md).
- [ ] Nach dem Aus- und Einschalten startet das Gerät erneut.

Ohne Auto und RaceBox fehlen Messwerte. Das ist bei diesem Test zu erwarten. Für einen Empfangstest folge der [Einrichtung](einrichtung.md).

## 4. Gehäuse und Halterung anpassen

Trenne das USB-Kabel. Befestige das Board an den vorgesehenen Montagepunkten des Gehäuses. Prüfe vor dem Schließen, dass weder das Displayglas unter Druck steht noch Leitungen eingeklemmt werden. Wiederhole danach den Tischtest.

Prüfe die geplante Position im stehenden Fahrzeug. Sichtfeld, Instrumente, Bedienelemente, Pedale und Airbagbereiche müssen frei bleiben. Plane genug Platz für den Kabelabgang und eine Zugentlastung ein.

## 5. Fahrzeugeinbau vorbereiten

Der [Anschlussplan](anschlussplan.md) beschreibt den geplanten Aufbau für den Kfz-Fachbetrieb. Die Prüfung beim Anlassen, bei Start-Stopp und bei wiederholtem Abschalten während der Aufzeichnung steht noch aus. **Der feste Einbau ist noch nicht freigegeben.**
