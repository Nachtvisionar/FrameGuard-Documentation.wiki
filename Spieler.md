# FrameGuard für Spieler

## Installieren oder aktualisieren

1. Prüfe [Minecraft-Version, Loader und Java](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki) für dein Profil. Für NeoForge 0.6.3 verwende die offizielle signierte JAR im `mods`-Ordner der von FrameGuard erkannten CurseForge-Instanz.
2. Beende Minecraft. Sichere beim Update deine Welt sowie `config/frameguard/`. Ersetze die bisherige FrameGuard-Moddatei und starte das Profil.
3. Kontrolliere nach dem ersten Start die übernommenen Einstellungen, Ausnahmen und Grenzwerte. NeoForge 0.6.3 migriert gültige Werte. Forge 0.6.1 kann beim Versionswechsel die FrameGuard-TOMLs neu erzeugen. [Update-Regeln](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Konfiguration#dateien-von-hand-bearbeiten-und-aktualisieren)

Dateien deines Profils öffnest du über dessen Spielordner. Der `mods`-Ordner eines anderen Profils hat auf die laufende Instanz keinen Einfluss. [Offizielle Dateien](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

## HUD bedienen

| Standardtaste | Aktion |
| --- | --- |
| `F9` | HUD ein- oder ausblenden |
| `F10` | Zwischen Normal, Advanced und Debug wechseln |
| `Alt + F9` | Gesammelte Messwerte der Sitzung zurücksetzen |

Die Belegung findest du unter **Optionen → Steuerung** in der Kategorie FrameGuard. Im FrameGuard-Konfigurationsmenü stellst du Position, Schrift, Werte, Warnfarben und Sitzungs-Resets ein.

| Modus | Typische Anzeige |
| --- | --- |
| Normal | FPS, aktuelle Framezeit, Ping und FrameGuard-Status des Servers |
| Advanced | Zusätzlich Server-TPS, Durchschnitt, P99, höchste Framezeit, 1% Low FPS und optionale Statusanzeigen der Optimierungen |
| Debug | Zusätzlich verfügbare CPU-, RAM- und GPU-Messwerte sowie optionale Diagnosezähler |

### Messwerte einordnen

- **FPS** zählen die Bilder pro Sekunde. Die **Framezeit** misst die Dauer eines einzelnen Bildes. 60 gleichmäßig dargestellte FPS entsprechen etwa 16,7 ms pro Bild.
- **P99** zeigt die Grenze, unter der ungefähr 99 % der gemessenen Framezeiten liegen. **1% Low FPS** beschreibt den langsamen Teil der Messung. Beide Werte helfen bei der Suche nach kurzen Rucklern.
- **TPS** misst die Serverticks. Minecraft zielt auf 20 TPS. Bei niedrigen TPS reagieren beispielsweise Blockabbau, Mobs und Maschinen verzögert.
- **Ping** misst die Netzwerkverzögerung. Er kann steigen, während die lokale Darstellung flüssig bleibt.
- **N/A** steht für einen gerade nicht verfügbaren Messwert. Server-TPS brauchen einen kompatiblen FrameGuard-Kanal und aktive TPS-Synchronisierung. Hardware-Messwerte hängen von System und Treiber ab.

## Persönliche Sichtweite einstellen

Die automatische Sichtweite benutzt deine Minecraft-Sichtweite als Obergrenze. In der Standardkonfiguration sinkt die effektive Reichweite unter **45 FPS** um einen Chunk. Bei **45 bis unter 55 FPS** bleibt sie gleich. Ab **55 FPS** kann sie um einen Chunk steigen. FrameGuard prüft den gleitenden FPS-Durchschnitt. Der FPS-Bereich muss mindestens **40 aktive Ticks** lang stabil sein. Im Profil `balanced` liegen zwischen automatischen Änderungen mindestens **2.000 aktive Ticks und 100 Sekunden Echtzeit**.

Aktive Ticks zählen in einer laufenden Welt mit fokussiertem Spielfenster und ohne blockierendes Menü oder Ladeanzeige. Ein VSync- oder FPS-Limit unter der oberen Schwelle kann die automatische Erhöhung verhindern. Forge begrenzt die lokale Darstellung. Bei NeoForge kann der Server die persönliche Distanzanforderung bei der Zustellung berücksichtigen. Seine globale Sichtweite verwaltet der Betreiber weiter selbst.

Für eine feste Reichweite öffne **Mods → FrameGuard → Konfigurieren → frameguard-client.toml**, suche `adaptive_view_distance` und deaktiviere die Automatik. Wenn du die Datei bei geschlossenem Minecraft bearbeitest, ändere `enabled` im vorhandenen Abschnitt `[performance.client.adaptive_view_distance]` auf `false`. [Werte und Zeitprofile](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Konfiguration#zeitprofile)

## Fenstermodus und Shaderpacks

Die Minecraft-Grafikeinstellungen bieten Fenster, ein rahmenloses Fenster und Vollbild. Das rahmenlose Fenster verwendet die Desktopauflösung des gewählten Monitors.

1. Öffne **Optionen → Grafikeinstellungen → FrameGuard-Shaderpacks** und klicke auf **Shaderordner öffnen**.
2. Lege die Shaderpack-ZIP unverändert in `shaderpacks/`. Aktualisiere die Liste, wähle das Pack und klicke auf **Übernehmen**.
3. Prüfe den Status im selben Menü und die Darstellung in einer Welt. Über **Aus → Übernehmen** kehrst du zur bisherigen Darstellung zurück.

FrameGuards Shader-Renderer ist standardmäßig aus. Unterstützte externe Packs können ohne Iris und Sodium gerendert werden. Complementary Unbound r5.9.3 wurde in der 0.6.1-Reihe mit dem eigenen Renderer geprüft. Verwende für diesen Renderer die Grafikstufe **Schnell** oder **Schön**. Je nach Pack und Szene können Kompilierung, Wasser und Transparenz unterschiedlich ausfallen. Mit **Adaptive Wasserreflexionen** reduzierst du den Aufwand entfernter Reflexionen bei unterstützten Packs. Shaderpacks werden separat installiert. [Shader-Fehler eingrenzen](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#shaderpack-fehlt-oder-die-grafik-bleibt-gleich)

## An Bord eines FrameGuard-Schiffs

Eine passende Integration bestimmt, wie du das Schiff baust, steuerst und betrittst. FrameGuard kann synchronisierte Schiffsblöcke zeichnen und einen anvisierten Block markieren. Mit den vom Server freigegebenen Funktionen kannst du auf Decks mitfahren, unterstützte Blöcke oder Inventare benutzen und mit entsprechender Berechtigung bauen. Mehrere Spieler können dasselbe unterstützte Schiffs-Inventar öffnen. Das Verhalten mod-spezifischer Maschinen hängt von ihrer Integration ab.

## Wenn Objekte oder Effekte fehlen

Wenn ein Fahrzeug, ein Rahmen oder ein Effekt unerwartet verschwindet, prüfe zuerst die passende Clientoptimierung. Blende testweise Wandverdeckung, Entity Render Guard, Truhen- oder Rahmenoptimierung jeweils einzeln aus. Verwende für eine dauerhafte Ausnahme die tatsächliche Registry-ID. [Blacklist](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Blacklist)

## Lokales Diagnosepaket erzeugen

Für eine Fehleranalyse erstelle im Client-Chat mit `/frameguard exportlogs` eine lokale Diagnose-ZIP. [Diagnose und Datenschutz](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#diagnose-zip-erstellen-und-lesen)
