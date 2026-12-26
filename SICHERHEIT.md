# APKs prüfen

Beide Varianten von SPOTTR 1.4.0 tragen die Android-Paketkennung `de.spottr.app`, den Versionscode 7 und dieselbe Signatur wie die frühere WAINK-Kompaktversion.

**SHA-256-Fingerabdruck des Android-Signaturzertifikats**

```text
82dc1dd510eb159e79bc382440c6a2dca8365b927f16b04ece061ac97710f921
```

Der Fingerabdruck gehört zum Zertifikat. Die [SHA-256-Prüfsummen für die einzelnen APK-Dateien](https://github.com/giuseppecarrieri1387-collab/SPOTTR-Downloads/releases/download/v1.4.0/SHA256SUMS.txt) sind für die beiden Downloads verschieden. In den Android SDK Build Tools zeigt `apksigner verify --print-certs` mit dem Dateinamen der APK den Fingerabdruck an.

Bei einem Update kannst du die neue APK in der bisherigen App vorab unter **Einstellungen → Zugriffe und Updates → App-Update prüfen** auswählen. Öffne für die Installation dieselbe Datei im Downloadordner. Die abschließende Prüfung übernimmt Android. Wenn Android die Aktualisierung wegen einer abweichenden Signatur ablehnt, brich ab. Deinstalliere die vorhandene App nicht, um eine Warnung zu umgehen.

## Rückmeldungen

Beschreibe gewöhnliche Fehler mit Android-Version, App-Version und den Schritten, die zum Fehler geführt haben. Nutze dafür die eingebauten Beispielbilder. Veröffentliche keine Garagenexporte, Kennzeichen, Gesichter, privaten Orte, Passwörter oder vertraulichen Sicherheitsdetails in öffentlichen Issues.
