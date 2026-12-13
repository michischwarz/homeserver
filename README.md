# Homeserver

My homeserver configuration, managed with Docker Compose and Caddy.

## CalDAV-Kalender auf dem iPhone einrichten

Voraussetzung: In Baïkal wurde bereits ein Benutzer angelegt und diesem ein Kalender zugewiesen. Die Einrichtung erfolgt mit den Zugangsdaten dieses Baïkal-Benutzers.

1. Öffne auf dem iPhone **Einstellungen** und gehe zu **Apps > Kalender > Kalenderaccounts > Account hinzufügen > Andere > CalDAV-Account hinzufügen**. Je nach iOS-Version kann der Menüpunkt **Kalenderaccounts** direkt unter **Einstellungen > Kalender** stehen.
2. Trage die folgenden Daten ein:
   - **Server:** `cal.schwarzoldenburg.de`
   - **Benutzername:** dein Baïkal-Benutzername
   - **Passwort:** das Passwort des Baïkal-Benutzers
   - **Beschreibung:** frei wählbar, zum Beispiel `Homeserver`
3. Tippe auf **Weiter**. Wenn die Anmeldung erfolgreich ist, aktiviere **Kalender** und tippe auf **Sichern**.
4. Öffne die Kalender-App. Der Baïkal-Kalender sollte unter **Kalender** erscheinen. Tippe ihn an, um ihn einzublenden.

Die Verbindung muss über HTTPS laufen. In den erweiterten CalDAV-Einstellungen **SSL aktivieren** und den Port auf **443** setzen (oder den Standardwert verwenden). Lasse **Account-URL** zunächst leer. Verwende als Server nur `cal.schwarzoldenburg.de` (ohne `http://`, `https://` und ohne abschließenden Schrägstrich). Eine HTTP-Adresse oder deaktiviertes SSL funktioniert mit dieser Einrichtung nicht. Caddy leitet die CalDAV-Erkennungsadressen auf `/dav.php` um, damit die Weiterleitung HTTPS beibehält. Falls die Anmeldung trotzdem fehlschlägt, prüfe Benutzername und Passwort sowie, ob der Benutzer und sein Kalender in Baïkal eingerichtet sind.

## CalDAV-Kalender in Betterbird einrichten

Voraussetzung: In Baïkal gibt es einen Benutzer mit einem eingerichteten Kalender. Verwende dessen Zugangsdaten.

1. Öffne Betterbird und wechsle zur **Kalenderansicht**.
2. Klicke in der Kalenderliste links mit der rechten Maustaste und wähle **Neuer Kalender…**.
3. Wähle **Im Netzwerk** und klicke auf **Weiter**.
4. Wähle **CalDAV**. Gib als **Benutzername** deinen Baïkal-Benutzernamen und als **Adresse** `https://cal.schwarzoldenburg.de/.well-known/caldav` ein. Klicke auf **Weiter**.
5. Vergib einen Namen und eine Farbe für den Kalender und schließe den Dialog ab.
6. Gib bei der Anmeldeaufforderung das Passwort deines Baïkal-Benutzers ein. Aktiviere optional die Passwortspeicherung.

Betterbird sollte danach die verfügbaren Kalender anzeigen. Wähle den gewünschten Kalender aus. Falls die Erkennung mit der `.well-known`-Adresse nicht klappt, probiere als Adresse `https://cal.schwarzoldenburg.de/dav.php/calendars/DEIN_BENUTZERNAME/default/` und ersetze `DEIN_BENUTZERNAME` durch deinen echten Baïkal-Benutzernamen. Achte auf eine unveränderte HTTPS-Adresse und akzeptiere keine Zertifikatswarnung, wenn das Zertifikat nicht vertrauenswürdig erscheint.
