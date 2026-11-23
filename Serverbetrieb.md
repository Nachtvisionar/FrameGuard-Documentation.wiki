# FrameGuard auf Servern

Die serverseitigen Einstellungen liegen in `config/frameguard/frameguard-server.toml`. Der Server liest seine eigene Blacklist aus demselben Ordner. Im Einzelspielerbetrieb übernimmt der integrierte Server diese Rolle.

## Leistung beobachten

- **TPS** ist die Zahl der Server-Ticks pro Sekunde. Minecraft strebt 20 TPS an.
- **MSPT** beschreibt die Bearbeitungsdauer eines Ticks. Bei 20 TPS stehen ungefähr 50 ms pro Tick zur Verfügung. Ein Durchschnitt verdeckt einzelne hohe Spitzen.
- **Chunk-Aktivität** zählt Ladevorgänge und Entladevorgänge. Sie kann durch Erkundung, Teleports, Chunkloader und Serverstart steigen. Das Laden vorhandener Chunks und die erstmalige Generierung kosten unterschiedlich viel.
- **Better WorldGen** kann langsame Chunk- und Strukturgenerierung protokollieren. Der Befehl `top` listet gemessene Quellen der aktuellen Sitzung auf, wenn Daten vorliegen. Ein Lastindikator ist ein Ausgangspunkt für den Vergleich mit Logs und reproduzierbaren Tests.

`[performance]` steuert die angeschlossenen Server-Optimierungen global und bietet `off`, `safe`, `balanced` und `aggressive`. Einzelne Systeme haben zusätzliche Schalter. **Item-Banns und TPS-Synchronisierung haben eigene Hauptschalter.** Das separate Zeitprofil für Chunk-Aktionen steht unter `[better_worldgen.visual_change_cooldown]`.

## Chunk-Steuerung

| Bereich | Aufgabe |
| --- | --- |
| Better-WorldGen-Diagnose | Last, Chunk-Aktivität und langsame Weltgenerierung erfassen |
| Scheduler | Laststufen nach bestätigten Messungen und mit getrennten Schwellen für Belastung und Erholung wechseln |
| Chunk Delivery | Fertige Chunks nach Spielerposition und Priorität zum Versand einplanen. Die Versandreihenfolge kann sich ändern. |
| Safe Pause | Geeignete dauerhaft geladene Chunks in einer kritischen Phase außerhalb des Spielerschutzbereichs vorübergehend pausieren |
| Temporary Unload | Geeignete dauerhaft registrierte Ladetickets vorübergehend aussetzen. Die gespeicherte Registrierung bleibt erhalten. |
| Clientseitiges Upload-Budget | Bereits empfangene Chunk-Geometrie auf dem Client über mehrere Frames hochladen. Die Einstellung liegt in der Client-Config. |

Der Status kann `NORMAL`, `THROTTLED` oder `CRITICAL` anzeigen. Beim Standardprofil verlangen Lastwechsel und wiederholte Chunk-Entlastungsaktionen den konfigurierten Mindestabstand in Ticks und Echtzeit. Das System kann geeignete Tickets sofort wiederherstellen, wenn ein Spieler in den Schutzbereich kommt, eine neue Ausnahme greift oder das Aussetzen deaktiviert wird. Das erneute Eingreifen unterliegt danach wieder der Wartezeit.

`safe_pause` ist standardmäßig aktiv, `temporary_unload` standardmäßig aus. Ein Chunk kann ohne nahe Spieler für die Automation wichtig sein. Schütze die betreffende Dimension oder den Mod-ID-Inhaber eines erkannten Chunkloader-Tickets, wenn die Farm weiterlaufen soll. Die Auswirkungen hängen vom konkreten Ticket und seiner Herkunft ab. [Blacklist](Blacklist)

Forge 1.20.1 verwaltet die Zustellreichweite serverweit. Die persönliche FrameGuard-Sichtweite ändert dort die Clientdarstellung. NeoForge 1.21.1 kann zusätzlich eine persönliche Distanzanforderung berücksichtigen. Die globale Sichtweite wird weiterhin in der Serverkonfiguration festgelegt.

## Items, XP und Farmen

### Zusammenführung und Cleanup

- **XP-Orbs.** FrameGuard kann nahe Erfahrungskugeln zu weniger Entities zusammenführen. Die XP-Gesamtmenge soll erhalten bleiben. Radius, Intervall und Arbeitsbudgets sind konfigurierbar.
- **Boden-Items.** Kompatible Items werden am Boden zusammengeführt, wenn Typ und Zusatzdaten zusammenpassen. Der vergrößerte Stack gilt für die Item-Entity am Boden. Inventare und Container behalten ihre üblichen Stapelgrenzen.
- **Spieler-Drops.** Gerade weggeworfene Gegenstände können vorübergehend vor FrameGuard-Merge und Cleanup geschützt werden. Der Standardwert liegt bei 200 Ticks, bei 20 TPS also etwa zehn Sekunden.
- **Cleanup.** Bei Überschreiten des Limits zählt FrameGuard ungeschützte Boden-Items und kann nach einer Warnfrist Items entfernen. Sinkt die Anzahl während des Countdowns ausreichend, wird der Cleanup abgebrochen. Bei `max_removed_per_cleanup = 0` gilt kein zusätzliches Entfernungslimit pro Lauf.

### Entity Cramming

Der zusätzliche Guard prüft ausgewählte nicht lebende Entities, die auf derselben Blockposition stehen. Wenn `delete_excess_entities` aktiv ist, können überschüssige Entities entfernt werden. Spieler, gewöhnliche lebende Kreaturen und XP-Orbs gehören nicht zu den Zielen. Der Grenzwert `0` übernimmt die Vanilla-Regel `maxEntityCramming`. Ist diese ebenfalls `0`, greift dieser Grenzwert nicht. Trage wichtige Mod-Entities und technische Konstruktionen gezielt in die Blacklist ein.

### Trichter und TNT

Der Trichter-Optimierer kann inaktive Trichter seltener prüfen. Geeignete Inventaränderungen und Redstone können sie wieder wecken. Regelmäßige Kontrollabfragen dienen als Rückfallmechanismus. Teste modded Inventare und schnelle Sortieranlagen separat.

Die TNT-Optimierung kann Blockzugriffe, Kollisionen und Explosionsberechnungen optimieren. Kompatible Explosionsdrops können vor dem Erzeugen der Item-Entities gebündelt werden. Das kann die Verteilung der Boden-Items ändern. Der ältere Zündungs- und Mengen-Guard ist eine getrennte Funktion. Er greift erst, wenn zusätzlich `allow_legacy_ignition_limits = true` gesetzt ist. Für eine unveränderte technische TNT-Kette teste dein Setup mit und ohne den jeweils betroffenen Bereich. Der Client filtert TNT-Rauch über seine eigene Config.

## Befehle und Rechte

Für die Befehle in dieser Tabelle gilt standardmäßig **OP-Stufe 3**. `[commands].permission_level` erlaubt Werte von `0` bis `4`. Lagerhistorie und Weltwerkzeuge haben eigene Rechte. Den Item-Bann-Zweig gibt es nur bei aktivem Item-Ban-System. In der Serverkonsole schreibst du Befehle ohne führenden Schrägstrich.

| Befehl | Verwendung |
| --- | --- |
| `/frameguard betterworldgen status` | Aktuellen Status der Chunk-Steuerung, Diagnose und Last anzeigen |
| `/frameguard betterworldgen top` | Gemessene Quellen langsamer Weltgenerierung der Sitzung anzeigen, sofern Daten vorliegen |
| `/frameguard item ban` | Als Spieler das Item in der Haupthand bannen. Ist sie leer, wird die Nebenhand geprüft. |
| `/frameguard item banlist` oder `/frameguard item list` | Gespeicherte Bannliste anzeigen |
| `/frameguard item unban <item_id>` | Eine konkrete Registry-ID freigeben, beispielsweise `/frameguard item unban minecraft:bedrock` |
| `/frameguard authenticity` | Interne Signaturprüfung der laufenden JAR anzeigen |

Ein Bann kann bereits vorhandene Exemplare je nach Servereinstellungen aus Spielerinventaren, Enderkisten, geöffneten Container-Menüs und vom Boden entfernen. Aufnahme und Verwendung gebannter Items können unterbunden werden. Die Blacklist kann ausgewählte Items vom Bann ausnehmen. Das Entbannen erlaubt künftige Exemplare. Zuvor entfernte Items können aus einer Sicherung wiederhergestellt werden.

`/frameguard exportlogs` ist ein **Clientbefehl**. Für einen dedizierten Server dienen das Server-Log und die Serverbefehle als Diagnosequellen. [Diagnose und Fehlerbehebung](Fehlerbehebung)

## Lagerhistorie

FrameGuard protokolliert unterstützte Spieleraktionen an platzierten Lagerblöcken wie Truhen, Doppeltruhen, Fässern und kompatiblen Mod-Lagern. Ein Eintrag nennt Spieler, Zeitpunkt, Richtung, Gegenstand und Menge. Ein- und Auslagern werden getrennt erfasst. Die Aufzeichnung beginnt mit der aktivierten Funktion. Automatische Trichter- und Maschinentransfers liegen außerhalb der Spielerhistorie.

| Befehl | Verwendung |
| --- | --- |
| `/frameguard history [seite]` | Als Spieler den Lagerblock ansehen und die Einträge seitenweise lesen. |
| `/frameguard history at <x> <y> <z> [seite]` | Aus dem Spiel die Historie einer geladenen Position in der aktuellen Dimension lesen. |

Die Aufzeichnung ist standardmäßig aktiv. Unter `[container_history]` steuern `enabled` und `permission_level` Aufzeichnung und Zugriff. Zum Lesen ist standardmäßig OP-Stufe 3 nötig. Die Historie bleibt über Neustarts hinweg unter `data/frameguard/container-history/` im Weltordner gespeichert.

## Chunk neu generieren oder wiederherstellen

Die Weltwerkzeuge funktionieren auf Forge und NeoForge im laufenden Server. Sie erfordern **OP-Stufe 4**. `world_tools.chunk_reset_enabled` ist standardmäßig aktiv.

1. Stelle dich in den betroffenen Chunk und gib `/frameguard chunk reset` ein. Die Vorschau nennt Ziel und Bestätigungscode. Der Code gilt 90 Sekunden.
2. Kontrolliere das Ziel und führe `/frameguard chunk reset confirm <code>` aus. FrameGuard sichert den bisherigen Zustand, generiert den Chunk mit dem Weltseed und dem aktiven Weltgenerator und setzt betroffene Spieler vor dem Austausch in einen sicheren Nachbarchunk. Spielerbauten und der Inhalt platzierter Lager im Zielchunk können durch die Neugenerierung verloren gehen.
3. Mit `/frameguard chunk undo` erhältst du einen eigenen Code für den zuletzt zurückgesetzten Chunk. Gib `/frameguard chunk undo confirm <code>` ein, um dessen gesicherten Zustand wiederherzustellen. Mit `/frameguard chunk cancel` kannst du eine wartende Vorschau oder eine noch abbrechbare Aktion verwerfen.

## FrameGuard-Schiffe verwalten

Eine Integrationsmod legt fest, wie Spieler Schiffe bauen und steuern. FrameGuard stellt dafür die Physik, die Speicherung, die Darstellung und die Bedienung an Bord bereit. Die Verwaltung erfasst Schiffe, die mit der FrameGuard-Technik angelegt oder von einer Integration erfolgreich importiert wurden. Auch Schiffe in entladenen Gelände-Chunks lassen sich über ihre UUID finden.

Aktiviere `ship_admin_enabled = true` unter `[world_tools]` in der Server-TOML. Die Struktur-Engine muss ebenfalls laufen. Dafür kannst du unter `[structure_engine]` den Wert `enabled = true` setzen oder einer Integrationsmod die automatische Aktivierung erlauben. Mit der Werkseinstellung ist die Verwaltung ausgeschaltet. [Schalter und Freigaben](Konfiguration#schiffe-und-funktionsfreigaben)

| Aktion | Forge 1.20.1 | NeoForge 1.21.1 | OP-Stufe |
| --- | --- | --- | --- |
| Liste mit UUID, zuständiger Mod und Dimension | `/frameguard ship list [Seite]` | `/frameguard structure list [Seite]` | 2 |
| Schiff in die Nähe des Spielers holen | `/frameguard ship bring <UUID>` | `/frameguard structure bring <UUID>` | 3 |
| Vorschau zum Löschen anfordern | `/frameguard ship delete <UUID>` | `/frameguard structure delete <UUID>` | 4 |
| Ausgewähltes Schiff löschen | `/frameguard ship delete <UUID> confirm <Code>` | `/frameguard structure delete <UUID> confirm <Code>` | 4 |

Ein Klick auf die UUID in der Liste kopiert sie. Nach `bring ` oder `delete ` zeigt **Tab** passende UUIDs an. Du kannst zuerst die Anfangszeichen eintippen, um die Auswahl einzugrenzen.

**Heranholen.** Führe den Befehl als Spieler in der Dimension des Schiffs aus. Das Schiff muss unbesetzt und von anderen Schiffen getrennt sein. FrameGuard sucht einen freien, geladenen Zielplatz in deiner Nähe. Das Heranholen unterstützt Außenmaße bis 128 Blöcke je Achse.

**Löschen.** Prüfe UUID und Dimension in der Vorschau. Der Bestätigungsbefehl gilt 90 Sekunden und gehört zum anfordernden Operator. Vor dem Löschen sichert FrameGuard die Schiffsdaten im Weltordner. Ein unbesetztes Schiff kann auch aus einem Verbund entfernt werden. Die anderen Schiffe, ihre Inventare und ihre übrigen Verbindungen bleiben erhalten.

## Create Aeronautics (nur NeoForge)

Die optionale Schiffsverwaltung verwendet die installierte, kompatible Sable-Version. Setze in `config/frameguard/frameguard-server.toml` unter `[world_tools]` den Wert `aeronautics_enabled = true` und starte den Server neu. Standardmäßig ist die Integration ausgeschaltet.

| Befehl | OP-Stufe | Wirkung |
| --- | --- | --- |
| `/frameguard ship list [seite]` | 2 | Geladene und gespeicherte Schiffe mit Name, UUID, Dimension und Ladestatus anzeigen. |
| `/frameguard ship bring <uuid>` | 3 | Ein geeignetes Schiff zu einem Spieler in der gleichen Dimension holen. Führe den Befehl als Spieler aus. |
| `/frameguard ship delete <uuid>` | 4 | Schiff auswählen und Bestätigungscode anfordern. |
| `/frameguard ship delete <uuid> confirm <code>` | 4 | Das angegebene Schiff nach Prüfung und Sicherung löschen. Der Code gilt 90 Sekunden. |

Nach `bring ` oder `delete ` ergänzt **Tab** die UUID. Auch für gespeicherte Schiffe kannst du die ersten Zeichen eingeben und einen Treffer übernehmen. Zum Heranholen muss das Schiff unbesetzt und eigenständig sein. Beim Löschen kann ein unbesetztes Schiff gezielt aus einer verbundenen Gruppe entfernt werden. Die übrigen Schiffe bleiben erhalten. FrameGuard prüft das ausgewählte Schiff beim Bestätigen erneut und legt vor Transport oder Löschung eine NBT-Sicherung unter `data/frameguard/ship-recovery/` im Weltordner an.

[Zur Startseite](Home)
