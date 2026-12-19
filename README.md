# Vodka TkOm Edition

[Setup und Updater herunterladen](https://github.com/TkOm99/Vodka-TkOm-Edition/releases/latest/download/Vodka-TkOm-Edition-Setup-und-Updater.exe)

Die TkOm Edition basiert auf [Vodka](https://github.com/skuza-oss/vodka) und enthält das TkOm-Menü mit Kameraschalter. Das Spiel ist separat erforderlich. Das Setup enthält keine Spielstände.

## Installation

1. Vodka schließen und **Vodka-TkOm-Edition-Setup-und-Updater.exe** öffnen.
2. **Vodka TkOm Edition installieren** wählen und den Ordner mit der unterstützten Spieldatei auswählen.
3. Über die Desktop-Verknüpfung starten. Zur Wahl stehen 1080p, 1440p und 2160p.

## Updates

Ab v0.7.7.5 zeigt die Setup-EXE die installierte Version, die GitHub-Version und ihre eigene Version. F10 zeigt die installierte TkOm-Version im Spiel. Für die neue Oberfläche ist ein einmaliger Download der neuen Setup-EXE nötig. Bei geschlossenem Spiel **Auf Updates prüfen und aktualisieren** anklicken. Das Setup bezieht die neueste stabile TkOm-Version aus den Releases dieses Repositorys und prüft die digitale Paketsignatur vor der Installation. Die letzte Zahl der Versionsnummer kennzeichnet die TkOm-Revision.

Du brauchst weder ein GitHub-Konto noch Entwicklerwerkzeuge. Wer ein älteres Setup benutzt, lädt das verlinkte Setup einmal herunter. Die Deinstallation über das Setup lässt Spielstände erhalten.

## Dateien

- **Vodka-TkOm-Edition-Setup-und-Updater.exe** ist das Windows-Setup.
- **Vodka-TkOm.zip** und **Vodka-TkOm.zip.sig** sind für den Updater bestimmt.
- Die separaten Signaturen verwenden RSA mit SHA-256 über die ASCII-Zeichenfolge aus Release-Tag, senkrechtem Strich und dem SHA-256-Hash der jeweiligen Datei in Großbuchstaben.
- Die Quellarchive für Vodka und ScriptHook sowie Lizenzhinweise liegen im Update-Paket. Die automatisch von GitHub erzeugten Repository-Archive enthalten nur die Dateien dieses Release-Repositorys.



