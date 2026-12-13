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
