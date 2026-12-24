# Vodka TkOm Edition

[Setup und Updater für Windows herunterladen](https://github.com/TkOm99/Vodka-TkOm-Edition/releases/latest/download/Vodka-TkOm-Edition-Setup-und-Updater.exe)

## Einmal einrichten

1. Spiel schließen und die neue Setup-EXE öffnen.
2. **Installieren** oder **Neu installieren** wählen. Den Ordner mit der unterstützten Spieldatei auswählen.
3. Über **Vodka TkOm Edition** auf dem Desktop starten. Die Auflösung wählst du bei jedem Start.

Die neue Desktop-Verknüpfung prüft automatisch die stabilen [Original-Releases von Vodka](https://git.gtahub.st/skuza/vodka/releases). Auch bei einer vorhandenen älteren Installation ist für die Automatik einmal die neue EXE nötig. Der Start über eine alte CMD umgeht diese Prüfung.

## Menüs im Spiel öffnen

Sobald dein Spielstand geladen ist, kannst du die beiden Menüs mit diesen Standardtasten öffnen und wieder schließen.

| Menü | Tastatur | Xbox-Controller |
| --- | --- | --- |
| TkOm-Modmenü mit Koop und Mods | **F4** | **RB + X** gleichzeitig |
| Vodka-Einstellungen für Grafik und Steuerung | **F10** | **View + Menu** gleichzeitig (Back + Start) |

Für Koop ab Setup **v0.9.0.26** auf beiden PCs **Vodka v0.9.2 mit TkOm v0.9.2.26** auswählen. Öffnet anschließend auf beiden PCs das neue Setup und folgt den Schritten unten.

## Koop (Beta) über Tailscale

Der Koop funktioniert auch über zwei Internetanschlüsse. Auf beiden PCs braucht ihr die Vodka TkOm Edition und eine aktive Verbindung zum selben Tailscale-Netz. Tailscale bleibt während des Spiels im Hintergrund verbunden. [Tailscale für Windows](https://tailscale.com/download/windows) · [Mitspieler einladen](https://tailscale.com/docs/features/sharing/how-to/invite-any-user)

1. Beendet das Spiel auf beiden PCs. Öffnet im **TkOm-Updater** den Knopf **Koop (Beta)**. Falls Tailscale noch fehlt, könnt ihr es dort über **Tailscale installieren** einrichten.
2. Klickt jeweils auf **IP kopieren** und tauscht eure Tailscale-IPs aus. Bei **IP des anderen PCs** tragt ihr jeweils die Adresse eures Mitspielers ein.
3. Der Host klickt **Host mit Jason**. Sobald dort **Warte auf den Gast** steht, klickt der Mitspieler **Gast mit Lucia**. Der Gast lädt den Host-Spielstand automatisch in eine separate Koop-Kopie. Sein regulärer Spielstand bleibt erhalten.
4. Sobald der Vodka-Launcher auf beiden PCs geöffnet ist, klickt ihr auf **Spielen**. Der Host lädt **Jason**, der Gast wählt **Lucia**. Für den ersten Versuch solltet ihr zu Fuß in derselben Gegend sein.
5. Öffnet beide erst im laufenden Spiel das TkOm-Menü mit **RB + X** am Controller oder **F4** auf der Tastatur. Schaltet dort **Koop (Beta)** ein. Wer zuerst einschaltet, wartet auf den anderen PC.

Die Beta synchronisiert Position und Blickrichtung von Jason und Lucia. Seit Setup v0.9.0.21 übernimmt der Gast außerdem die Uhrzeit und die unterstützten Wettertypen vom Host. NPCs, Fahrzeuge, Missionen und Storyfortschritt laufen auf beiden PCs separat.

## Version wählen

**Links** stehen die drei letzten Setup-EXEs von TkOm99. „Setup öffnen“ lädt das ausgewählte Setup, prüft seine Signatur und öffnet es. Frühere Setups haben ihren damaligen Funktionsumfang.

**Rechts** stehen die drei letzten stabilen Vodka-Versionen. „Update installieren“ installiert die gewählte Version mit TkOm-Menü. Eine ältere Auswahl bleibt fest. Wähle die neueste Ausgabe und „Automatik aktivieren“, um wieder automatisch zu aktualisieren. Beide Listen lassen sich separat prüfen. F10 zeigt die installierte Vodka-Basis und die TkOm-Revision.

## So funktioniert das Update

Die Basisversionen 0.8.0, 0.8.1, 0.9.0, 0.9.1 und 0.9.2 sind mit angepasstem Menü vorbereitet. Für spätere Releases holt der Updater den Quellcode des Original-Tags vom offiziellen Vodka-Mirror, wendet den TkOm-Patch an und kompiliert lokal. Der lila Balken zeigt die Arbeitsschritte und die verstrichene Zeit. Nach erfolgreicher Installation erscheint „Fertig“. Das Kompilieren kann mehrere Minuten dauern und benötigt mehrere GB freien Speicher. Fehlen Git, Rust oder die Visual Studio C++ Build Tools, bietet das Setup die Einrichtung über WinGet an. Dafür können Administratorrechte nötig sein.

Bei einem Patch-Konflikt oder Buildfehler bleibt die bisherige Installation erhalten. Der Fehler steht im Benutzerordner unter %LOCALAPPDATA%\Vodka TkOm Edition\update.log. Änderungen an Vodkas Schnittstellen können eine neue Setup-EXE erforderlich machen. Die Versionsprüfung ersetzt keinen Spieltest.

Die Setup-EXE enthält die Quellarchive und Lizenzhinweise. Spieldateien und persönliche Spielstände sind separat. Vor einem Wechsel auf eine ältere Version empfiehlt sich eine Sicherung der Spielstände.

