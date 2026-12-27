# APKs prüfen

Beide Varianten von SPOTTR 1.8.0 tragen die Android-Paketkennung `de.spottr.app`, den Versionscode 11 und dasselbe Signaturzertifikat wie SPOTTR 1.7.0.

**SHA-256-Fingerabdruck des Android-Signaturzertifikats**

```text
82dc1dd510eb159e79bc382440c6a2dca8365b927f16b04ece061ac97710f921
```

Der Fingerabdruck gehört zum Zertifikat. Die [SHA-256-Prüfsummen für die einzelnen APK-Dateien](https://github.com/giuseppecarrieri1387-collab/SPOTTR-Downloads/releases/download/v1.8.0/SHA256SUMS.txt) sind für die beiden Downloads verschieden. In den Android SDK Build Tools zeigt `apksigner verify --print-certs` mit dem Dateinamen der APK den Fingerabdruck an.

## Updates ab 1.7.0

SPOTTR überprüft die digitale Signatur der Versionsdatei mit dem in der App hinterlegten öffentlichen Schlüssel. Die App akzeptiert nur vorgegebene GitHub-Adressen und prüft beim Download Dateigröße und SHA-256-Prüfsumme. Bei APKs müssen außerdem Paketname, Ausgabe, höherer Versionscode, Versionsname und Signaturzertifikat passen. Fahrzeugkataloge haben eine zusätzliche eigene Signatur. Bei Fehlern wird das Update verworfen.

Die Installation erfolgt über Android und erfordert deine Bestätigung. Dabei erhält die Installations-App nur Lesezugriff auf die geprüfte APK. Die Garage bleibt privat. Wenn du SPOTTR als Installationsquelle zugelassen hast, kannst du die Freigabe anschließend in Android wieder abschalten.

## Manuelle Installation

Bei einem Update kannst du die neue APK in der bisherigen App vorab unter **Einstellungen → Zugriffe und Updates → App-Update prüfen** auswählen. Öffne für die Installation dieselbe Datei im Downloadordner. Die abschließende Prüfung übernimmt Android. Wenn Android die Aktualisierung wegen einer abweichenden Signatur ablehnt, brich ab. Deinstalliere die vorhandene App nicht, um eine Warnung zu umgehen.

## Rückmeldungen

Beschreibe gewöhnliche Fehler mit Android-Version, App-Version und den Schritten, die zum Fehler geführt haben. Nutze dafür die eingebauten Beispielbilder. Veröffentliche keine Garagenexporte, Kennzeichen, Gesichter, privaten Orte, Passwörter oder vertraulichen Sicherheitsdetails in öffentlichen Issues.
