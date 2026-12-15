# Erster Start mit RaceDisplay

Beginne mit dem [Tischtest](bauanleitung.md). Für die Grundeinstellungen brauchst du kein WLAN. Auf zweisprachiger Firmware ist Englisch voreingestellt. Öffne **Settings → Display → Language**, wähle **Deutsch** und bestätige den Neustart. Die Sprache und die Maßeinheiten lassen sich unabhängig voneinander einstellen.

Neuere Firmware öffnet beim ersten Start und nach dem Zurücksetzen auf Werkseinstellungen einen **Einrichtungsassistenten**. Er führt durch Sprache, Einheiten, Prüfung der Speicherkarte, Fahrzeug, RaceBox, WLAN und Fahrerportal. Wählst du die andere Sprache, startet das Display einmal neu und macht bei den Einheiten weiter. Mit **Weiter** übergehst du jeden Schritt, mit **Einrichtung überspringen** verlässt du den Assistenten. So erreichst du die Anzeige auch ohne Fahrzeug, RaceBox, Internet oder Konto. Unter **Einstellungen → System → Einrichtungsassistent** startest du ihn erneut. Seine letzte Seite und **Einstellungen → System → Demo-Runde** zeigen eine simulierte Runde ohne Fahrzeug. In der Statusleiste steht dabei DEMO, es wird nichts aufgezeichnet, und ein Tipp auf DEMO beendet sie. Startet deine Firmware direkt mit der Anzeige, stellst du dasselbe wie unten beschrieben im Menü ein.

## Uhrzeit und Anzeige

Öffne über die drei Striche oben links das Menü. Unter **Einstellungen** kannst du Uhrzeit und Einheiten wählen. Wenn die Uhr zunächst `--:--` zeigt, stelle sie von Hand oder warte auf die Zeit der RaceBox. Über **Seiten** wählst du eine Anzeige aus.

## RaceBox verbinden

1. Schalte die RaceBox Mini oder Mini S ein und bringe sie für den Empfangstest ins Freie.
2. Öffne **Einstellungen → RaceBox**, aktiviere Bluetooth und tippe auf **Suchen**.
3. Wähle dein Gerät aus. Aktiviere bei Bedarf **Automatisch verbinden**.
4. Prüfe im Menü das Satellitensymbol. Grün bedeutet, dass eine dreidimensionale Positionsbestimmung vorliegt.

## Streckenlayout kontrollieren

Öffne **Strecke** und vergleiche die gewählte Variante mit dem tatsächlich gefahrenen Layout. Eine Bluetooth-Verbindung allein liefert keine Startlinie. Bei leerer Liste brauchst du ein [Streckenpaket](offline.md).

## Fahrzeugprofil prüfen

Öffne **Fahrzeuge** und prüfe das aktive Fahrzeug. Über **Hinzufügen** kannst du ein weiteres anlegen. Neue Fahrzeuge starten mit dem allgemeinen OBD-II-Profil. Prüfe die [verfügbaren Messwerte](fahrzeuge.md) an deinem Auto, bevor du Warnungen oder Schaltblitz konfigurierst.

## Optional mit dem Fahrerportal verbinden

Verbinde das Display über **Einstellungen → WLAN → Netz hinzufügen** mit einem 2,4-GHz-Netz. Für ein neues Konto öffne im [Fahrerportal](https://racedisplay.an-ri.com/app) **Kostenlos registrieren** und fordere einen Link an. Folge dem Link innerhalb von 30 Minuten. Bei einem vorhandenen Konto ohne E-Mail öffne nach der Anmeldung **Passwort → E-Mail-Adresse hinterlegen**. Kopiere den Link aus der Mail in das Formular und bestätige mit deinem aktuellen Passwort. Unter **Passwort** kannst du ein Konto ohne zugeordnete Geräte auch wieder löschen.

Für die Kopplung brauchst du ein Fahrerkonto und WLAN mit Internet. Bleibe im Stand und beende eine laufende Session. Wenn das Display bereits einen Gerätezugang hat, kannst du diesen weiterverwenden.

1. Öffne am Display **Menü → Dienst → Code anfordern**.
2. Melde dich im Fahrerportal an. Öffne **Meine Geräte → Display verbinden**.
3. Gib den achtstelligen Code und einen Namen für dein Display ein. Wähle **Code übermitteln**. Der Code gilt fünf Minuten.
4. Tippe am Display auf **Prüfen**. Nur wenn dein eigener Benutzername erscheint, wähle **Bestätigen → Verbinden**. Bei einem fremden Namen wähle **Neuer Code**.
5. Tippe im Portal auf **Geräteliste aktualisieren**. Du kannst nun deine Offline-Strecken auswählen. Der automatische Upload bleibt zunächst ausgeschaltet.

Falls die Zeit abläuft oder der Dienst neu startet, fordere einen neuen Code an. Nach einem Verbindungsabbruch beim Bestätigen kannst du die Bestätigung wiederholen.

### Gerät trennen oder weitergeben

Wähle im Portal unter **Meine Geräte** das richtige Display und dann **Verbindung trennen**. Bisherige Fahrten bleiben in deinem Konto. Wähle danach am Display **Dienst → Zugang entfernen**. Dieser zweite Schritt löscht nur den lokalen Zugang.

Entferne vor einer Weitergabe die microSD-Karte und setze das Display auf Werkseinstellungen zurück. Auf der Karte können noch Fahrten und Sicherungen mit Zugangsdaten liegen. Verwende bei einem gebrauchten Display eine eigene, leere Karte.

Weiter zur [Bedienung](bedienung.md).
