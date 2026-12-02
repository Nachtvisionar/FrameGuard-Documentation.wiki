# FrameGuard auf Servern

FrameGuard liest die Server-TOML und die Blacklist aus `config/frameguard/` der Serverinstallation. Beim selbst gehosteten Einzelspieler oder LAN-Spiel übernimmt der integrierte Server diese Rolle. Ein dedizierter NeoForge-Server verwendet die offizielle signierte JAR. Er läuft ohne CurseForge-Clientprofil. [Installation und Startprüfung](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#herkunft-eines-offiziellen-builds-pr%C3%BCfen)

## Leistung beobachten

Vergleiche bei Serverrucklern TPS, durchschnittliche Tickdauer in Millisekunden (MSPT) und einzelne Spitzen. Bei 20 TPS hat der Server ungefähr 50 ms pro Tick. Eine erhöhte Chunk-Aktivität kann von neuen Weltbereichen, Teleports, Elytra, Maschinen, Chunkloadern oder dem Serverstart kommen. Das Laden vorhandener Chunks und die erstmalige Weltgenerierung verursachen unterschiedliche Last.

## Chunk-Steuerung

| System | Was FrameGuard tut |
| --- | --- |
| Better WorldGen | Misst Chunk-Aktivität und Ticklast, protokolliert Auffälligkeiten und sammelt gegebenenfalls Werte zu langsamer Generierung. |
| Scheduler | Wechselt nach bestätigter Belastung oder Erholung zwischen Laststufen. Für wiederholte Wechsel gilt ein Mindestabstand. |
| Chunk Delivery | Priorisiert fertige Chunks beim Versand nach Spielerposition. Die Versandreihenfolge kann sich ändern. |
| Safe Pause | Pausiert geeignete dauerhaft geladene Chunks außerhalb des Spielerschutzbereichs in kritischen Phasen. Standardmäßig aktiv. |
| Temporary Unload | Setzt geeignete aktive Tickets vorübergehend aus. Deren gespeicherte Registrierung bleibt erhalten. Standardmäßig aus. |

Der Status kann `NORMAL`, `THROTTLED` oder `CRITICAL` anzeigen. Die Rückkehr eines Spielers in den Schutzbereich, eine neue Ausnahme oder das Abschalten der Entlastung können eine frühere Wiederherstellung auslösen. Erneute automatische Eingriffe beachten die Wartezeit. Schütze wichtige Farmen über den tatsächlichen Besitzer eines Mod-Tickets oder über eine Dimensionsausnahme. Die globale Sichtweite verwaltet der Betreiber weiter selbst. [Zeitprofile](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Konfiguration#zeitprofile) und [Blacklist](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Blacklist)

Das übergeordnete Serverprofil unter `[performance]` bietet `off`, `safe`, `balanced` und `aggressive`. Seine Unterfunktionen besitzen eigene Schalter. TPS-Synchronisierung, Weltwerkzeuge, Better WorldGen und Item-Banns haben eigene Konfigurationsbereiche.

## Items, XP und Farmen

### Zusammenführung und Cleanup

- **XP-Orbs** können in einem begrenzten Umkreis zu weniger Entities zusammengeführt werden. Die Summe der Erfahrung bleibt dabei erhalten. Suchradius, Höchstwert und Arbeitsbudget begrenzen die Verarbeitung.
- **Boden-Items** lassen sich bei passendem Itemtyp und passenden Zusatzdaten zusammenführen. Größere Mengen gelten nur für die Boden-Entity. Normale Inventar- und Containergrenzen bleiben erhalten. Spieler-Drops sind standardmäßig 200 Ticks gegen FrameGuard-Merge und Cleanup geschützt.
- **Boden-Item-Cleanup** kann bei mehr als 1.000 ungeschützten Boden-Items eine Warnfrist von standardmäßig 30 Sekunden starten. Sinkt die Anzahl rechtzeitig, wird der Cleanup abgebrochen. Ein Entfernungsmaximum von `0` bedeutet, dass es kein zusätzliches Limit pro Lauf gibt.

### Entity Cramming

- **Entity Cramming** prüft ausgewählte nicht lebende Entities auf derselben Blockposition. Bei erlaubter Entfernung können überschüssige Entities verschwinden. Normale lebende Kreaturen, Spieler und XP-Orbs liegen außerhalb dieses Guards. Der Grenzwert `0` übernimmt `maxEntityCramming`. Steht auch die Vanilla-Regel auf `0`, greift diese Begrenzung nicht.

### Trichter und TNT

- **Trichter** können in inaktiven Phasen seltener prüfen. Inventaränderungen und Redstone können geeignete Trichter wecken. Prüfe modded Inventare und schnelle Sortiermaschinen in einer Testwelt.
- **TNT und Explosionen** können weniger redundante Blockzugriffe und Berechnungen verursachen. Kompatible Explosionsdrops können vor dem Erstellen der Boden-Entities gebündelt werden. Das kann ihre Verteilung ändern. Der ältere Zündungs- und Mengen-Guard greift erst mit der zusätzlichen Freigabe `allow_legacy_ignition_limits`. Die TNT-Rauchreduzierung gehört zur Client-Config.

## Befehle und Rechte

Die folgenden allgemeinen Serverbefehle nutzen standardmäßig **OP-Stufe 3**. Stelle sie bei Bedarf über `[commands].permission_level` von `0` bis `4` ein. Lagerhistorie und Weltwerkzeuge haben eigene Rechte. In einer Serverkonsole entfällt der führende Schrägstrich. Befehle, die einen Spieler, seine Hand oder den Standort benötigen, führst du im Spiel aus.

| Befehl | Wirkung |
| --- | --- |
| `/frameguard betterworldgen status` | Status der Chunk-Steuerung, Diagnose und Last anzeigen. |
| `/frameguard betterworldgen top` | Gemessene Quellen langsamer Generierung der aktuellen Sitzung anzeigen, sofern Daten vorliegen. |
| `/frameguard item ban` | Das Item in der Haupthand bannen. Bei leerer Haupthand wird die Nebenhand geprüft. |
| `/frameguard item banlist` oder `/frameguard item list` | Gespeicherte Item-IDs anzeigen. |
| `/frameguard item unban <item_id>` | Eine Item-ID freigeben, zum Beispiel `minecraft:bedrock`. |
| `/frameguard authenticity` | Den intern erkannten Signaturstatus der geladenen Datei anzeigen. |

Bei aktivem Item-Ban-System können Exemplare aus Spielerinventaren, Enderkisten, offenen Menüs, vom Mauszeiger und vom Boden entfernt werden. Je nach Einstellung lassen sich auch Aufheben und Benutzung unterbinden. Blacklist-Ausnahmen werden berücksichtigt. Ein Entbannen gibt die Item-ID für die Zukunft frei. Eine Wiederherstellung bereits entfernter Exemplare benötigt eine Sicherung. `/frameguard exportlogs` wird auf dem Client ausgeführt. [Diagnose-Export](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#diagnose-zip-erstellen-und-lesen)

## Lagerhistorie

Schau einen platzierten Lagerblock an und führe `/frameguard history [seite]` aus. Für eine geladene Position in der aktuellen Dimension nutze `/frameguard history at <x> <y> <z> [seite]`. Erfasst werden unterstützte Spieleraktionen an platzierten Lagern wie Truhen, Doppeltruhen, Fässern und kompatiblen Mod-Lagern. Einträge enthalten Spieler, Zeitpunkt, Richtung, Item und Menge. Trichter- und Maschinentransfers zählen hier nicht als Spieleraktionen. Die Aufzeichnung beginnt mit der aktivierten Funktion und bleibt im Weltordner unter `data/frameguard/container-history/` gespeichert.

Die Server-Config steuert Aufnahme und Zugriff über `[container_history]`. Die Historie ist standardmäßig aktiv. Die Leseberechtigung liegt standardmäßig bei OP-Stufe 3 und ist zwischen 2 und 4 einstellbar.

## Chunk neu generieren oder wiederherstellen

Die Weltwerkzeuge setzen **OP-Stufe 4** und `world_tools.chunk_reset_enabled` voraus. Sichere die Welt vor einem Reset. Spielerbauten und Lagerinhalte im Zielchunk können sich ändern.

1. Stelle dich in den gewünschten Chunk und fordere mit `/frameguard chunk reset` eine Vorschau an. Prüfe Dimension und Ziel. Der Bestätigungscode gilt 90 Sekunden.
2. Führe `/frameguard chunk reset confirm <code>` aus. FrameGuard sichert den Zustand, bereitet die Neugenerierung mit Weltseed und aktivem Weltgenerator vor und versetzt betroffene Spieler vor dem Austausch in einen sicheren Nachbarchunk. Der reguläre Ablauf benötigt keinen Serverneustart.
3. `/frameguard chunk undo` bereitet eine Wiederherstellung des zuletzt zurückgesetzten Chunks vor. Führe danach `/frameguard chunk undo confirm <code>` mit dem neuen Code aus. `/frameguard chunk cancel` beendet eine noch abbrechbare Aktion.

Der Weltgenerator und seine aktuelle Mod- oder Datapack-Konfiguration bestimmen das Ergebnis. Wurde der Generator seit der Entstehung des Chunks verändert, kann der neue Zustand vom frühen Weltzustand abweichen. Geschützte Maschinenbereiche und andere nicht sicher bearbeitbare Ziele können abgelehnt werden.

## FrameGuard-Schiffe verwalten

Die Verwaltung ist standardmäßig aus. Aktiviere `world_tools.ship_admin_enabled` und die Struktur-Engine. Die Engine kann manuell durch `structure_engine.enabled` oder über eine zugelassene Integrationsmod aktiviert werden. Die Befehle erfassen auch gespeicherte FrameGuard-Schiffe in entladenen Gelände-Chunks.

| Aktion | Forge 0.6.1 | NeoForge 0.6.3 | OP-Stufe |
| --- | --- | --- | --- |
| Liste anzeigen | `/frameguard ship list [seite]` | `/frameguard structure list [seite]` | 2 |
| Schiff heranholen | `/frameguard ship bring <uuid>` | `/frameguard structure bring <uuid>` | 3 |
| Löschvorschau anfordern | `/frameguard ship delete <uuid>` | `/frameguard structure delete <uuid>` | 4 |
| Löschung bestätigen | `/frameguard ship delete <uuid> confirm <code>` | `/frameguard structure delete <uuid> confirm <code>` | 4 |

Kopiere die UUID aus der Liste oder nutze nach `bring` und `delete` die **Tab-Vervollständigung**. Zum Heranholen musst du in derselben Dimension sein. Das Schiff muss eigenständig und unbesetzt sein. Der Befehl sucht einen freien, geladenen Platz und unterstützt Schiffe bis zu 128 Blöcken pro Achse. Bei einer Löschung gilt der Code 90 Sekunden und ist an den Operator gebunden. FrameGuard sichert die Schiffsdaten vor dem Löschen. Ein geeignetes unbesetztes Schiff kann auch aus einem Verbund gelöscht werden. Die übrigen Schiffe und deren verbleibende Verbindungen bleiben erhalten.

## Create Aeronautics (nur NeoForge)

Auf NeoForge gehört `/frameguard ship` zur separaten Verwaltung einer kompatiblen Aeronautics-/Sable-Installation. Dafür stellst du unter `[world_tools]` `aeronautics_enabled = true` ein und startest den Server neu. Der Zweig bietet `list`, `bring`, `delete` und `delete … confirm` mit OP-Stufen 2, 3 und 4. UUIDs gespeicherter Schiffe lassen sich per Tab vervollständigen. FrameGuard legt vor einem Transport oder einer Löschung eine Sicherung unter `data/frameguard/ship-recovery/` an. Für Schiffe, die über FrameGuard und FAB betrieben werden, verwende den passenden FrameGuard-Strukturzweig oder die Verwaltung des Adapters. [Modpack-Anleitung für FAB](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Modpacks)
