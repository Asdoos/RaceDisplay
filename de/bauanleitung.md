# Display aufbauen und testen

Du brauchst das [passende Display](hardware.md), ein USB-Datenkabel und eine microSD-Karte (FAT32 oder exFAT). Lass das Auto beim Test getrennt.

## 1. Speicherkarte einsetzen

Lege das Display auf eine trockene, nichtleitende Unterlage. Schiebe die Karte bei ausgeschaltetem Gerät in den markierten TF-Steckplatz. Wenn sie klemmt, prüfe die Ausrichtung.

## 2. Display anschließen

Verbinde das Display per USB direkt mit dem Rechner. Erkennt er das Gerät nicht, probiere ein anderes Datenkabel oder einen anderen USB-Anschluss.

**Neues Board oder Werkssoftware?** [Installiere RaceDisplay per USB](installation.md). Kehre nach dem Neustart zu Schritt 3 zurück.

**RaceDisplay läuft bereits?** Gehe direkt zu Schritt 3. Nutze für eine neuere Version das [Update per microSD](installation.md).

## 3. RaceDisplay testen

- [ ] Die Startseite erscheint.
- [ ] Das Menü oben links lässt sich öffnen und schließen.
- [ ] Es erscheint keine Kartenwarnung. Bei fehlender oder unlesbarer Karte zeigt das Display ein Banner und eine rote Markierung **SD**. Warte nach dem Einsetzen bis zu 30 Sekunden.
- [ ] Nach einem Neustart erscheint die Startseite wieder. Das Display hat keinen Schalter. Ziehe das USB-Kabel ab, um es auszuschalten, und stecke es wieder an, um es einzuschalten.

Ohne Auto und RaceBox fehlen Messwerte. Das ist normal. Bei Problemen hilft die [Fehlersuche](faq.md).

**Beispiel aus dem Simulator.** Die Werte im Bild sind simuliert. Beim Tischtest prüfst du die Bedienung, nicht die angezeigten Zahlen.

![Simulierte Rundenzeiten auf dem Display](../bilder/seite-1.png)

## 4. Gehäuse montieren

1. Ziehe das USB-Kabel ab und entnimm die Karte. Lege Front, Rückdeckel und USB-Kragen bereit. Prüfe, ob die vier M2-Gewindeeinsätze in der Front bündig sitzen.
2. Lass die Schutzfolie auf dem vormontierten Klebeband und lege das Display probeweise in die Front. Richte USB-Buchse und TF-Steckplatz an den Aussparungen aus. Setze den separat gedruckten USB-Kragen an der Buchse ein und prüfe seine Lage vor dem Schließen. Prüfe den Sitz ohne Druck auf das Glas.
3. Wenn alle Öffnungen fluchten, nimm das Display wieder heraus. Ziehe die Schutzfolie vom Klebeband ab und klebe das Display in der geprüften Position in die Front. Fehlt das Band, kläre die Befestigung vor dem Zusammenbau.
4. Setze den Rückdeckel auf. Die vier Eckbohrungen müssen mit den Einsätzen fluchten. Prüfe den Kabelabgang und achte darauf, dass keine Leitung eingeklemmt ist.
5. Setze vier Schrauben M2 × 16 mm an und ziehe sie gleichmäßig über Kreuz an. Wenn der Deckel absteht oder sich verspannt, prüfe die Ausrichtung, statt die Teile mit den Schrauben zusammenzuziehen.
6. Prüfe, ob sich Karte und USB-Stecker ohne Druck aufs Gehäuse einsetzen lassen. Wiederhole den Tischtest aus Abschnitt 3. Anzeige, Touch und Kartenerkennung müssen wie vor der Montage funktionieren.

## 5. Halterung am Beispiel des Leon 5F

![Maßzeichnung von Gehäuse und 15°-Adapterplatte in Millimetern](../bilder/mount.svg)

**A – Gehäuse.** Außenmaß 115,8 × 85 × 21,6 mm. Der Lochabstand der vier Gehäuseschrauben beträgt 99 × 73,2 mm.

**B – 15°-Adapterplatte.** Die flache Auflage misst 119,89 × 78,5 mm. Plane für die gesamte geneigte Platte 121,2 × 78,5 × 34,87 mm ein. Die beiden Langlöcher sind 3,4 × 67,4 mm groß und liegen 38 mm auseinander. Die 64 mm bezeichnen den Abstand der Rundungsmittelpunkte je Langloch. Die Zeichnung dient zur Maßkontrolle, nicht als Bohrschablone.

1. Vergleiche den Einbauort links vom Lenkrad mit der Abbildung zum [ProClip 804891](https://www.brodit24.de/Brodit-ProClip/Seat/Leon/Brodit-ProClip-804891-fuer-Seat-Leon.html). Folge für den Clip der Anleitung von Brodit.
2. Die flache Seite der Adapterplatte liegt direkt am ProClip an. Prüfe vor dem Verschrauben die Langlöcher und den Platz für die Schraubenköpfe. Ein zweiter Brodit-Adapter entfällt. Die Schraubengröße für diese Verbindung ist noch offen.
3. Setze die Führungen am Rückdeckel auf die Platte und prüfe im Stand, ob sich das Display ohne Werkzeug aufschieben und abnehmen lässt. Kabel dürfen den Weg nicht blockieren.

> **Stand des Referenzaufbaus.** Die zusätzliche Sicherungsschraube an der Führung wird am Referenzfahrzeug nicht verwendet. Die Adapterplatte selbst bleibt mit dem ProClip verschraubt. Der Halt während der Fahrt ist noch nicht freigegeben.

Weiter zur [Einrichtung](einrichtung.md). Der [allgemeine Anschlussplan](anschlussplan.md) beschreibt den Prüfstand für den späteren Fahrzeugeinsatz.
