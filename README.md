# Vodka Continued TkOm Edition

[Setup und Updater für Windows herunterladen](https://github.com/TkOm99/Vodka-TkOm-Edition/releases/latest/download/Vodka-TkOm-Edition-Setup-und-Updater.exe)

## Einmal einrichten

1. Spiel schließen und die neue Setup-EXE öffnen.
2. **Installieren** oder **Neu installieren** wählen. Den Ordner mit der unterstützten Spieldatei auswählen.
3. Über **Vodka TkOm Edition** auf dem Desktop starten. Die Auflösung wählst du bei jedem Start.

Öffne im bisherigen Updater links **Updates prüfen → v0.9.0.27 → Setup öffnen**. Klicke im neuen Setup oben auf **Aktualisieren auf v1.1.3.27**. Bei einer frischen Installation ist Continued voreingestellt.

## Menüs im Spiel öffnen

Sobald dein Spielstand geladen ist, kannst du die beiden Menüs mit diesen Standardtasten öffnen und wieder schließen.

| Menü | Tastatur | Xbox-Controller |
| --- | --- | --- |
| TkOm-Modmenü | **F4** | **RB + X** gleichzeitig |
| Vodka-Einstellungen für Grafik und Steuerung | **F10** | **View + Menu** gleichzeitig (Back + Start) |

## VI:MP herunterladen

Klicke im Setup auf **VI:MP herunterladen** und wähle den Speicherort. Das Setup lädt die aktuelle stabile Windows-x64-EXE aus den [offiziellen VI:MP-Releases](https://github.com/VI-MP/VI-MP/releases/latest) und vergleicht ihre SHA-256-Prüfsumme mit GitHub. Du startest die heruntergeladene Datei selbst. Die bisherige Koop-Beta ist aus dem Setup entfernt. Ob die jeweilige Continued-Version mit VI:MP zusammenarbeitet, hängt von der Unterstützung durch den VI:MP-Client ab.

## Version wählen

**Links** stehen die drei letzten Setup-EXEs von TkOm99. „Setup öffnen“ lädt das ausgewählte Setup, prüft seine Signatur und öffnet es. Frühere Setups haben ihren damaligen Funktionsumfang.

**Rechts** stehen die zwei neuesten stabilen Versionen von Vodka Continued und dauerhaft **v0.9.2 · Original**. Wähle die gewünschte Version und klicke auf **Update installieren**. Eine ältere Auswahl bleibt fest, bis du wieder die neueste Version auswählst. Vor dem Versionswechsel empfiehlt sich eine Kopie der Spielstände.

## So funktioniert das Update

Setup v0.9.0.27 enthält Vodka Continued v1.1.3 und das Original v0.9.2 mit TkOm-Menü. Für diese beiden Versionen sind keine lokalen Build-Werkzeuge nötig. Der Launcher basiert auf dem lila TkOm-Launcher. Für weitere Continued-Versionen lädt der Updater den offiziellen Quellcode, integriert das Menü per TkOm-Patch und baut die EXE lokal. Dafür benötigt er Git, Rust und Visual Studio C++ Build Tools. Der Build kann mehrere Minuten dauern und mehrere GB Speicherplatz beanspruchen.

Bei einem Patch-Konflikt oder Buildfehler bleibt die bisherige Installation erhalten. Der Fehler steht im Benutzerordner unter %LOCALAPPDATA%\Vodka TkOm Edition\update.log. Änderungen an Vodkas Schnittstellen können eine neue Setup-EXE erforderlich machen. Die Versionsprüfung ersetzt keinen Spieltest.

Die Setup-EXE enthält die Quellarchive und Lizenzhinweise. Spieldateien und persönliche Spielstände sind separat. Vor einem Wechsel auf eine ältere Version empfiehlt sich eine Sicherung der Spielstände.

