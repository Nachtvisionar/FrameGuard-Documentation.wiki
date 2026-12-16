# FrameGuard auf Servern

FrameGuard liest die Server-TOML und die Blacklist aus `config/frameguard/` der Serverinstallation. Beim selbst gehosteten Einzelspieler oder LAN-Spiel übernimmt der integrierte Server diese Rolle. Dedizierte Server verwenden die passende signierte JAR in ihrem eigenen Spielverzeichnis. Für Minecraft 1.16.5 gilt die separate [Forge-1.16.5-Beta](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Forge-1.16.5-Beta). [Startprüfung](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#herkunft-eines-offiziellen-builds-pr%C3%BCfen)

## Mehrspieler und Zugang

| Serverausgabe | Mindestversion für Clients mit FrameGuard | Clients ohne FrameGuard bei Werkseinstellung |
| --- | --- | --- |
| Forge 1.20.1 oder NeoForge 1.21.1 ab 0.6.6 | Offiziell signierte passende Ausgabe ab `0.6.6` | Zugelassen |
| Forge 1.16.5 ab 0.6.6-beta.1 | Offiziell signierte 1.16.5-Ausgabe ab `0.6.6-beta.1` | Zugelassen |

Die Mindestversion ist fest. Eine Clientinstallation mit 0.6.4 oder 0.6.5 benötigt für einen aktuellen modernen Server ein Update. Beim Beitritt prüft FrameGuard die signierte Version, den Minecraft-Stand und den Modloader. Gemeinsame Funktionen werden nach den unterstützten Datenkanälen freigegeben.

Die Einstellung `[network].require_frameguard_client` steht standardmäßig auf `false`. Um FrameGuard für alle Spieler zu verlangen, ändere in `config/frameguard/frameguard-server.toml` den vorhandenen Abschnitt und starte den Server neu.

```toml
[network]
require_frameguard_client = true
```

`/frameguard version` zeigt die geprüfte Serverversion. `/frameguard version <Spieler>` zeigt die geprüfte Version eines verbundenen Spielers, sofern ein Nachweis vorliegt. Die Befehle verwenden `[commands].permission_level` und antworten der ausführenden Person.

## Leistung beobachten

Vergleiche bei Serverrucklern TPS, durchschnittliche Tickdauer in Millisekunden (MSPT) und einzelne Spitzen. Bei 20 TPS hat der Server ungefähr 50 ms pro Tick. Eine erhöhte Chunk-Aktivität kann von neuen Weltbereichen, Teleports, Elytra, Maschinen, Chunkloadern oder dem Serverstart kommen. Das Laden vorhandener Chunks und die erstmalige Weltgenerierung verursachen unterschiedliche Last.

### Regionale Lastwarnungen

FrameGuard nimmt serverseitig Stichproben der Tickzeit für Entities, Block-Entities und Chunks. Eine Warnung nennt Dimension und Position, die geschätzte Last in Millisekunden pro Tick und die größte gemessene Ursache. Der Standardgrenzwert beträgt **8 ms pro Tick je Gebiet** mit **8 × 8 Chunks**. Die Angaben sind Stichproben. Vergleiche sie vor Ort, beispielsweise mit einer Maschine im Betrieb und im Stillstand.

Der Teleport-Link in der Warnung ist für OPs verfügbar und führt per `/frameguard load tp <ID>` zum betroffenen Gebiet. Er setzt OP-Stufe 2 voraus. Die Messung und ihre Meldungen sind standardmäßig eingeschaltet. [Einstellungen](Konfiguration#server-einstellungen) `/frameguard load profile` zeigt das zuletzt erfasste Lastprofil des Servers. Mit `/frameguard load profile here` siehst du die Stichprobe am eigenen Standort, gruppiert nach Namensraum und Typ.

## Chunk-Steuerung

| System | Was FrameGuard tut |
| --- | --- |
| Better WorldGen | Misst Chunk-Aktivität und Ticklast, sammelt Daten zu langsamer Generierung und meldet konkurrierende WorldGen-Dateien. Die Quelle einer bestimmten Datei lässt sich in der Config bevorzugen. |
| Scheduler | Passt Laststufen nach bestätigter Belastung oder Erholung an und priorisiert wartende Chunks in Bewegungsrichtung. Für wiederholte Stufenwechsel gilt ein Mindestabstand. |
| Chunk Delivery | Priorisiert fertige Chunks beim Versand nach Spielerposition. Schlägt die Vorbereitung eines Pakets fehl, kann FrameGuard sie für weiter beobachtete Chunks nach kurzer Wartezeit wiederholen. |
| WorldGen-Worker | Für unterstützte Biome und Terrain stehen vier Worker zur Verfügung. `SPLIT` verwendet Spieler- und Hintergrundwarteschlangen mit je zwei bevorzugten Workern. Freie Worker dürfen aushelfen. `SHARED` verwendet eine gemeinsame Warteschlange. `VANILLA` verwendet den vorhandenen Scheduler. |
| Vorgenerierung | Bereitet ein Gebiet vor und speichert den Fortschritt in der Welt. Bei hoher Ticklast wartet der nächste Arbeitsschritt. |
| Automatisches Speicherbudget | Das optionale Budget unter `[better_worldgen.autosave_budget]` verteilt periodische Chunk-Speichervorgänge über mehrere Ticks. |
| Cache für Strukturdekoration | Kann bei kompatibler Weltgenerierung die Vorbereitung für die Dekoration wiederverwenden. Standardmäßig aktiv. |
| Safe Pause | Pausiert geeignete dauerhaft geladene Chunks außerhalb des Spielerschutzbereichs in kritischen Phasen. Standardmäßig aktiv. |
| Temporary Unload | Setzt geeignete aktive Tickets vorübergehend aus und behält ihre gespeicherte Registrierung. Standardmäßig aktiv. Nach einem normalen Stopp bleibt die Einstellung erhalten. Erkennt FrameGuard einen unerwarteten Prozessabbruch, deaktiviert es beim nächsten Start das Entladen. Safe Pause bleibt getrennt verfügbar. |

Der Status kann `NORMAL`, `THROTTLED` oder `CRITICAL` anzeigen. Die Rückkehr eines Spielers in den Schutzbereich, eine neue Ausnahme oder das Abschalten der Entlastung können eine frühere Wiederherstellung auslösen. Erneute automatische Eingriffe beachten die Wartezeit. Schütze wichtige Farmen über den tatsächlichen Besitzer eines Mod-Tickets oder über eine Dimensionsausnahme. Die globale Sichtweite verwaltet der Betreiber weiter selbst. [Zeitprofile](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Konfiguration#zeitprofile) und [Blacklist](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Blacklist)

Das übergeordnete Serverprofil unter `[performance]` bietet `off`, `safe`, `balanced` und `aggressive`. Seine Unterfunktionen besitzen eigene Schalter. TPS-Synchronisierung, Weltwerkzeuge, Better WorldGen und Item-Banns haben eigene Konfigurationsbereiche.

### Chunks vorgenerieren

Mit `/frameguard pregenerate start <radius>` wählst du einen Radius in Chunks um deinen Standort. Mit `/frameguard pregenerate between <x1> <z1> <x2> <z2>` wählst du ein Rechteck anhand von Blockkoordinaten. Unter `/frameguard pregenerate` stehen außerdem `status`, `pause`, `resume` und `cancel` zur Verfügung. Auf Forge 1.20.1 und NeoForge gilt OP-Stufe 3. Die Beta verwendet die allgemeine FrameGuard-Befehlsstufe, standardmäßig ebenfalls 3.

FrameGuard wählt `SPLIT` standardmäßig ab sechs verfügbaren logischen Prozessoren. Bei weniger Prozessoren, einem erkannten alternativen WorldGen-Scheduler oder einem für die Parallelisierung ungeeigneten Generator greift die vorhandene Verarbeitung. [Worker konfigurieren](Konfiguration#server-einstellungen)

## Items, XP und Farmen

### Zusammenführung und Cleanup

- **XP-Orbs** können in einem begrenzten Umkreis zu weniger Entities zusammengeführt werden. Die Summe der Erfahrung bleibt dabei erhalten. Suchradius, Höchstwert und Arbeitsbudget begrenzen die Verarbeitung.
- **Boden-Items** lassen sich bei passendem Typ und passenden Zusatzdaten zusammenführen. Vergrößerte Mengen gelten für Boden-Entities. Spieler-Drops sind standardmäßig 200 Ticks gegen FrameGuard-Merge und Cleanup geschützt. Erkennt FrameGuard Create, setzt es seine Boden-Item-Zusammenführung aus und teilt bereits übergroße Bodenstapel unter Erhalt der Gesamtmenge auf normale Stapel auf.
- **Boden-Item-Cleanup** kann bei mehr als 1.000 ungeschützten Boden-Items eine Warnfrist von standardmäßig 30 Sekunden starten. Sinkt die Anzahl rechtzeitig, wird der Cleanup abgebrochen. Ein Entfernungsmaximum von `0` bedeutet, dass es kein zusätzliches Limit pro Lauf gibt.

### Mob-Stapel

Geeignete erwachsene Mobs desselben Typs werden an derselben Blockposition zusammengefasst. Die Zahl über dem Mob steht für die enthaltenen Exemplare. Ein wirksamer Spielerangriff reduziert den Stapel um ein Exemplar. Das System ist standardmäßig aktiv. Standardmäßig beginnt es ab vier geeigneten Mobs und begrenzt einen Stapel auf 64. `allowed_entity_types` steuert die Typauswahl. Namensräume und einzelne Entity-Typen lassen sich über die [Blacklist](Blacklist) schützen.

### Entity Cramming

- **Entity Cramming** prüft ausgewählte nicht lebende Entities auf derselben Blockposition. Bei erlaubter Entfernung können überschüssige Entities verschwinden. Normale lebende Kreaturen, Spieler und XP-Orbs liegen außerhalb dieses Guards. Der Grenzwert `0` übernimmt `maxEntityCramming`. Steht auch die Vanilla-Regel auf `0`, greift diese Begrenzung nicht.

### Trichter und TNT

- **Trichter** können in inaktiven Phasen seltener prüfen. Inventaränderungen und Redstone können geeignete Trichter wecken. Prüfe modded Inventare und schnelle Sortiermaschinen in einer Testwelt.
- **TNT und Explosionen** können weniger redundante Blockzugriffe und Berechnungen verursachen. Kompatible Explosionsdrops können vor dem Erstellen der Boden-Entities gebündelt werden. Das kann ihre Verteilung ändern. Der ältere Zündungs- und Mengen-Guard greift erst mit der zusätzlichen Freigabe `allow_legacy_ignition_limits`. Die TNT-Rauchreduzierung gehört zur Client-Config.

## Befehle und Rechte

Die allgemeinen Serverbefehle nutzen standardmäßig **OP-Stufe 3**. Stelle sie bei Bedarf über `[commands].permission_level` von `0` bis `4` ein. Warnungssteuerung, Lagerhistorie und Weltwerkzeuge verwenden eigene Rechte. FrameGuard gibt Befehlsantworten im Spiel der ausführenden Person aus und schreibt sie ins Log. Ausdrücklich öffentliche Spielmeldungen wie ein Cleanup-Countdown können weiterhin mehrere Personen erreichen. In der Serverkonsole entfällt der führende Schrägstrich.

| Befehl | Wirkung |
| --- | --- |
| `/frameguard betterworldgen status` | Status der Chunk-Steuerung, Diagnose und Last anzeigen. |
| `/frameguard betterworldgen top` | Gemessene Quellen langsamer Generierung der aktuellen Sitzung anzeigen, sofern Daten vorliegen. |
| `/frameguard item ban` | Das Item in der Haupthand bannen. Bei leerer Haupthand wird die Nebenhand geprüft. |
| `/frameguard item banlist` oder `/frameguard item list` | Gespeicherte Item-IDs anzeigen. |
| `/frameguard item unban <item_id>` | Eine Item-ID freigeben, zum Beispiel `minecraft:bedrock`. |
| `/frameguard authenticity` | Den intern erkannten Signaturstatus der geladenen Datei anzeigen. |

Bei aktivem Item-Ban-System können Exemplare aus Spielerinventaren, Enderkisten, offenen Menüs, vom Mauszeiger und vom Boden entfernt werden. Je nach Einstellung lassen sich auch Aufheben und Benutzung unterbinden. Blacklist-Ausnahmen werden berücksichtigt. Ein Entbannen gibt die Item-ID für die Zukunft frei. Eine Wiederherstellung bereits entfernter Exemplare benötigt eine Sicherung. `/frameguard exportlogs` wird auf dem Client ausgeführt. [Diagnose-Export](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#diagnose-zip-erstellen-und-lesen)

### Warnungen im OP-Chat verwalten

| Befehl für OP-Stufe 3 | Wirkung |
| --- | --- |
| `/frameguard warnings enable` | Alle unterstützten Meldungstypen im OP-Chat aktivieren. |
| `/frameguard warnings disable` | Alle unterstützten Meldungstypen im OP-Chat ausblenden. Die Warnungen bleiben im Server-Log. |
| `/frameguard warnings set <Typ> <true\|false>` | Einen Meldungstyp einschalten oder ausblenden, etwa `worldgen_slow_chunk` oder `regional_load`. Nutze Tab für die verfügbaren Typen. |

WorldGen-Warnungen erscheinen im OP-Chat in einer Zusammenfassung nach Ursache und Anzahl pro Fünf-Minuten-Fenster. Regionale Lastwarnungen haben eine eigene Abklingzeit und einen Teleport-Link.

## Lagerhistorie

Schau einen platzierten Lagerblock an und führe `/frameguard history [seite]` aus. Für eine geladene Position in der aktuellen Dimension nutze `/frameguard history at <x> <y> <z> [seite]`. Erfasst werden unterstützte Spieleraktionen an platzierten Lagern wie Truhen, Doppeltruhen, Fässern und kompatiblen Mod-Lagern. Einträge enthalten Spieler, Zeitpunkt, Richtung, Item und Menge. Trichter- und Maschinentransfers zählen hier nicht als Spieleraktionen. Die Aufzeichnung beginnt mit der aktivierten Funktion und bleibt im Weltordner unter `data/frameguard/container-history/` gespeichert.

Die Server-Config steuert Aufnahme und Zugriff über `[container_history]`. Die Historie ist standardmäßig aktiv. Die Leseberechtigung liegt standardmäßig bei OP-Stufe 3 und ist zwischen 2 und 4 einstellbar.

## Chunk neu generieren oder wiederherstellen

Die Weltwerkzeuge setzen **OP-Stufe 4** und `world_tools.chunk_reset_enabled` voraus. Sichere die Welt vor einem Reset. Spielerbauten und Lagerinhalte im Zielchunk können sich ändern.

1. Fordere eine Vorschau an. `/frameguard chunk reset` wählt den aktuellen Chunk. `/frameguard chunk reset area <radius>` wählt einen Radius um deinen Chunk. `/frameguard chunk reset between <x1> <z1> <x2> <z2>` wählt alle Chunks, die das Rechteck zwischen zwei Blockkoordinaten berührt. Teilweise überdeckte und ungeladene Chunks zählen mit.
2. Prüfe Dimension und Ziel und bestätige mit `/frameguard chunk reset confirm <code>`. Der Code gilt 90 Sekunden. FrameGuard sichert den Zustand und versetzt betroffene Spieler vor dem Austausch in einen sicheren Nachbarchunk. Jeder Chunk hat eine Frist von 60 Sekunden. Der reguläre Ablauf benötigt keinen Serverneustart.
3. `/frameguard chunk cancel` bricht einen laufenden Auftrag regulär ab. Mit `/frameguard chunk cancel force` kannst du den Abbruch erzwingen. `/frameguard chunk reset force` und seine Varianten `area` und `between` können nach Bestätigung einen laufenden Auftrag ersetzen.
4. `/frameguard chunk undo` fordert die Wiederherstellung des zuletzt zurückgesetzten einzelnen Chunks an. Bestätige mit `/frameguard chunk undo confirm <code>`. Halte für größere Aufträge eine eigene Weltsicherung bereit.

`world_tools.chunk_reset_max_chunks = 0` bedeutet, dass die Config keine Höchstzahl vorgibt. Das Ergebnis basiert auf Weltseed, dem aktuell aktiven Generator und seinen Datapacks. Geschützte Maschinenbereiche und andere nicht sicher bearbeitbare Ziele können abgelehnt werden.

## FrameGuard-Schiffe verwalten

Aktiviere für native FrameGuard-Schiffe `world_tools.ship_admin_enabled`. Die Struktur-Engine kann über `structure_engine.enabled` oder eine zugelassene Integrationsmod aktiviert werden. Auf NeoForge kann ein erkanntes Create Aeronautics die Adminbefehle automatisch freigeben. Die Befehle erfassen auch gespeicherte FrameGuard-Schiffe in ungeladenen Gelände-Chunks.

| Aktion | Forge 0.6.6 | NeoForge 0.6.6 | OP-Stufe |
| --- | --- | --- | --- |
| Liste anzeigen | `/frameguard ship list [seite]` | `/frameguard structure list [seite]` | 2 |
| Schiff heranholen | `/frameguard ship bring <uuid>` | `/frameguard structure bring <uuid>` | 3 |
| Löschvorschau anfordern | `/frameguard ship delete <uuid>` | `/frameguard structure delete <uuid>` | 4 |
| Löschung bestätigen | `/frameguard ship delete <uuid> confirm <code>` | `/frameguard structure delete <uuid> confirm <code>` | 4 |

Kopiere die UUID aus der Liste oder nutze nach `bring` und `delete` die **Tab-Vervollständigung**. Zum Heranholen musst du in derselben Dimension sein. Das Schiff muss eigenständig und unbesetzt sein. Der Befehl sucht einen freien, geladenen Platz und unterstützt Schiffe bis zu 128 Blöcken pro Achse. Bei einer Löschung gilt der Code 90 Sekunden und ist an den Operator gebunden. FrameGuard sichert die Schiffsdaten vor dem Löschen. Ein geeignetes unbesetztes Schiff kann auch aus einem Verbund gelöscht werden. Die übrigen Schiffe und deren verbleibende Verbindungen bleiben erhalten.

### Wasserauftrieb

Alle drei aktuellen Ausgaben berechnen Wasserauftrieb für Schiffe, deren Rumpfmaterialien ein positives Verdrängungsvolumen und einen positiven Auftriebsfaktor vorgeben. Eingetauchter Anteil und Dimensionsgravitation bestimmen die Kraft. Ihr Angriffspunkt kann das Schiff drehen. Wasser wird aus bereits geladenen Bereichen berücksichtigt. `[structure_engine.buoyancy]` in der Server-TOML steuert `enabled` und `water_density`. [Materialregeln für Add-ons](API#wasserauftrieb-f%C3%BCr-rumpfmaterialien)

## Create Aeronautics (nur NeoForge)

Auf NeoForge gehört `/frameguard ship` zur separaten Verwaltung einer kompatiblen Aeronautics-/Sable-Installation. `world_tools.ship_commands_auto_with_aeronautics = true` gibt die Befehle bei erkanntem Create Aeronautics automatisch frei. Manuell geht das über `world_tools.aeronautics_enabled = true`. Die Freigabe betrifft die Befehle. Die Physik und Struktur-Engine haben eigene Einstellungen. `list`, `bring`, `delete` und `delete … confirm` verwenden OP-Stufen 2, 3 und 4. UUIDs gespeicherter Schiffe lassen sich per Tab vervollständigen. FrameGuard legt vor Transport oder Löschung eine Sicherung unter `data/frameguard/ship-recovery/` an. Für native Schiffe mit FAB nutze den FrameGuard-Strukturzweig oder die Verwaltung des Adapters. [Modpack-Anleitung für FAB](Modpacks)

## Create: CROWNS 2.2.5 (nur NeoForge)

Erkennt FrameGuard genau Create: CROWNS **2.2.5**, aktiviert es automatisch den Schutz der Tick-Historie im Wärmetauscher. Das Server-Log meldet `CROWNS-Kompatibilität aktiv`. Änderungen an `[compatibility.crowns].auto_fix_heat_exchanger` werden nach einem Neustart übernommen. [Fehlerbehebung](Fehlerbehebung#der-server-st%C3%BCrzt-beim-crowns-w%C3%A4rmetauscher-ab)
