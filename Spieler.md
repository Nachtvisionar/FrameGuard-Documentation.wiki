# FrameGuard für Spieler

## Installieren oder aktualisieren

Aktuell verfügbar sind FrameGuard 0.6.7 für Forge 1.20.1 und NeoForge 1.21.1 sowie 0.6.7-beta.1 für Forge 1.16.5. [Passende Ausgabe auswählen](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki#passende-ausgabe-auswählen)

1. Prüfe [Minecraft-Version, Loader und Java](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki) für dein Profil. Lege die offizielle JAR in dessen `mods`-Ordner. Die drei aktuellen Ausgaben starten auf dem Client in einem von FrameGuard erkannten CurseForge-Profil.
2. Beende Minecraft. Sichere beim Update deine Welt sowie `config/frameguard/`. Ersetze die bisherige FrameGuard-Moddatei und starte das Profil.
3. Kontrolliere die übernommenen Einstellungen, Ausnahmen und Grenzwerte. Beim Update bleiben gültige Einstellungen erhalten. Neue Einträge erhalten ihre Standardwerte. [Update-Regeln](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Konfiguration#dateien-von-hand-bearbeiten-und-aktualisieren)

Öffne über deinen Launcher den Spielordner des aktiven Profils. Für Minecraft 1.16.5 gelten die [Installationshinweise der Forge-Beta](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Forge-1.16.5-Beta). [Offizielle Dateien](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

### Auf einen Server beitreten

FrameGuard ist auf dem Client standardmäßig freiwillig. Ist FrameGuard installiert, verlangt ein aktueller FrameGuard-Server eine offiziell signierte, passende Ausgabe ab **0.6.6** beziehungsweise ab **0.6.6-beta.1** für Minecraft 1.16.5.
Wenn dein Client wegen einer älteren Ausgabe abgewiesen wird, aktualisiere das Modpack auf die passende Datei. Du kannst FrameGuard auch entfernen, wenn der Server Clients ohne die Mod zulässt und dein übriges Modpack ohne sie funktioniert. Ein normaler kompatibler Server ohne FrameGuard bleibt mit installiertem FrameGuard erreichbar. Die Kurzformen `/version` und `/Version` kannst du auf einem 0.6.7-Forge-Server mit entsprechender Berechtigung verwenden. Auf NeoForge ist `/frameguard version` verfügbar. [Mehrspieler und Zugang](Serverbetrieb#mehrspieler-und-zugang)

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

## Ruckler nach Chunk-Änderungen

Beim Betreten einer Welt und bei vielen Blockänderungen kann FrameGuard Chunk-Neuaufbauten und den Upload fertiger Geometrie dosieren. Der bisher sichtbare Abschnitt bleibt bis zum Upload des neuen Abschnitts bestehen. Die Begrenzung für das nächste Bild greift standardmäßig nach einem Bild ab **42 ms**. Die betroffenen Werte stehen unter `[performance.client.chunk_render_scheduler]` in der Client-TOML. [Zeitbudgets einstellen](Konfiguration#chunk-rendering-und-framezeit)

Normale Truhen, Redstone-Truhen, Doppeltruhen und Endertruhen behalten beim Öffnen und Schließen ihre Ausrichtung. Bei weiterhin auffälliger Darstellung vergleiche die Szene mit ausgeschalteter statischer Lagerdarstellung und nenne verwendete Renderer und Ressourcenpakete im Fehlerbericht. [Fehlerbehebung](Fehlerbehebung#wenn-eine-truhe-falsch-herum-%C3%B6ffnet)

## Persönliche Sichtweite einstellen

Die automatische Sichtweite benutzt deine Minecraft-Sichtweite als Obergrenze. In der Standardkonfiguration sinkt die effektive Reichweite unter **45 FPS** um einen Chunk. Bei **45 bis unter 55 FPS** bleibt sie gleich. Ab **55 FPS** kann sie um einen Chunk steigen. FrameGuard prüft den gleitenden FPS-Durchschnitt. Der FPS-Bereich muss mindestens **40 aktive Ticks** lang stabil sein. Im Profil `balanced` liegen zwischen automatischen Änderungen mindestens **2.000 aktive Ticks und 100 Sekunden Echtzeit**.

Aktive Ticks zählen in einer laufenden Welt mit fokussiertem Spielfenster und ohne blockierendes Menü oder Ladeanzeige. Ein VSync- oder FPS-Limit unter der oberen Schwelle kann die automatische Erhöhung verhindern. Forge begrenzt die lokale Darstellung. Bei NeoForge kann der Server die persönliche Distanzanforderung bei der Zustellung berücksichtigen. Seine globale Sichtweite verwaltet der Betreiber weiter selbst.

Für eine feste Reichweite öffne **Mods → FrameGuard → Konfigurieren → frameguard-client.toml**, suche `adaptive_view_distance` und deaktiviere die Automatik. Wenn du die Datei bei geschlossenem Minecraft bearbeitest, ändere `enabled` im vorhandenen Abschnitt `[performance.client.adaptive_view_distance]` auf `false`. [Werte und Zeitprofile](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Konfiguration#zeitprofile)

## Neue Weltbereiche erkunden

Bereits gespeicherte Chunks werden regulär geladen. Für erstmals erkundete Bereiche kann der Server in 0.6.7 zusätzliche Generierungs-Worker und WorldGen-Baupläne nutzen. Auf einem fremden Server kann der Betreiber diese Funktionen einstellen. Wenn sich neue Chunks langsam aufbauen, beobachte sowohl Ping und Server-TPS als auch die lokale Framezeit. [WorldGen und Leistung](Serverbetrieb#chunk-steuerung)

## Chat beim Weltbeitritt

In der ersten Sekunde nach dem Beitritt zeigt FrameGuard weiterhin Spielernachrichten an. Systemmeldungen für das Chatfenster werden in dieser Zeit verworfen. Nach Ablauf der Sekunde erscheinen neue Meldungen wieder wie gewohnt. In der Client-TOML schaltest du den Filter über `[join_chat].hide_system_messages` aus.

## Fenstermodus und Shaderpacks

Die Minecraft-Grafikeinstellungen bieten Fenster, ein rahmenloses Fenster und Vollbild. Das rahmenlose Fenster verwendet die Desktopauflösung des gewählten Monitors.

1. Öffne **Optionen → Grafikeinstellungen → FrameGuard-Shaderpacks** und klicke auf **Shaderordner öffnen**.
2. Lege die Shaderpack-ZIP unverändert in `shaderpacks/`. Aktualisiere die Liste, wähle das Pack und klicke auf **Übernehmen**.
3. Prüfe den Status im selben Menü und die Darstellung in einer Welt. Über **Aus → Übernehmen** kehrst du zur bisherigen Darstellung zurück.

FrameGuards Shader-Renderer ist standardmäßig aus. Auf Forge 1.20.1 und NeoForge können unterstützte externe Packs direkt von FrameGuard gerendert werden. Für Forge 1.16.5 gilt die [Legacy-Shader-Anleitung](Forge-1.16.5-Beta#truhen-chunk-rendering-und-shaderpacks). Complementary Unbound r5.9.3 wurde in der 0.6.1-Reihe mit dem eigenen Renderer geprüft. Verwende für diesen Renderer die Grafikstufe **Schnell** oder **Schön**. Je nach Pack und Szene können Kompilierung, Wasser und Transparenz unterschiedlich ausfallen. Mit **Adaptive Wasserreflexionen** reduzierst du den Aufwand entfernter Reflexionen bei unterstützten Packs. Shaderpacks werden separat installiert. [Shader-Fehler eingrenzen](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#shaderpack-fehlt-oder-die-grafik-bleibt-gleich)

## An Bord eines FrameGuard-Schiffs

Eine passende Integration bestimmt, wie du das Schiff baust, steuerst und betrittst. FrameGuard kann synchronisierte Schiffsblöcke zeichnen und einen anvisierten Block markieren. Mit den vom Server freigegebenen Funktionen kannst du auf Decks mitfahren, unterstützte Blöcke oder Inventare benutzen und mit entsprechender Berechtigung bauen. Mehrere Spieler können dasselbe unterstützte Schiffs-Inventar öffnen. Das Verhalten mod-spezifischer Maschinen hängt von ihrer Integration ab.

Auf Forge 1.20.1 und NeoForge kann FrameGuard seit 0.6.7 nach dem Wiederbeitritt deine gespeicherte Position relativ zum Deck wiederherstellen, auch wenn sich das Schiff inzwischen bewegt hat. Der Server prüft den Zielbereich. Mobs, Boden-Items, Erfahrungskugeln und Rüstungsständer können auf geeigneten Decks mitfahren. Geeignete Objekte übernehmen beim Verlassen des Decks dessen Bewegung. Bilderrahmen und Gemälde können über unterstützende Integrationen an beweglichen Rumpfseiten befestigt werden. Für die Aktivierung und mögliche Ausnahmen gelten die Servereinstellungen. Die 1.16.5-Beta bietet physische Strukturen und Blockvorschauen mit ihrem gesonderten API-Umfang.

## Wenn Objekte oder Effekte fehlen

Wenn ein Fahrzeug, ein Rahmen oder ein Effekt unerwartet verschwindet, prüfe zuerst die passende Clientoptimierung. Blende testweise Wandverdeckung, Entity Render Guard, Truhen- oder Rahmenoptimierung jeweils einzeln aus. Verwende für eine dauerhafte Ausnahme die tatsächliche Registry-ID. [Blacklist](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Blacklist)

## Lokales Diagnosepaket erzeugen

Für eine Fehleranalyse erstelle im Client-Chat mit `/frameguard exportlogs` eine lokale Diagnose-ZIP. [Diagnose und Datenschutz](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#diagnose-zip-erstellen-und-lesen)
