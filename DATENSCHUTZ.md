# Deine Daten in SPOTTR 1.8.0

## Was bleibt auf dem Handy?

SPOTTR führt die Bilderkennung direkt auf dem Gerät aus. Du brauchst kein Konto. Die Kameraberechtigung wird für die Aufnahme eines Fotos angefragt. Alternativ kannst du ein einzelnes Bild über die Android-Dateiauswahl auswählen.

Das optionale Dauerlicht läuft nur während des geöffneten Kamera-Scanners. Der Schalter startet ausgeschaltet. Die App speichert diese Einstellung nicht und braucht dafür keine weitere Berechtigung.

Erst beim Speichern übernimmt SPOTTR ein Foto in die Garage. Dort liegen eine JPEG-Datei und die Angaben zum Fahrzeug im privaten App-Speicher. Dazu gehören das Datum und optional Ort, Notizen, Favoriten oder Schätzwert. SPOTTR liest deinen GPS-Standort nicht aus. Importierte Bilder können vorhandene Metadaten enthalten. Kennzeichen und Gesichter bleiben sichtbar.

Bei einem eigenen Scanton speichert die App eine lokale Kopie der ausgewählten Audiodatei. „SPOTTR-Ton wiederherstellen“ löscht die Kopie.

## Wann greift SPOTTR auf GitHub zu?

Seit Version 1.7.0 hat SPOTTR die Android-Berechtigungen für Internet und Netzwerkstatus. Android vergibt diese beim Installieren. Du entscheidest in SPOTTR, ob du die Updatesuche einschaltest. Mit **Offline bleiben** ruft die App keine Versionsdatei ab, bis du selbst eine Prüfung startest oder die Automatik aktivierst. Die Kamera, die Erkennung und die Garage funktionieren auch ohne Internet.

Bei jeder manuellen oder zugelassenen automatischen Suche liest SPOTTR eine kleine signierte Datei von `raw.githubusercontent.com`. Bei einem Download verbindet sich die App mit `github.com` und dem GitHub-Dienst `release-assets.githubusercontent.com`. Die Dienste sehen technisch bedingt unter anderem deine IP-Adresse, den Zeitpunkt, die angefragte Datei und die allgemeine Kennung `SPOTTR-Android`. Beim APK-Download ist die gewählte Ausgabe erkennbar. Die Updateanfragen enthalten keine Fotos, Fahrzeugdaten, Notizen, persönlichen IDs oder Angaben zu deiner installierten Version.

Die automatische Suche läuft beim Öffnen. Intervall, letzte Prüfung und übersprungene Versionen speichert SPOTTR lokal. **Downloads nur im WLAN** gilt für APKs und Kataloge. Die Versionsdatei kann auch über mobile Daten geladen werden. Unter **Einstellungen → Zugriffe und Updates** kannst du die Suche ausschalten. Damit enden auch automatische Katalogupdates und Update-Benachrichtigungen.

Für optionale Hinweise fragt SPOTTR ab Android 13 nach der Benachrichtigungsberechtigung. Bei der Installation einer direkt geladenen APK kann Android verlangen, dass du SPOTTR als Installationsquelle zulässt. Du kannst diese Freigabe anschließend in den Android-Einstellungen widerrufen. Nur die geprüfte APK erhält eine zeitlich begrenzte Lesefreigabe für die Installation. Zwischengespeicherte APKs räumt SPOTTR beim Start nach einem Tag auf.

## Woher stammt ein Foto?

Die App vergleicht Bildmerkmale lokal mit Beschreibungen von echten Fahrzeugen, Spielen, Webseiten und Bildschirmen. Bei der Auswahl eines Galeriefotos prüft sie zusätzlich das Bildformat und, sofern vorhanden, EXIF-Hinweise wie Kameramodell, Belichtungszeit und Aufnahmesoftware. Diese Hinweise können falsch liegen und sind kein Echtheitsnachweis. SPOTTR liest für diese Funktion keine Standortdaten aus. Es findet keine Rückwärtssuche im Internet statt.

Die gewählte Quelle und der Zeitpunkt einer Titelbildauswahl stehen im Eintrag des Fahrzeugs und werden mit der Garage gesichert. Für exakte Dubletten verwendet SPOTTR lokal einen SHA-256-Prüfwert des gespeicherten JPEGs. Dieser Wert wird beim Wiederherstellen berechnet. Anders komprimierte, beschnittene oder bearbeitete Kopien können unerkannt bleiben. Die Punkte und Abzeichen berechnet SPOTTR lokal aus deiner Garage. Es gibt keine öffentliche Rangliste.

## Wann kommen andere Dienste ins Spiel?

- Bei einem Download auf GitHub gelten die [Datenschutzhinweise von GitHub](https://docs.github.com/de/site-policy/privacy-policies/github-general-privacy-statement).
- Bei Bildern oder Sicherungen aus einem Cloudspeicher kann die ausgewählte Dateien-App den Anbieter kontaktieren.
- Bei einer externen Recherche zeigt SPOTTR die Zieladresse vor der Übergabe an. Wenn du bestätigst, kann der Browser die Adresse und Suchbegriffe wie Marke und Modell an die jeweilige Website übermitteln. SPOTTR übergibt weder Fotos noch Notizen an den Browser.
- Beiträge im öffentlichen GitHub-Repository können alle lesen. Bitte verwende für Fehlermeldungen Beispieldaten.

## Was kannst du selbst steuern?

**Bildschirmschutz** ist bei einer frischen Installation standardmäßig aktiv. Unter „Einstellungen → Zugriffe und Updates“ kannst du ihn ändern. Eine vorhandene Einstellung bleibt beim Update erhalten. Der Schutz ersetzt keine Gerätesperre.

**Sicherung** erstellst du unter „Einstellungen → Mit Passwort sichern“. Die exportierte .spottr-Datei enthält Fotos und Angaben in verschlüsselter Form. Bewahre das Passwort getrennt auf. Ohne Passwort ist eine Wiederherstellung nicht möglich. Der gewählte Speicherort kann Dateiname, Zeitpunkt und Größe sehen. Die Verschlüsselung des Exports ist von der lokalen Speicherung in Android getrennt.

**Wiederherstellung** findest du unter „Sicherung öffnen“. Die App überspringt vorhandene Fahrzeug-IDs. Alte JSON-Exporte enthalten persönliche Daten im Klartext und werden durch das Update nicht automatisch verschlüsselt.

**Löschen** ist in der jeweiligen Fahrzeugansicht möglich. Originale in deiner Galerie und frühere Exporte verwaltest du getrennt. Bei einer Deinstallation gehen die lokalen App-Daten verloren.
