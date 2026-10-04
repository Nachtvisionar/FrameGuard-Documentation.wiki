<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>FrameGuard Wiki</span></h1><p><span>FrameGuard ist eine konfigurierbare Performance-, Schutz-, Überwachungs- und Diagnose-Mod für Minecraft. Sie verbindet Optimierungen für typische Lastquellen mit Anzeigen und Werkzeugen, die Spielern und Serverbetreibern bei der Ursachenanalyse helfen.</span></p><p><span>FrameGuard eignet sich unter anderem für große Modpacks, Survival- und Citybuild-Server, technische Welten, Farmen und Server mit vielen Items, Erfahrungskugeln, TNT oder dauerhaft geladenen Chunks.</span></p><p><span>Die einzelnen Bereiche besitzen eigene Einstellungen. So lässt sich FrameGuard an das jeweilige Modpack und Serverkonzept anpassen.</span></p><h2><span>1. Unterstützte Editionen</span></h2><p><span>FrameGuard wird als getrennte Datei für Forge und NeoForge angeboten.</span></p>
Edition | Dokumentierter Stand | Minecraft | Modloader | Java
-- | -- | -- | -- | --
Forge | 0.3.0 | 1.20.1 | Forge 47.4.20 oder neuer, passend zu Minecraft 1.20.1 | 17
NeoForge | 0.2.0 | 1.21.1 | NeoForge 21.1.230 oder neuer innerhalb der passenden Minecraft-Version | 21

<p><span>Eine gültige Signatur bestätigt Herkunft und Integrität. Sie garantiert keine Fehlerfreiheit und verhindert weder das Kopieren noch das Dekompilieren einer JAR.</span></p><h2><span>19. Kompatibilität</span></h2><p><span>Mehrere Mods können dieselben Bereiche verändern. Besonders relevant sind Überschneidungen bei:</span></p><ul><li><p><span>Explosionsberechnung und TNT-Kollisionen.</span></p></li><li><p><span>Item- und XP-Zusammenführung.</span></p></li><li><p><span>Cleanup und Entity-Limits.</span></p></li><li><p><span>Kisten- und Itemdarstellung.</span></p></li><li><p><span>Trichterverarbeitung.</span></p></li><li><p><span>Chunk-Übertragung und Rendering.</span></p></li><li><p><span>Dauerhaft geladenen Chunks.</span></p></li></ul><p><span>Bei erkannten Mod-IDs </span><code><span>lithium</span></code><span>, </span><code><span>canary</span></code><span> oder </span><code><span>radium</span></code><span> deaktiviert Forge 0.3.0 vorsorglich seine überlappenden neuen Explosions- und TNT-Kollisionseingriffe. Dazu gehört die dort eingebundene Drop-Bündelung. Der Rauchfilter bleibt verfügbar.</span></p><p><span>Diese Erkennung ist keine allgemeine Kompatibilitätsgarantie für ein vollständiges Modpack.</span></p><p><span>Bei einem vermuteten Konflikt lässt sich zunächst der betroffene FrameGuard-Bereich deaktivieren oder eine gezielte Blacklist-Ausnahme setzen.</span></p><p><span>Eine eigene Shader-Renderunterstützung ist in der hier dokumentierten API nicht enthalten.</span></p><h2><span>20. Einrichtung, Updates und Fehlerbehebung</span></h2><h3><span>Neue Server einrichten</span></h3><p><span>Nach dem ersten Start sollten die erzeugten Configs geprüft werden. Besonders relevant sind Funktionen, die Inhalte entfernen oder Abläufe vorübergehend anhalten:</span></p><ul><li><p><span>Boden-Item-Cleanup.</span></p></li><li><p><span>Entity Cramming Guard.</span></p></li><li><p><span>Item-Bans.</span></p></li><li><p><span>Optionaler älterer TNT Guard.</span></p></li><li><p><span>Pause oder Entladen dauerhaft geladener Chunks.</span></p></li></ul><p><span>Grenzwerte und Ausnahmen lassen sich zunächst in einer Testwelt prüfen. Anschließend können TPS, Tickzeiten und Client-Framezeiten unter typischer Last beobachtet werden.</span></p><h3><span>Aktualisieren</span></h3><ol start="1"><li><p><span>Changelog der passenden Edition lesen.</span></p></li><li><p><span>Minecraft beziehungsweise den Server vollständig beenden.</span></p></li><li><p><span>Welt und Configs sichern.</span></p></li><li><p><span>Die alte JAR aus dem aktiven </span><code><span>mods</span></code><span>-Ordner nehmen.</span></p></li><li><p><span>Die neue passende JAR einsetzen.</span></p></li><li><p><span>Prüfen, dass nur eine FrameGuard-Version aktiv ist.</span></p></li><li><p><span>Starten und Config sowie Log prüfen.</span></p></li><li><p><span>Wichtige Farmen, Lager und Schutzregeln kontrollieren.</span></p></li></ol><p><span>Bestehende Configs müssen nicht grundsätzlich gelöscht werden. Bei Problemen können sie gesichert und außerhalb des aktiven Config-Ordners aufbewahrt werden, bevor neue Standarddateien erzeugt werden.</span></p><h3><span>Häufige Fragen</span></h3><p><strong><span>Minecraft startet nicht</span></strong></p><p><span>Minecraft-Version, Modloader, Java und die verwendete FrameGuard-Datei prüfen. Auch doppelte Moddateien und die erste relevante Fehlermeldung im Log kontrollieren.</span></p><p><strong><span>Das HUD fehlt</span></strong></p><p><span>Clientinstallation, F9-Belegung, </span><code><span>hud_state.hud_enabled</span></code><span>, Position und mögliche Überschneidungen mit anderen HUDs prüfen.</span></p><p><strong><span>TPS zeigt N/A</span></strong></p><p><span>Serverinstallation, TPS-Synchronisierung und empfangenen Serverstatus prüfen.</span></p><p><strong><span>Ressourcenwerte zeigen N/A</span></strong></p><p><span>Ressourcenüberwachung, einzelne Sichtbarkeitsschalter und verfügbare Messverfahren prüfen. Nicht jede Umgebung stellt jeden Wert bereit.</span></p><p><strong><span>Items verschwinden</span></strong></p><p><span>Item-Bans, Cleanup, abgelaufenen Spieler-Drop-Schutz, Entity Cramming und andere Cleanup-Mods prüfen. In Forge zusätzlich die zentralen Ausnahmen kontrollieren.</span></p><p><strong><span>TNT verhält sich unerwartet</span></strong></p><p><span>Zunächst feststellen, ob der alte TNT Guard ausdrücklich freigeschaltet wurde. Anschließend dessen Profil, TPS-Schwelle, Mengenlimit und Fallback prüfen. Auch Überschneidungen mit anderen TNT-Mods berücksichtigen.</span></p><p><strong><span>Chunks erscheinen verzögert</span></strong></p><p><span>Serverlast, neue Weltgenerierung, Sichtweite, Übertragungsbudget und Client-Upload-Budget prüfen. Ein stark reduziertes Budget kann eine Lastspitze glätten und zugleich den sichtbaren Aufbau verlängern.</span></p><p><strong><span>Eine Farm oder Maschine pausiert</span></strong></p><p><span>Die Lastanzeige und </span><code><span>better_worldgen.forced_chunk_relief</span></code><span> prüfen. Eine gezielte Dimensions- oder Mod-Ausnahme kann erforderlich sein.</span></p><p><strong><span>Eine API-Ausnahme wirkt nicht</span></strong></p><p><span>Edition und API-Verfügbarkeit prüfen, Registrierungsresultat auswerten, Nutzerfreigabe und korrekte Registry-ID kontrollieren. Außerdem sicherstellen, dass auf der zuständigen Client- oder Serverseite registriert wurde.</span></p><p><strong><span>Ein Diagnosepaket enthält weniger Daten als erwartet</span></strong></p><p><span>Zusammenfassung in der ZIP, Blacklist, Rohdateischalter und Arbeitsgrenzen prüfen. Ein begrenzter Export ist nicht automatisch fehlgeschlagen.</span></p><p><span>FrameGuard kann bestimmte Lastquellen reduzieren. Der erreichbare Nutzen hängt von Hardware, Welt, Einstellungen und Modkombination ab.</span></p><h2><span>21. Modpacks, Lizenz und Support</span></h2><p><span>FrameGuard wird unter </span><strong><span>All Rights Reserved</span></strong><span> veröffentlicht.</span></p><p><span>Die Nutzung auf privaten und öffentlichen Servern sowie die Einbindung der unveränderten JAR in kostenlose Modpacks ist unter den Lizenzbedingungen erlaubt. Eigene FrameGuard-Konfigurationen dürfen angepasst und weitergegeben werden.</span></p><p><span>Die Mod soll aus der offiziellen Quelle bezogen werden. Unzulässig sind insbesondere der Verkauf der Mod, die Weitergabe veränderter JARs, die unberechtigte Weitergabe ihres Quellcodes oder ihrer Assets und die Ausgabe von FrameGuard als eigenes Werk.</span></p><p><span>Freiwillige Spenden sind zulässig, solange sie nicht Voraussetzung für den Zugang zu FrameGuard beziehungsweise dem kostenlosen Modpack sind. Maßgeblich ist die mit der jeweiligen Veröffentlichung gelieferte Lizenz.</span></p><p><span>Die Nutzung der hier dokumentierten API erfordert keine Veröffentlichung des FrameGuard-Quellcodes und keine Änderung der FrameGuard-JAR.</span></p><p><span>Vor dem Teilen von Diagnosepaketen sollten auch gefilterte Berichte auf persönliche und serverspezifische Informationen geprüft werden.</span></p><h3><span>Offizielle Links</span></h3><ul><li><p><a href="https://www.curseforge.com/minecraft/mc-mods/frameguard"><span>FrameGuard auf CurseForge</span></a></p></li><li><p><a href="https://discord.gg/hH7mPYR9vG"><span>FrameGuard-Discord-Server</span></a></p></li></ul><p><span>Hilfreich für Fehlermeldungen sind die genaue FrameGuard-Ausgabe, Minecraft- und Modloader-Version, betroffene Funktion, eine kurze Anleitung zum Nachstellen und ein vorher geprüftes Diagnosepaket.</span></p></body></html><!--EndFragment-->
</body>
</html># FrameGuard Wiki

FrameGuard ist eine konfigurierbare Performance-, Schutz-, Überwachungs- und Diagnose-Mod für Minecraft. Sie verbindet Optimierungen für typische Lastquellen mit Anzeigen und Werkzeugen, die Spielern und Serverbetreibern bei der Ursachenanalyse helfen.

FrameGuard eignet sich unter anderem für große Modpacks, Survival- und Citybuild-Server, technische Welten, Farmen und Server mit vielen Items, Erfahrungskugeln, TNT oder dauerhaft geladenen Chunks.

Die einzelnen Bereiche besitzen eigene Einstellungen. So lässt sich FrameGuard an das jeweilige Modpack und Serverkonzept anpassen.

## 1. Unterstützte Editionen

FrameGuard wird als getrennte Datei für Forge und NeoForge angeboten.

| Edition | Dokumentierter Stand | Minecraft | Modloader | Java |
| --- | --- | --- | --- | --- |
| Forge | 0.3.0 | 1.20.1 | Forge 47.4.20 oder neuer, passend zu Minecraft 1.20.1 | 17 |
| NeoForge | 0.2.0 | 1.21.1 | NeoForge 21.1.230 oder neuer innerhalb der passenden Minecraft-Version | 21 |

**Stand dieser Dokumentation: 4. Oktober 2026.**

Verwende immer die Datei für deine Minecraft-Version und deinen Modloader. Installiere pro Minecraft-Instanz nur eine passende FrameGuard-Datei.

### Unterschiede zwischen den Editionen

Der NeoForge-Port ist noch nicht auf dem Funktionsstand von Forge 0.3.0.

| Bereich | Forge 0.3.0 | NeoForge 0.2.0 |
| --- | --- | --- |
| Performance-HUD, FPS-Begrenzung für Menüs und Hintergrund | Vorhanden | Vorhanden |
| Entity Render Guard | Vorhanden | Vorhanden |
| XP- und Boden-Item-Zusammenführung | Vorhanden | Vorhanden |
| Boden-Item-Cleanup, Entity Cramming Guard, Item-Bans | Vorhanden | Vorhanden |
| Grundlegende Chunk- und Lastdiagnosen | Vorhanden | Vorhanden |
| Manueller Diagnoseexport und automatischer Crash-Export | Vorhanden | Vorhanden, mit älterem Exportverhalten |
| Zentrale Blacklist und öffentliche Blacklist-API | Vorhanden | Noch nicht vorhanden |
| Erweiterte TNT- und Explosionsoptimierung | Vorhanden | Noch nicht vorhanden |
| Einstellbare TNT-Rauchreduzierung | Vorhanden | Noch nicht vorhanden |
| Statische Kistendarstellung, Itemrahmen-Bündelung, Trichter-Ruhemodus | Vorhanden | Noch nicht vorhanden |
| Adaptive Chunk-Laststeuerung und priorisierte Übertragung | Vorhanden | Noch nicht vorhanden |
| Client-Budget für Chunk-Darstellung | Vorhanden | Noch nicht vorhanden |
| Entlastung dauerhaft geladener Chunks | Vorhanden | Noch nicht vorhanden |
| Detaillierte Zuordnung langsamer Generierungsschritte | Vorhanden | Noch nicht vorhanden |
| Gefilterter Standardexport mit zusätzlichen Datenschutz- und Arbeitsgrenzen | Vorhanden | Noch nicht vorhanden |
| Signierte offizielle Builds und unabhängige Echtheitsprüfung | Für die signierte Forge-Veröffentlichung vorhanden | Hier nicht als verfügbar dokumentiert |

Abschnitte mit dem Hinweis **„Forge 0.3.0“** gelten ausschließlich für diese Ausgabe. Die beschriebenen APIs dürfen nicht für NeoForge 0.2.0 vorausgesetzt werden.

## 2. Installation und Einsatz

### Nur auf dem Client

Eine reine Clientinstallation stellt die lokalen Funktionen bereit, beispielsweise:

- Performance-HUD und Ressourcenanzeigen.
- FPS-Begrenzung für Menüs und Hintergrundbetrieb.
- Entity Render Guard.
- Diagnoseexport.
- In Forge 0.3.0 zusätzlich TNT-Rauchfilter, optimierte Lagerdarstellung und das Budget für Chunk-Darstellung.

Serverseitige Optimierungen benötigen FrameGuard auf dem Server.

### Nur auf dem Server

Eine Serverinstallation ermöglicht die serverseitigen Optimierungen und Schutzsysteme. Dazu gehören beispielsweise XP- und Item-Zusammenführung, Cleanup, Item-Bans und die für die jeweilige Edition verfügbaren Lastdiagnosen.

FrameGuard ist über die Netzwerkverbindung optional. Spieler benötigen die Mod nicht allein deshalb auf ihrem Client, weil sie auf einem Server installiert ist.

### Auf Client und Server

Sind beide Seiten ausgestattet, stehen die jeweiligen lokalen Funktionen zur Verfügung. Der Server kann außerdem seinen FrameGuard-Status und TPS-Werte an den Client übertragen.

Die Client- und Serverinstallation sollte jeweils zur gleichen Minecraft- und Modloader-Umgebung passen.

### Einzelspieler

Im Einzelspieler laufen Client und integrierter Server im selben Spielprozess. Dadurch können sowohl Clientfunktionen als auch serverseitige Systeme wirksam sein.

### Installationsschritte

1. Die passende Minecraft-, Modloader- und Java-Version bereitstellen.
2. Minecraft beziehungsweise den Server vollständig beenden.
3. Die passende FrameGuard-JAR in den Ordner `mods` legen.
4. Prüfen, dass dort nur eine FrameGuard-Version aktiv ist.
5. Minecraft beziehungsweise den Server starten.
6. Die erzeugten Konfigurationsdateien und das Log prüfen.

## 3. Konfigurationsdateien

Die Einstellungen befinden sich im Minecraft-Spielordner unter:

```text
config/frameguard/frameguard-client.toml
config/frameguard/frameguard-server.toml
```

Forge 0.3.0 verwendet zusätzlich:

```text
config/frameguard/frameguard-blacklist.toml
```

| Datei | Zuständigkeit |
| --- | --- |
| `frameguard-client.toml` | HUD, lokale Darstellung, FPS-Verhalten und Clientdiagnose |
| `frameguard-server.toml` | Serverseitige Optimierungen, Schutzsysteme, Befehle und Laststeuerung |
| `frameguard-blacklist.toml` | Ausnahmen und Freigaben für die Blacklist-API; Forge 0.3.0 |

Die Serverdatei liegt im allgemeinen Config-Ordner der jeweiligen Installation. Sie ist nicht ausschließlich an einen einzelnen Weltordner gebunden.

Client und Server besitzen ihre eigenen Dateien. Die zentrale Blacklist ist ebenfalls lokal: Die Blacklist eines dedizierten Servers wird nicht automatisch auf die Clients übertragen.

### Einstellungen ändern

Für eine verlässliche manuelle Änderung:

1. Minecraft oder den Server beenden.
2. Die vorhandene Config sichern.
3. Gewünschte Werte bearbeiten.
4. Minecraft oder den Server neu starten.
5. Im Log auf ungültige Werte achten.

Mehrere Einstellungen unterstützen ein Neuladen. Ein Neustart stellt jedoch sicher, dass auch startabhängige Entscheidungen berücksichtigt werden.

Die Konfigurationsoberfläche im Modmenü bietet ausgewählte Client-Einstellungen. Die TOML-Dateien enthalten auch Optionen, die nicht als Schaltfläche im Menü angeboten werden.

### Hauptschalter und Profile

Der Clientbereich besitzt den Hauptschalter:

```toml
[performance.client]
enabled = true
```

Der Serverbereich verwendet:

```toml
[performance]
enabled = true
profile = "balanced"
```

Verfügbare Profilnamen sind `off`, `safe`, `balanced` und `aggressive`.

Profile werden von bestimmten Systemen ausgewertet und ersetzen keine Prüfung der einzelnen Einstellungen. Insbesondere ist `profile = "off"` kein allgemeiner Ausschalter für die gesamte Mod.

Better WorldGen, Item-Bans, TPS-Synchronisierung und Diagnosefunktionen besitzen zusätzliche eigene Schalter. Wer einen Bereich vollständig deaktivieren möchte, verwendet dessen zuständige Einstellung.

## 4. Client-HUD und Messwerte

### Anzeigemodi

| Modus | Angezeigte Informationen |
| --- | --- |
| Normal | FPS, aktuelle Framezeit, Ping und FrameGuard-Serverstatus |
| Advanced | Zusätzlich TPS, durchschnittliche Framezeit, P99, maximale Framezeit und 1% Low FPS |
| Debug | Zusätzlich verfügbare RAM-, CPU- und GPU-Informationen |

Die sichtbaren Werte, Position, Zeilenabstände, Textschatten, Aktualisierungsintervalle und Warnfarben sind konfigurierbar.

### Tasten

| Standardtaste | Funktion |
| --- | --- |
| F9 | HUD ein- oder ausschalten |
| F10 | Zwischen Normal, Advanced und Debug wechseln |
| Alt + F9 | Gesammelte Framezeitmessungen zurücksetzen |

Die Tasten lassen sich über die Minecraft-Steuerung ändern.

Beim Betreten oder Verlassen einer Welt können die Messungen entsprechend der Sitzungseinstellungen automatisch zurückgesetzt werden.

### Bedeutung der Werte

**FPS** zeigen die dargestellten Bilder pro Sekunde. Hohe FPS allein schließen kurze Ruckler nicht aus.

**Framezeit** beschreibt die Zeit zwischen aufeinanderfolgenden erfassten Bildern. Einzelne hohe Werte machen Ruckler sichtbar.

**Avg** ist die durchschnittliche Framezeit im aktuellen Messfenster.

**P99** ist das 99. Perzentil der Framezeiten. Es beschreibt den langsamen Rand der erfassten Bilder.

**Max** ist die höchste Framezeit im aktuellen Messfenster. In Forge 0.3.0 ist dies kein unbegrenzt gespeicherter Höchstwert seit Spielstart.

**1% Low** wird in der aktuellen Forge-Implementierung aus der P99-Framezeit berechnet:

```text
1% Low FPS = 1000 / P99-Framezeit in Millisekunden
```

Das ist eine aus dem Perzentil abgeleitete Anzeige, kein gesondert berechneter Durchschnitt aller langsamsten ein Prozent der Bilder.

Die Forge-Framezeitstatistik verwendet ein gleitendes Fenster von bis zu 600 Messungen. Seine zeitliche Länge hängt von der Bildrate ab.

**Ping** beschreibt die Verzögerung der Verbindung zum Server. Ein hoher Ping und niedrige Server-TPS sind unterschiedliche Probleme.

**TPS** beschreibt die Server-Tickrate. Für die FrameGuard-Anzeige benötigt der Server FrameGuard und eine aktivierte TPS-Synchronisierung. Minecraft strebt normalerweise 20 TPS an.

**N/A** bedeutet, dass kein verwendbarer Wert vorliegt. Ressourcenwerte hängen von Betriebssystem, Java-Umgebung, Hardware und den erlaubten Messverfahren ab. Optionale System-Fallbacks können einen anderen Umfang als eine reine Minecraft-Prozessmessung haben.

## 5. FPS-Begrenzung für Menüs und Hintergrund

FrameGuard kann die Bildrate reduzieren, wenn Minecraft im Hintergrund läuft oder ein Bildschirm beziehungsweise Menü geöffnet ist.

Die Einstellungen befinden sich unter:

```toml
[fps_control]
enabled = true
background_fps = 30
menu_fps = 60
```

Im normalen Spiel ohne geöffnetes Menü bleibt die reguläre Minecraft-FPS-Einstellung maßgeblich. Der FPS-Regler in den Minecraft-Optionen wird nicht durch den Menüwert überschrieben.

Der ältere Schlüssel `unlimited_ingame` ist kein aktiver Schalter, mit dem FrameGuard unbegrenzte Ingame-FPS erzwingt.

## 6. Entity Render Guard

Der Entity Render Guard kann weiter entfernte lebende Entities ausblenden, wenn die erfasste Entitymenge den konfigurierten Schwellenwert überschreitet.

Er arbeitet ausschließlich an der Darstellung auf dem eigenen Client. Die betroffenen Entities bleiben in der Welt vorhanden.

Konfigurierbar sind unter anderem:

- Aktivierung.
- Schwellenwert für die erfasste Entitymenge.
- Entfernung, innerhalb derer Entities nicht durch diesen Guard ausgeblendet werden.
- Ausnahmen für Spieler, benannte und gezähmte Entities.
- Ausnahmen für Enderdrachen und Wither.

In Forge 0.3.0 können zusätzliche Entitytypen und Namespaces über die zentrale Blacklist oder API geschützt werden.

**„Immer darstellen“ bedeutet hier:** FrameGuard blendet diese Entity nicht durch seinen Render Guard aus. Minecraft muss sie weiterhin geladen haben und grundsätzlich darstellen. Die Ausnahme erzwingt keine Darstellung außerhalb der normalen Reichweite und übergeht keine anderen Mods.

## 7. Kisten, Itemrahmen und Trichter

**Verfügbar in Forge 0.3.0.**

### Kisten

Geschlossene unterstützte Vanilla-Kisten werden als statische Geometrie in der Chunk-Darstellung verarbeitet. Beim Öffnen und Schließen verwendet die betroffene Kiste wieder die animierte Darstellung.

Die eigentlichen Block-Entities und Inventare bleiben erhalten. FrameGuard ersetzt die Kiste nicht durch einen anderen Block und entfernt keine gespeicherten Inhalte.

Wichtige Einstellungen:

```toml
[performance.client.static_storage_rendering]
static_chests = true
animate_active_chests = true
```

Mit `animate_active_chests = false` bleibt die Darstellung auch beim geöffneten Inventar statisch.

### Itemrahmen

Geeignete Vanilla-Itemrahmen und ihre Inhalte können zu gemeinsamen Darstellungsgruppen zusammengefasst werden.

Die Entity bleibt für Interaktionen, Speicherung und Spielmechaniken bestehen. Änderungen an Inhalt, Drehung oder Beleuchtung werden regelmäßig überprüft.

```toml
[performance.client.static_storage_rendering]
static_item_frames = true
item_frame_refresh_interval_ticks = 10
vanilla_renderer_for_maps = true
vanilla_renderer_for_modded_items = true
```

Dynamische Inhalte benötigen besondere Behandlung. Karten und Mod-Items verwenden standardmäßig den normalen Renderer; auch weitere ungeeignete Darstellungen fallen auf die normale Verarbeitung zurück.

Die Blacklist kann bestimmte dargestellte Items ausdrücklich von der Bündelung ausnehmen.

### Trichter

Trichter können nach wiederholt erfolglosen Transferprüfungen vorübergehend in einen Ruhemodus wechseln.

Inventaränderungen, Itemkontakte und Redstone-Änderungen können sie wieder aufwecken. Zusätzlich erfolgt eine regelmäßige Sicherheitsprüfung.

```toml
[performance.server.hopper_optimizer]
enabled = true
idle_checks_before_sleep = 8
safety_poll_interval_ticks = 20
vanilla_inventories_only = true
debug_logging = false
```

Die Standardeinstellung beschränkt den Ruhemodus auf geeignete Situationen mit Vanilla-Inventaren. Bei Änderungen ohne normales Wecksignal kann die nächste Prüfung erst beim Sicherheitsintervall erfolgen.

Block-Entity-Ausnahmen lassen sich über die zentrale Blacklist einrichten.

## 8. TNT und Explosionen

### Berechnungsoptimierung

**Verfügbar in Forge 0.3.0.**

FrameGuard optimiert unter anderem:

- Wiederholte Chunkzugriffe bei Explosionsberechnungen.
- Zugriffe während der Deckungsprüfung für Entities.
- Kurzlebige Berechnungsobjekte.
- Chunkzugriffe bei TNT-Kollisionsprüfungen.

Die Berechnungen verwenden weiterhin aktuelle Weltzustände. Frühere Explosionsergebnisse werden nicht pauschal auf spätere Explosionen übertragen.

Die Einstellungen befinden sich unter:

```text
performance.server.tnt_optimization
```

Zu den Schaltern gehören:

| Einstellung | Standard |
| --- | --- |
| `enabled` | `true` |
| `block_access_cache` | `true` |
| `exposure_optimization` | `true` |
| `reduce_allocations` | `true` |
| `movement_chunk_cache` | `true` |
| `max_cached_positions` | `8192` |
| `vanilla_only` | `true` |
| `allow_legacy_ignition_limits` | `false` |

Diese Optimierung arbeitet ohne eine zusätzliche feste Begrenzung der TNT-Anzahl durch den alten Zündschutz.

### Explosions-Drops vor dem Erzeugen zusammenfassen

Passende Drops werden bereits gesammelt, bevor daraus einzelne Item-Entities entstehen.

```toml
[performance.server.explosion_drops]
enabled = true
tnt_only = false
max_stack_size = 64
```

Itemtyp und zusätzliche Daten müssen zusammenpassen. Das jeweilige Itemlimit begrenzt die Stapelgröße zusätzlich.

Die Kompatibilitätseinstellungen und Blacklist-Ausnahmen bestimmen, welche Drops für die erweiterte Bündelung geeignet sind. Ausgenommene Drops werden weiterhin nach der ursprünglichen Verarbeitung behandelt.

Diese Funktion unterscheidet sich von der Zusammenführung bereits auf dem Boden liegender Items.

### TNT-Rauch

Der Client kann die Anzahl neu erzeugter TNT-Rauchpartikel anhand von Dichte und Entfernung reduzieren.

```toml
[performance.client.tnt_smoke]
enabled = true
density_cell_size = 2.0
max_per_cell_per_tick = 2
max_per_tick = 512
distant_distance = 32.0
distant_interval_ticks = 4
far_distance = 64.0
far_interval_ticks = 8
```

- Das Dichtebudget reduziert stark überlappenden Rauch.
- Das Gesamtbudget begrenzt neue TNT-Rauchpartikel pro Tick.
- Die Entfernungsintervalle reduzieren die Häufigkeit weiter entfernter Emissionen.
- `0` deaktiviert das jeweilige Mengenlimit.
- Ein Entfernungsintervall von `1` deaktiviert die entsprechende zeitliche Ausdünnung.

Der Filter betrifft TNT-Rauch und ist kein allgemeiner Filter für sämtliche Partikel anderer Mods.

### Optionaler älterer TNT Guard

Der frühere TNT Guard ist weiterhin vorhanden. Er kann abhängig von Profil, TPS und Einstellungen in zusätzliche TNT-Aktivität eingreifen.

In Forge 0.3.0 ist dafür zunächst ausdrücklich erforderlich:

```toml
[performance.server.tnt_optimization]
allow_legacy_ignition_limits = true
```

Zusätzlich müssen die Einstellungen unter `performance.server.tnt_guard` den Guard aktivieren.

Die Profile `minimal`, `standard` und `aggressive` steuern seine Eingriffsstärke. Je nach Einstellung können Zündungen blockiert oder bereits erzeugte TNT-Entities über ein Fallback entfernt werden.

Dieser Guard kann das Verhalten von TNT-Ketten und technischen Konstruktionen beeinflussen. Seine Einstellungen sind getrennt von den neuen Berechnungsoptimierungen zu betrachten.

NeoForge 0.2.0 besitzt den älteren TNT-Schutz, aber noch nicht die beschriebenen neuen Optimierungen und ihren zusätzlichen Freigabeschalter.

## 9. XP-Orb-Zusammenführung

FrameGuard kann räumlich nahe Erfahrungskugeln zusammenführen, um die Anzahl aktiver Orb-Entities zu reduzieren.

Die vorhandene XP-Menge soll dabei erhalten bleiben. Die Funktion erhöht oder senkt nicht die reguläre Erfahrungsausbeute von Mobs, Blöcken oder Farmen.

Konfigurierbar sind:

- Suchradius und Scan-Intervall.
- Maximaler XP-Wert eines zusammengeführten Orbs.
- Zahl bearbeiteter Orbs und Zusammenführungen.
- In Forge 0.3.0 zusätzlich Budgets für untersuchte Entities und Kandidatenpaare.

Die Verarbeitung erfolgt getrennt in den jeweiligen Dimensionen. Erfahrung wird nicht zwischen Dimensionen verschoben.

Geschützte Dimensionen können in Forge 0.3.0 über die zentrale Blacklist ausgenommen werden.

## 10. Boden-Items und Cleanup

### Zusammenführung

Kompatible Item-Entities können über einen konfigurierbaren Radius zusammengeführt werden. Itemtyp und zusätzliche Daten müssen zusammenpassen.

Die Boden-Stackgröße wird über einen Multiplikator und eine absolute Obergrenze gesteuert. Die Standardeinstellungen erlauben beispielsweise bei einem regulären 64er-Item einen Boden-Stack bis 192.

Das verändert nicht die regulären Stacklimits in Spielerinventaren, Kisten oder Maschinen.

Forge 0.3.0 begrenzt zusätzlich die Sucharbeit pro Scan. Noch nicht bearbeitete Items bleiben für spätere Durchläufe bestehen.

### Schutz kürzlich gedroppter Spieler-Items

Vom Spieler weggeworfene Items können vorübergehend vor der FrameGuard-Zusammenführung und dem Cleanup geschützt werden.

Die Schutzzeit steht unter:

```text
performance.server.ground_item_merge.player_dropped_protection_ticks
```

Standard: `200` Ticks, entsprechend etwa zehn Sekunden bei 20 TPS.

Dieser Schutz ist zeitlich begrenzt. Er ersetzt keine dauerhafte Blacklist-Ausnahme und schützt nicht automatisch vor jeder anderen Spielmechanik oder einem administrativen Item-Bann.

### Cleanup

Überschreitet die Anzahl ungeschützter Item-Entities den eingestellten Grenzwert, kann ein Warn-Countdown beginnen.

Sinkt die Anzahl rechtzeitig wieder unter den Grenzwert, wird der Cleanup abgebrochen. Bleibt die Überschreitung bestehen, entfernt er betroffene ungeschützte Item-Entities.

Wichtige Einstellungen unter `performance.server.ground_item_cleanup`:

| Einstellung | Bedeutung |
| --- | --- |
| `enabled` | Cleanup aktivieren |
| `max_unprotected_items` | Auslöseschwelle |
| `scan_interval_ticks` | Prüfintervall |
| `warning_seconds` | Countdown; `0` bedeutet sofortige Bereinigung |
| `broadcast_warnings` | Warnungen im Chat |
| `warning_points_seconds` | Zeitpunkte der Warnungen |
| `max_removed_per_cleanup` | Entfernungsmaximum; `0` bedeutet kein zusätzliches Maximum |

Das Limit zählt Item-Entities, nicht jedes einzelne Item innerhalb ihrer Stapel. Wird eine Item-Entity entfernt, verschwindet ihr gesamter Stapel.

Dauerhafte Item-Ausnahmen für Zusammenführung und Cleanup werden in Forge 0.3.0 unter `[ground_items]` in der Blacklist eingetragen.

## 11. Entity Cramming Guard

Dieser Guard überwacht geeignete nicht lebende Entities und optional Rüstungsständer, die sich auf derselben Blockposition sammeln.

Spieler, normale lebende Kreaturen und Erfahrungskugeln werden durch diesen Guard nicht entfernt.

Konfigurierbar sind unter anderem:

- Prüfintervall.
- Grenzwert pro Blockposition.
- Behandlung von Rüstungsständern.
- Ausnahmen für Boden-Items und TNT.
- Ausgeschlossene Entitytypen.
- Entfernung überschüssiger Entities.

Bei `max_entity_cramming = 0` verwendet FrameGuard die Vanilla-Regel `maxEntityCramming`. Ist auch diese auf `0` gesetzt, erfolgt keine Begrenzung durch diesen Guard.

**Dieser Bereich kann Entities tatsächlich löschen.** Für Fahrzeuge, Dekorationen und technische Mod-Entities sollten passende Ausnahmen eingerichtet werden.

Forge 0.3.0 berücksichtigt zusätzlich die zentrale Blacklist.

## 12. Item-Ban-System

Administratoren können konkrete Item-IDs verbieten, beispielsweise:

```text
minecraft:bedrock
minecraft:command_block
examplemod:problem_item
```

Abhängig von der Konfiguration berücksichtigt FrameGuard unter anderem:

- Inventare online befindlicher Spieler.
- Enderkisten.
- Geöffnete Container-Menüs und den am Mauszeiger getragenen Stapel.
- Gedroppte Item-Entities.
- Aufheben, Benutzung und Interaktionen mit gebannten Items.

Das System ist keine vollständige Suche durch alle gespeicherten, geschlossenen Inventare der gesamten Welt. Es ersetzt weder eine Berechtigungs-Mod noch eine Rezeptverwaltung.

Ein Bann kann vorhandene Exemplare entfernen. Ein späteres Entbannen stellt gelöschte Items nicht wieder her.

### Vorrang der Blacklist

In Forge 0.3.0 haben passende zentrale Item-Ausnahmen Vorrang vor der normalen Bannliste.

Das betrifft unter anderem globale Item-Ausnahmen und Einträge unter `[item_ban]`. Eine zugelassene API-Registrierung kann ebenfalls eine Item-Ban-Ausnahme erzeugen.

Serverbetreiber können solche automatischen Registrierungen über die API-Freigaben steuern.

## 13. Chunks, Weltgenerierung und Serverlast

### Grundlegende Diagnosen

Beide dokumentierten Editionen können auffällige Chunk-Aktivität und erhöhte Tickzeiten melden.

Mögliche Ursachen sind beispielsweise:

- Erkundung, Elytrenflug und Teleports.
- Weltstart und Dimensionswechsel.
- Chunkloader und Pregeneration.
- Strukturen, Features und neue Dimensionen.
- Maschinen, Farmen, Entitymengen oder langsame Datenträger.

Eine Warnung zeigt erhöhte Aktivität oder Last an. Sie beweist für sich allein keine bestimmte Ursache.

### Adaptive Laststeuerung

**Verfügbar in Forge 0.3.0.**

FrameGuard berücksichtigt die durchschnittliche Zeit pro Server-Tick und unterscheidet zwischen normaler, erhöhter und kritischer Last.

Standardwerte unter `[better_worldgen.scheduler]`:

| Einstellung | Standard | Bedeutung |
| --- | --- | --- |
| `enabled` | `true` | Laststeuerung aktivieren |
| `prioritize_player_chunks` | `true` | Spielernähe und Bewegungsrichtung berücksichtigen |
| `critical_player_radius_chunks` | `2` | Besonders wichtige Umgebung eines Spielers |
| `throttle_mspt` | `40.0` | Schwelle für erhöhte Last |
| `critical_mspt` | `47.0` | Schwelle für kritische Last |
| `recovery_mspt` | `35.0` | Schwelle für die Erholung |
| `recovery_ticks` | `200` | Erforderliche stabile Erholungsphase |

Bei 20 TPS stehen rechnerisch 50 Millisekunden pro Tick zur Verfügung. Die Standardschwellen reagieren daher bereits, bevor diese Zeit dauerhaft ausgeschöpft ist.

### Vorübergehende Sichtweitenanpassung

Bei anhaltender Last kann FrameGuard die serverseitige Sichtweite vorübergehend reduzieren und nach der Erholung wieder erhöhen.

Wichtige Einstellungen:

```text
better_worldgen.scheduler.adaptive_view_distance
better_worldgen.scheduler.minimum_view_distance
better_worldgen.scheduler.maximum_view_distance_reduction
better_worldgen.scheduler.view_distance_adjustment_interval_ticks
```

Das reduziert die Nachfrage nach zusätzlichen Chunks. Es verändert nicht das bereits erzeugte Terrain.

### Priorisierte Chunk-Übertragung

Fertig verfügbare Chunks werden mit einem einstellbaren Budget an Spieler übertragen.

Standardmäßig sind pro Spieler und Tick vorgesehen:

- Normal: bis zu 8 Chunks.
- Erhöhte Last: bis zu 4 Chunks.
- Kritische Last: bis zu 2 Chunks.

Die Warteschlangen sind begrenzt. Ältere wartende Einträge erhalten zusätzliche Priorität; gültige Übertragungen werden nicht allein wegen ihres Alters stillschweigend verworfen.

Diese Funktion steuert die Übertragung bereits verfügbarer Chunks. Sie erzeugt nicht eigenständig das Terrain anderer Mods.

### Budget für die Clientdarstellung

Unter `[performance.client.chunk_render_scheduler]` kann der Client die Übernahme fertiger Chunk-Geometrie über mehrere Bilder verteilen.

Standardmäßig gelten:

- Zeitbudget: 2 Millisekunden pro Bild.
- Maximal 8 Upload-Aufträge pro Bild.
- Mindestens 1 Auftrag pro Bild.
- Unter 45 FPS wird das Zeitbudget mit `0.5` multipliziert.

Ein niedrigeres Budget kann Bildzeitspitzen reduzieren. Gleichzeitig kann die sichtbare Fertigstellung einer großen Menge neuer Chunk-Geometrie länger dauern.

### Dauerhaft geladene Chunks entlasten

FrameGuard kann erkannte dauerhaft geladene Chunks bei kritischer Last entlasten. Dabei berücksichtigt es den eingestellten Spielerschutzradius sowie passende Dimensions- und Mod-Ausnahmen.

Es gibt zwei Stufen:

**Safe Pause:** Geeignete Block-, Block-Entity- und Nichtspieler-Entity-Ticks werden zeitweise pausiert. Die gespeicherten Chunkloader-Registrierungen bleiben erhalten.

**Temporäres Entladen:** Optional können laufende Ladetickets vorübergehend gelöst werden. Die gespeicherten Registrierungen bleiben bestehen; nach der Erholung können die Tickets wiederhergestellt werden.

Standardwerte:

```toml
[better_worldgen.forced_chunk_relief]
enabled = true
safe_pause = true
player_protection_radius_chunks = 3
pause_after_critical_ticks = 40
temporary_unload = false
temporary_unload_after_critical_ticks = 200
```

Die Funktion betrifft unterstützte persistente Vanilla- und Forge-Tickets. Sie ist kein universeller Ausschalter für jede Art von Chunkloading durch andere Mods.

Auch eine Pause beeinflusst den zeitlichen Ablauf von Farmen und Maschinen. Die stärkere Entladestufe ist deshalb standardmäßig deaktiviert.

### Detaillierte Generierungsdiagnose

Forge 0.3.0 kann zusätzlich langsame Vorgänge zuordnen:

- Chunk-Generierungsstufen.
- Erzeugung von Strukturstarts.
- Platzierte Features.

Die Ergebnisse lassen sich unter anderem mit folgendem Befehl anzeigen:

```text
/frameguard betterworldgen top
```

FrameGuard ersetzt dadurch keinen Weltgenerator und verändert nicht absichtlich Seeds, Biome oder Strukturpositionen.

Ältere Konfigurationsnamen für einen „Chunk Save Optimizer“ oder „Structure Spacing Guard“ sind kein Nachweis für eine aktive Funktion. Diese Wiki führt nicht angebundene Platzhalter nicht als vorhandene Optimierung auf.

## 14. Zentrale Blacklist

**Verfügbar in Forge 0.3.0.**

Die Datei:

```text
config/frameguard/frameguard-blacklist.toml
```

legt fest, welche Inhalte FrameGuard in den jeweils unterstützten Systemen ausnehmen soll.

Hier bedeutet „Blacklist“ überwiegend **Schutz vor FrameGuard-Eingriffen**. Sie ist nicht mit der Bannliste unerlaubter Items zu verwechseln.

### Bereiche

| Abschnitt | Zweck |
| --- | --- |
| `[global]` | Übergreifende Namespace-, Dimensions- und Item-Ausnahmen |
| `[entity_render_guard]` | Entities vor FrameGuard-Ausblendung schützen |
| `[entity_cramming_guard]` | Entitytypen vor Entfernung durch diesen Guard schützen |
| `[ground_items]` | Items von Zusammenführung, Cleanup und erweiterter Explosions-Drop-Bündelung ausnehmen |
| `[item_ban]` | Ausnahmen vom Item-Ban-System |
| `[tnt]` | Explosionsquellen von den neuen TNT-Systemen ausnehmen |
| `[storage_optimizations]` | Block-Entities und Itemrahmen-Inhalte von Lageroptimierungen ausnehmen |
| `[log_processing]` | Grenzen für Dateianalyse und Export |
| `[api]` | Automatische Registrierungen anderer Mods steuern |

### Beispiel für manuelle Ausnahmen

Das folgende Beispiel zeigt ausgewählte Abschnitte. Vorhandene Einträge sollten ergänzt und nicht unbeabsichtigt ersetzt werden.

```toml
[global]
ignored_mod_namespaces = []
ignored_dimensions = ["examplemod:technical_dimension"]
protected_item_types = ["examplemod:unique_tool"]

[entity_render_guard]
always_render_namespaces = []
always_render_entity_types = [
    "minecraft:player",
    "minecraft:ender_dragon",
    "minecraft:wither",
    "examplemod:important_npc"
]

[ground_items]
protected_namespaces = []
protected_item_types = ["examplemod:stateful_item"]

[tnt]
protected_namespaces = []
protected_entity_types = ["examplemod:special_tnt"]

[storage_optimizations]
protected_block_entity_namespaces = []
protected_block_entity_types = ["examplemod:machine"]
vanilla_item_frame_renderer_for_items = ["examplemod:live_display"]
```

`examplemod` und die Beispiel-IDs müssen durch die tatsächlichen Registry-IDs ersetzt werden.

Eine Block-Entity-ID muss nicht mit der ID des zugehörigen Blocks identisch sein.

### Reichweite der Ausnahmen

Ausnahmen gelten für die FrameGuard-Pfade, die den jeweiligen Blacklist-Bereich auswerten. Sie schalten weder Vanilla-Verhalten noch Eingriffe anderer Mods ab.

Ein geschütztes TNT kann beispielsweise von FrameGuards neuer Optimierung ausgenommen sein und trotzdem weiterhin nach den normalen Minecraft-Regeln explodieren.

Globale Namespace-Ausnahmen können weitreichend sein. Für ein einzelnes problematisches Item ist eine gezielte Item-Ausnahme meist genauer.

## 15. Diagnoseexport und Datenschutz

### Manueller Export

Der Clientbefehl lautet:

```text
/frameguard exportlogs
```

Der Export erfolgt im Hintergrund. Die fertige ZIP liegt unter:

```text
frameguard-exports
```

Je nach Einstellung wird die Datei `FrameGuard_logs_latest.zip` nach einem erfolgreichen Export ersetzt oder eine neue Datei mit Zeitangabe erstellt.

### Standardverhalten in Forge 0.3.0

Standardmäßig enthält der Export gefilterte Diagnoseinformationen und eine Zusammenfassung. Ungefilterte Originaldateien sind nicht standardmäßig eingeschlossen.

```toml
[log_export]
include_raw_files = false
```

Die Zusammenfassung beschreibt unter anderem, welche Daten verarbeitet, übersprungen oder durch Grenzen gekürzt wurden.

Bekannte sensible Inhalte werden in der gefilterten Ausgabe bereinigt. Trotzdem sollte jedes Paket vor dem Teilen geprüft werden.

### Welche Dateien werden analysiert?

Die Standardfreigabe umfasst:

```text
logs/latest.log
logs/debug.log
crash-reports/*.txt
```

Das sind Dateipfade, keine Filter nach dem Urheber einer Logmeldung. Auch in `latest.log` und `debug.log` können Meldungen anderer Mods stehen.

FrameGuard durchsucht nicht allein aufgrund dieser Freigabe beliebige Mod-Ordner. Das Ergänzen eines Pfades in der Freigabeliste fügt dem Exporter außerdem nicht automatisch eine neue Datenquelle hinzu.

### Analyse und Export getrennt steuern

Die Blacklist unterscheidet:

| Einstellung | Wirkung |
| --- | --- |
| `scan_vanilla_files_only` | Analyse auf die freigegebenen Standardpfade beschränken |
| `allowed_vanilla_scan_paths` | Pfade, die für die Analyse zulässig sind |
| `never_scan_paths` | Passende Dateien nicht inhaltlich analysieren |
| `never_export_paths` | Passende Dateien nicht in das Diagnosepaket aufnehmen |

**Ein reines Scan-Verbot ist kein allgemeines Verbot jedes Dateizugriffs.** Bei ausdrücklich aktiviertem Rohdateiexport kann eine nicht analysierte Datei weiterhin kopiert werden, sofern der Export erlaubt ist.

Soll eine Datei weder analysiert noch als Rohdatei aufgenommen werden, wird sie in beide Sperrlisten eingetragen.

In Forge 0.3.0 verhindert ein Exportverbot außerdem, dass eine gefilterte Analyse dieser Quelle in der ZIP erzeugt wird.

### Pfadmuster

Pfadmuster beziehen sich auf den Minecraft-Spielordner:

```text
config/examplemod/**
logs/private-*.log
examplemod-data/**
```

Verwendet werden relative Pfade mit `/`. Unterstützt werden `*`, `**` und `?`. ID-Listen für Items oder Entities verwenden dagegen konkrete Registry-IDs und keine solchen Pfadwildcards.

Für Geheimnisse oder private Moddaten sind beide Dateisperren sinnvoll. Absolute Betriebssystempfade und übergeordnete Verzeichnisse sind dafür nicht vorgesehen.

### Rohdateiexport

Mit:

```toml
[log_export]
include_raw_files = true
```

können zusätzliche Originaldateien aufgenommen werden, soweit Exportregeln und Budgets dies erlauben. Dazu gehören ausgewählte Logs, Crash-Reports und FrameGuard-Konfigurationen.

Rohdateien können personenbezogene Angaben, Serveradressen, lokale Pfade oder Zugangsdaten enthalten. Sie werden nicht durch die Bereinigung der gefilterten Analyse automatisch anonymisiert.

### Arbeitsgrenzen und Filter

Forge 0.3.0 bietet Grenzen für:

- Bytes pro Datei.
- Insgesamt gelesene Bytes.
- Archivgröße.
- Anzahl Dateien beziehungsweise Zugriffe.
- Länge einzelner Zeilen.
- Insgesamt gelesene Zeilen.
- Arbeitszeit.
- Treffer und ausgegebene Kontextzeilen.

Das Zeitbudget wird während der Verarbeitung überprüft. Es ist keine Garantie, dass eine blockierende Betriebssystemoperation exakt nach dieser Zeit beendet wird.

Zusätzliche Ignore-Muster unterstützen eine begrenzte Syntax, unter anderem Klartext, `.*`, `(?i)` und einfache Alternativen wie `(a|b)`. Sie sind keine uneingeschränkte Java-Regex-Schnittstelle.

### Automatischer Crash-Export

Die Einstellung befindet sich unter:

```toml
[crash_export]
auto_export_on_crash = true
```

Bei erkannten Absturzsituationen versucht FrameGuard einen Export. Kann dieser nicht abgeschlossen werden, kann ein ausstehender Export für den nächsten Start vermerkt werden.

In Forge 0.3.0 wartet dieser Startversuch auf die geladenen Client- und Blacklist-Einstellungen. Ein harter Prozessabbruch, ein Systemabsturz oder ein sehr früher Ladefehler kann trotzdem verhindern, dass ein Bericht entsteht.

### Unterschied zu NeoForge 0.2.0

Der ältere NeoForge-Export kann bereits standardmäßig Original-Logs, Crash-Reports und Konfigurationsdateien enthalten.

Die zusätzlichen Blacklist-Regeln, der gefilterte Standardexport und die beschriebenen Forge-0.3.0-Arbeitsgrenzen dürfen für NeoForge 0.2.0 nicht vorausgesetzt werden.

FrameGuard lädt Diagnosepakete nicht automatisch zu einem externen Dienst hoch.

## 16. Befehle

### Client

| Befehl | Funktion |
| --- | --- |
| `/frameguard exportlogs` | Lokales Diagnosepaket erstellen |

### Server

| Befehl | Funktion | Verfügbarkeit |
| --- | --- | --- |
| `/frameguard item ban` | Item in der Hand bannen | Beide dokumentierten Editionen |
| `/frameguard item banlist` | Bannliste anzeigen | Beide |
| `/frameguard item list` | Alternative für die Bannliste | Beide |
| `/frameguard item unban <item_id>` | Item entbannen | Beide |
| `/frameguard betterworldgen status` | Konfigurationsstatus; in Forge zusätzlich erweiterter Laufzeitstatus | Beide, mit unterschiedlichem Umfang |
| `/frameguard betterworldgen top` | Aufgezeichnete langsame Generierungsvorgänge anzeigen | Forge 0.3.0 |
| `/frameguard authenticity` | Ergebnis der internen Herkunftsprüfung anzeigen | Forge 0.3.0 |

Beispiel:

```text
/frameguard item unban minecraft:bedrock
```

Die Serverbefehle verwenden die eingestellte Minecraft-Berechtigungsstufe:

```toml
[commands]
permission_level = 3
```

Zulässig sind Werte von `0` bis `4`. Item-Ban-Unterbefehle setzen außerdem ein aktiviertes Item-Ban-System voraus.

## 17. Entwickler: die Blacklist-API verwenden

### Zweck und Verfügbarkeit

Die aktuelle öffentliche Integrationsschnittstelle ist die **FrameGuard Blacklist API** für **Forge 0.3.0 / Minecraft 1.20.1**.

Der Klassenname lautet:

```java
de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi
```

Andere Mods können darüber Inhalte von bestimmten FrameGuard-Eingriffen ausnehmen. Dazu benötigen sie keinen Zugriff auf den FrameGuard-Quellcode.

Die API ist derzeit keine allgemeine Rendering-, Shader-, Task-Scheduler- oder Performance-Plugin-Schnittstelle. Sie dient der Registrierung von Ausnahmen.

NeoForge 0.2.0 enthält diese Klasse nicht.

### Grundregeln

- Registrierungen gelten für den aktuellen Spielprozess.
- Die API schreibt keine Einträge in die TOML-Datei des Nutzers.
- Eine Mod registriert ihre Ausnahmen bei jedem Start erneut.
- Der Nutzer entscheidet, welche Mods registrieren dürfen.
- Registrierungen auf einem dedizierten Server werden nicht automatisch zum Client übertragen.
- Die eigene Mod muss auch bei fehlendem FrameGuard oder abgelehnter Registrierung sinnvoll weiterarbeiten.
- Die API wird während der Initialisierung verwendet, nicht in jedem Tick oder Renderdurchlauf.

Für Forge eignet sich das Common-Setup-Ereignis. Die Registrierung kann dort mit `event.enqueueWork(...)` eingeplant werden.

### Freigaben durch den Nutzer

In `frameguard-blacklist.toml`:

```toml
[api]
allow_mod_registrations = true
log_registrations = true
allowed_mod_ids = []
blocked_mod_ids = []
```

| Einstellung | Bedeutung |
| --- | --- |
| `allow_mod_registrations` | Hauptschalter für automatische Registrierungen |
| `log_registrations` | Neu akzeptierte Einträge einmalig als INFO protokollieren |
| `allowed_mod_ids` | Optionale Erlaubnisliste; leer erlaubt alle nicht gesperrten Mod-IDs |
| `blocked_mod_ids` | Sperrliste; hat Vorrang vor der Erlaubnisliste |

Beispiel für eine eingeschränkte Freigabe:

```toml
[api]
allow_mod_registrations = true
log_registrations = true
allowed_mod_ids = ["examplemod", "another_mod"]
blocked_mod_ids = ["blocked_mod"]
```

Die Regeln werden sowohl beim Registrieren als auch beim späteren Verwenden geprüft. Wird eine aktualisierte Konfiguration geladen, können bereits gespeicherte Laufzeitregistrierungen dadurch unwirksam werden.

Manuelle Blacklist-Einträge bleiben davon unabhängig.

Abgelehnte Registrierungen werden nicht vorgemerkt. Wird die API später freigegeben, muss die betreffende Mod erneut registrieren oder Minecraft neu gestartet werden.

### Verfügbare Registrierungsmethoden

Alle folgenden Methoden besitzen die Form:

```java
RegistrationResult methode(String registeringModId, String value);
```

Der erste Parameter ist die Mod-ID der registrierenden Mod. Der zweite Parameter enthält die zu schützende ID, einen Namespace oder ein relatives Pfadmuster.

| Methode | Zweiter Parameter | Wirkung |
| --- | --- | --- |
| `registerIgnoredNamespace` | Namespace | Übergreifende Ausnahme in den ID-basierten FrameGuard-Systemen, die die zentrale Blacklist auswerten |
| `registerIgnoredDimension` | Dimensions-ID | Ausnahme in den dimensionsbezogenen Performance- und Diagnosepfaden |
| `registerGloballyProtectedItem` | Item-ID | Übergreifender Schutz in den angebundenen itembezogenen Systemen, einschließlich Item-Ban-Ausnahmen |
| `registerAlwaysRenderedEntity` | Entitytyp-ID | Entity Render Guard darf diesen Typ nicht ausblenden |
| `registerCrammingProtectedEntity` | Entitytyp-ID | Entity Cramming Guard darf diesen Typ nicht entfernen |
| `registerProtectedGroundItem` | Item-ID | Keine FrameGuard-Bodenitem-Zusammenführung, kein Cleanup und keine erweiterte Explosions-Drop-Bündelung für dieses Item |
| `registerProtectedTntEntity` | Entitytyp-ID | Diese Quelle von den neuen TNT-Optimierungen, TNT-Rauchfilterung und zugehöriger Drop-Bündelung ausnehmen |
| `registerItemBanExemption` | Item-ID | Ausnahme vom Item-Ban-System |
| `registerStorageProtectedBlockEntity` | Block-Entity-Typ-ID | Ausnahme von statischer Kistendarstellung und Trichter-Ruhemodus |
| `registerStaticFrameProtectedItem` | Item-ID | Itemrahmen mit diesem Inhalt verwenden den normalen dynamischen Renderer |
| `registerNeverScannedPath` | Relatives Pfadmuster | Quelle nicht durch die Loganalyse lesen lassen |
| `registerNeverExportedPath` | Relatives Pfadmuster | Quelle vom Diagnoseexport ausschließen |

Für die Registry-ID-Methoden existieren außerdem Überladungen mit `ResourceLocation`.

**Wichtige Abgrenzungen:**

- `registerProtectedGroundItem` hebt einen Item-Bann nicht automatisch auf.
- `registerItemBanExemption` und globale Item-Ausnahmen können einer normalen Bannliste vorgehen.
- `registerProtectedTntEntity` deaktiviert nicht den separat freigeschalteten älteren TNT-Zündschutz.
- Eine Render-Ausnahme lädt keine Entity und erzwingt keine Sichtbarkeit außerhalb der normalen Minecraft-Darstellung.
- Eine Storage-Ausnahme erzeugt keinen eigenen Renderer; sie lässt die normale Verarbeitung bestehen.
- Es gibt derzeit keine öffentliche Methode zum Entfernen einzelner Registrierungen oder zum dauerhaften Speichern in der Nutzer-Config.

### Rückgabewerte

| Ergebnis | Bedeutung |
| --- | --- |
| `ADDED` | Eintrag wurde hinzugefügt |
| `ALREADY_REGISTERED` | Derselbe Eintrag wurde für diese Mod bereits registriert |
| `API_DISABLED` | Automatische Registrierungen sind deaktiviert |
| `MOD_NOT_ALLOWED` | Die Mod-ID ist nach der Nutzerkonfiguration nicht zugelassen |
| `INVALID_MOD_ID` | Die angegebene registrierende Mod-ID ist ungültig |
| `INVALID_VALUE` | Die übergebene ID oder das Pfadmuster ist ungültig |

Eine syntaktisch gültige Registry-ID ist kein Nachweis, dass der betreffende Inhalt tatsächlich registriert ist. Entwickler müssen ihre IDs selbst korrekt angeben.

Zusätzliche Abfragen:

```java
boolean isRegistrationAllowed(String registeringModId);

int getActiveRegistrationCount(String registeringModId);
```

`getActiveRegistrationCount` zählt aktuell wirksame API-Einträge dieser Mod. Manuelle TOML-Einträge sind darin nicht enthalten.

### Beispiel A: optionale Integration ohne FrameGuard-Build-Abhängigkeit

Dieses Beispiel verwendet Java-Reflection. Dadurch benötigt die eigene Mod weder FrameGuard-Quellcode noch einen FrameGuard-Import beim Kompilieren.

Die Forge-Imports gehören zur normalen Forge-Entwicklungsumgebung.

Ersetze `examplemod`, das Java-Package und die Beispiel-IDs durch die Angaben deiner Mod. Die Klasse muss im eigenen Modprojekt liegen.

```java
package examplemod.compat;

import net.minecraftforge.eventbus.api.SubscribeEvent;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent;

@Mod.EventBusSubscriber(
        modid = "examplemod",
        bus = Mod.EventBusSubscriber.Bus.MOD
)
public final class FrameGuardCompat {

    private static final String MOD_ID = "examplemod";
    private static final String API_CLASS =
            "de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi";

    private static final System.Logger LOGGER =
            System.getLogger(FrameGuardCompat.class.getName());

    private FrameGuardCompat() {
    }

    @SubscribeEvent
    public static void onCommonSetup(FMLCommonSetupEvent event) {
        event.enqueueWork(FrameGuardCompat::register);
    }

    private static void register() {
        try {
            Class<?> api = Class.forName(
                    API_CLASS,
                    false,
                    FrameGuardCompat.class.getClassLoader()
            );

            Object allowed = api
                    .getMethod("isRegistrationAllowed", String.class)
                    .invoke(null, MOD_ID);

            if (!Boolean.TRUE.equals(allowed)) {
                LOGGER.log(
                        System.Logger.Level.INFO,
                        "FrameGuard-Ausnahmen sind für diese Mod nicht freigegeben."
                );
                return;
            }

            add(api, "registerAlwaysRenderedEntity",
                    "examplemod:important_npc");

            add(api, "registerProtectedGroundItem",
                    "examplemod:stateful_item");

            add(api, "registerStaticFrameProtectedItem",
                    "examplemod:live_display");

            add(api, "registerNeverScannedPath",
                    "examplemod-data/**");

            add(api, "registerNeverExportedPath",
                    "examplemod-data/**");

        } catch (ClassNotFoundException missingApi) {
            // FrameGuard oder diese API ist nicht vorhanden.
            // Die eigene Mod funktioniert ohne die Integration weiter.
        } catch (ReflectiveOperationException | LinkageError error) {
            LOGGER.log(
                    System.Logger.Level.WARNING,
                    "Die optionale FrameGuard-Integration konnte "
                            + "nicht vollständig eingerichtet werden.",
                    error
            );
        }
    }

    private static void add(
            Class<?> api,
            String methodName,
            String value
    ) throws ReflectiveOperationException {

        Object result = api
                .getMethod(methodName, String.class, String.class)
                .invoke(null, MOD_ID, value);

        String status = String.valueOf(result);

        if (!"ADDED".equals(status)
                && !"ALREADY_REGISTERED".equals(status)) {
            LOGGER.log(
                    System.Logger.Level.WARNING,
                    "FrameGuard-Registrierung abgelehnt: "
                            + methodName + " / " + value + " / " + status
            );
        }
    }
}
```

Das Beispiel registriert auf der jeweiligen physischen Seite, auf der die Mod geladen wird. Es benötigt keine zusätzliche Pflichtabhängigkeit zu FrameGuard.

Es sollte nicht gleichzeitig noch einmal über einen zweiten Setup-Listener aufgerufen werden.

### Beispiel B: direkte Java-Aufrufe

Wer direkte Imports bevorzugt, kann die unveränderte FrameGuard-JAR als reine Compile-Abhängigkeit verwenden. Dafür wird kein Quellcode benötigt.

Ein einfaches lokales Gradle-Beispiel für die String-basierten Aufrufe:

```groovy
dependencies {
    compileOnly files("libs/frameguard-0.3.0.jar")
}
```

Die JAR wird hierfür aus der offiziellen Quelle bezogen und lokal unter `libs` abgelegt. `compileOnly` sorgt nicht dafür, dass FrameGuard automatisch im Spiel geladen oder in die eigene Mod eingebettet wird.

Die Klasse mit direkten API-Verweisen muss getrennt bleiben und erst aufgerufen werden, nachdem eine passende FrameGuard-Ausgabe als vorhanden erkannt wurde.

```java
package examplemod.compat;

import de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi;

public final class DirectFrameGuardCompat {

    private DirectFrameGuardCompat() {
    }

    public static void register() {
        var result =
                FrameGuardBlacklistApi.registerProtectedGroundItem(
                        "examplemod",
                        "examplemod:stateful_item"
                );

        switch (result) {
            case ADDED, ALREADY_REGISTERED -> {
                // Gewünschte Ausnahme ist registriert.
            }
            case API_DISABLED, MOD_NOT_ALLOWED -> {
                // Entscheidung des Nutzers respektieren.
            }
            case INVALID_MOD_ID, INVALID_VALUE -> {
                throw new IllegalArgumentException(
                        "Ungültige FrameGuard-Registrierung: " + result
                );
            }
        }
    }
}
```

Ein reiner Test auf die Mod-ID reicht nicht aus, wenn auch ältere FrameGuard-Ausgaben ohne API unterstützt werden sollen. Dann muss zusätzlich die geeignete Version beziehungsweise die API-Verfügbarkeit geprüft werden.

FrameGuard-Klassen sollen nicht in die eigene JAR kopiert, verschattet oder als veränderte eingebettete Mod weiterverteilt werden.

### Client und Server richtig behandeln

| Gewünschte Ausnahme | Wo registrieren? |
| --- | --- |
| Entity nicht durch FrameGuard ausblenden | Client |
| Itemrahmen-Inhalt dynamisch darstellen | Client |
| TNT-Rauch ausnehmen | Client |
| Item vor serverseitigem Cleanup schützen | Server |
| Item-Ban-Ausnahme | Server |
| TNT-Berechnung ausnehmen | Server |
| Trichter-Ruhemodus ausnehmen | Server |
| Statische Kistendarstellung ausnehmen | Client |
| Diagnosequelle sperren | In der Installation, die den Export ausführt |

Eine gemeinsame Registrierung auf beiden Seiten ist für viele Mods unkompliziert. Sie ersetzt jedoch keine Übertragung zwischen getrennten Installationen.

### Früher Dateischutz

API-Ausnahmen gelten erst, nachdem die registrierende Mod ihren Aufruf ausgeführt hat.

Soll eine Datei bereits während früher Startphasen oder bei einem unmittelbar nach dem Start nachgeholten Diagnoseexport geschützt sein, muss die entsprechende Regel schon in der manuellen Blacklist stehen.

Die API ist deshalb kein Ersatz für dauerhaft konfigurierte Datenschutzregeln.

### Integrationen prüfen

Vor der Veröffentlichung einer Integration sollten Entwickler mindestens testen:

1. Eigene Mod ohne FrameGuard.
2. Eigene Mod mit FrameGuard Forge 0.3.0.
3. API vollständig deaktiviert.
4. Eigene Mod-ID nicht zugelassen beziehungsweise gesperrt.
5. Gewünschte Ausnahme auf der richtigen Client- oder Serverseite.
6. Verhalten nach einem Neustart.
7. Korrekte Behandlung aller Registrierungsresultate.

Die angegebene registrierende Mod-ID wird für die Nutzerregeln verwendet. Sie ist kein kryptografischer Herkunftsnachweis. Mods laufen im selben Java-Prozess; die API ist eine kooperative Integrationsschnittstelle und keine Sicherheits-Sandbox.

## 18. Offizielle Builds prüfen

Signierte offizielle Forge-Veröffentlichungen enthalten eine digitale Signatur. Damit lässt sich prüfen, ob der Inhalt von Nachtvisionar signiert wurde und anschließend unverändert geblieben ist.

Die Mod zeigt das interne Prüfergebnis im Log. Serveradministratoren können außerdem verwenden:

```text
/frameguard authenticity
```

Für eine unabhängige Prüfung wird der separat veröffentlichte Verifier verwendet. Er benötigt Java 17 und keine laufende Minecraft-Installation.

```text
java -jar frameguard-release-verifier.jar frameguard-0.3.0.jar 28781f5ea4ad9067545cc25ddf42540b0f13ab7617c8c65e48a981f6396b4e95
```

Der Verifier gehört nicht in den `mods`-Ordner.

Verifier und Fingerabdruck müssen aus einem vertrauenswürdigen offiziellen Kanal stammen.

| Ergebnis | Bedeutung |
| --- | --- |
| `VERIFIED` mit Exit-Code `0` | Erfolgreich gegen die erwartete Identität geprüft |
| `UNSIGNED` | Keine nachgewiesene offizielle Signatur |
| `INVALID` | Signatur, Identität oder Archivinhalt besteht die Prüfung nicht |

Eine gültige Signatur bestätigt Herkunft und Integrität. Sie garantiert keine Fehlerfreiheit und verhindert weder das Kopieren noch das Dekompilieren einer JAR.

## 19. Kompatibilität

Mehrere Mods können dieselben Bereiche verändern. Besonders relevant sind Überschneidungen bei:

- Explosionsberechnung und TNT-Kollisionen.
- Item- und XP-Zusammenführung.
- Cleanup und Entity-Limits.
- Kisten- und Itemdarstellung.
- Trichterverarbeitung.
- Chunk-Übertragung und Rendering.
- Dauerhaft geladenen Chunks.

Bei erkannten Mod-IDs `lithium`, `canary` oder `radium` deaktiviert Forge 0.3.0 vorsorglich seine überlappenden neuen Explosions- und TNT-Kollisionseingriffe. Dazu gehört die dort eingebundene Drop-Bündelung. Der Rauchfilter bleibt verfügbar.

Diese Erkennung ist keine allgemeine Kompatibilitätsgarantie für ein vollständiges Modpack.

Bei einem vermuteten Konflikt lässt sich zunächst der betroffene FrameGuard-Bereich deaktivieren oder eine gezielte Blacklist-Ausnahme setzen.

Eine eigene Shader-Renderunterstützung ist in der hier dokumentierten API nicht enthalten.

## 20. Einrichtung, Updates und Fehlerbehebung

### Neue Server einrichten

Nach dem ersten Start sollten die erzeugten Configs geprüft werden. Besonders relevant sind Funktionen, die Inhalte entfernen oder Abläufe vorübergehend anhalten:

- Boden-Item-Cleanup.
- Entity Cramming Guard.
- Item-Bans.
- Optionaler älterer TNT Guard.
- Pause oder Entladen dauerhaft geladener Chunks.

Grenzwerte und Ausnahmen lassen sich zunächst in einer Testwelt prüfen. Anschließend können TPS, Tickzeiten und Client-Framezeiten unter typischer Last beobachtet werden.

### Aktualisieren

1. Changelog der passenden Edition lesen.
2. Minecraft beziehungsweise den Server vollständig beenden.
3. Welt und Configs sichern.
4. Die alte JAR aus dem aktiven `mods`-Ordner nehmen.
5. Die neue passende JAR einsetzen.
6. Prüfen, dass nur eine FrameGuard-Version aktiv ist.
7. Starten und Config sowie Log prüfen.
8. Wichtige Farmen, Lager und Schutzregeln kontrollieren.

Bestehende Configs müssen nicht grundsätzlich gelöscht werden. Bei Problemen können sie gesichert und außerhalb des aktiven Config-Ordners aufbewahrt werden, bevor neue Standarddateien erzeugt werden.

### Häufige Fragen

**Minecraft startet nicht**

Minecraft-Version, Modloader, Java und die verwendete FrameGuard-Datei prüfen. Auch doppelte Moddateien und die erste relevante Fehlermeldung im Log kontrollieren.

**Das HUD fehlt**

Clientinstallation, F9-Belegung, `hud_state.hud_enabled`, Position und mögliche Überschneidungen mit anderen HUDs prüfen.

**TPS zeigt N/A**

Serverinstallation, TPS-Synchronisierung und empfangenen Serverstatus prüfen.

**Ressourcenwerte zeigen N/A**

Ressourcenüberwachung, einzelne Sichtbarkeitsschalter und verfügbare Messverfahren prüfen. Nicht jede Umgebung stellt jeden Wert bereit.

**Items verschwinden**

Item-Bans, Cleanup, abgelaufenen Spieler-Drop-Schutz, Entity Cramming und andere Cleanup-Mods prüfen. In Forge zusätzlich die zentralen Ausnahmen kontrollieren.

**TNT verhält sich unerwartet**

Zunächst feststellen, ob der alte TNT Guard ausdrücklich freigeschaltet wurde. Anschließend dessen Profil, TPS-Schwelle, Mengenlimit und Fallback prüfen. Auch Überschneidungen mit anderen TNT-Mods berücksichtigen.

**Chunks erscheinen verzögert**

Serverlast, neue Weltgenerierung, Sichtweite, Übertragungsbudget und Client-Upload-Budget prüfen. Ein stark reduziertes Budget kann eine Lastspitze glätten und zugleich den sichtbaren Aufbau verlängern.

**Eine Farm oder Maschine pausiert**

Die Lastanzeige und `better_worldgen.forced_chunk_relief` prüfen. Eine gezielte Dimensions- oder Mod-Ausnahme kann erforderlich sein.

**Eine API-Ausnahme wirkt nicht**

Edition und API-Verfügbarkeit prüfen, Registrierungsresultat auswerten, Nutzerfreigabe und korrekte Registry-ID kontrollieren. Außerdem sicherstellen, dass auf der zuständigen Client- oder Serverseite registriert wurde.

**Ein Diagnosepaket enthält weniger Daten als erwartet**

Zusammenfassung in der ZIP, Blacklist, Rohdateischalter und Arbeitsgrenzen prüfen. Ein begrenzter Export ist nicht automatisch fehlgeschlagen.

FrameGuard kann bestimmte Lastquellen reduzieren. Der erreichbare Nutzen hängt von Hardware, Welt, Einstellungen und Modkombination ab.

## 21. Modpacks, Lizenz und Support

FrameGuard wird unter **All Rights Reserved** veröffentlicht.

Die Nutzung auf privaten und öffentlichen Servern sowie die Einbindung der unveränderten JAR in kostenlose Modpacks ist unter den Lizenzbedingungen erlaubt. Eigene FrameGuard-Konfigurationen dürfen angepasst und weitergegeben werden.

Die Mod soll aus der offiziellen Quelle bezogen werden. Unzulässig sind insbesondere der Verkauf der Mod, die Weitergabe veränderter JARs, die unberechtigte Weitergabe ihres Quellcodes oder ihrer Assets und die Ausgabe von FrameGuard als eigenes Werk.

Freiwillige Spenden sind zulässig, solange sie nicht Voraussetzung für den Zugang zu FrameGuard beziehungsweise dem kostenlosen Modpack sind. Maßgeblich ist die mit der jeweiligen Veröffentlichung gelieferte Lizenz.

Die Nutzung der hier dokumentierten API erfordert keine Veröffentlichung des FrameGuard-Quellcodes und keine Änderung der FrameGuard-JAR.

Vor dem Teilen von Diagnosepaketen sollten auch gefilterte Berichte auf persönliche und serverspezifische Informationen geprüft werden.

### Offizielle Links

- [[FrameGuard auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard)](https://www.curseforge.com/minecraft/mc-mods/frameguard)
- [[FrameGuard-Discord-Server](https://discord.gg/hH7mPYR9vG)](https://discord.gg/hH7mPYR9vG)

Hilfreich für Fehlermeldungen sind die genaue FrameGuard-Ausgabe, Minecraft- und Modloader-Version, betroffene Funktion, eine kurze Anleitung zum Nachstellen und ein vorher geprüftes Diagnosepaket.