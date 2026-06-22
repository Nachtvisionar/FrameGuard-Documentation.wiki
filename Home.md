# FrameGuard Wiki

## Übersicht

**FrameGuard** ist eine konfigurierbare Performance-, Schutz- und Diagnose-Mod für Minecraft.

Die Mod richtet sich vor allem an:

* Server mit vielen Spielern
* große Modpacks
* technische Server
* Survival-/Citybuild-/OneBlock-/Farmserver
* Spieler, die bessere FPS-, Ping-, TPS- und Performance-Informationen sehen möchten

FrameGuard kombiniert Client-Funktionen, Server-Funktionen und Diagnosewerkzeuge. Welche Funktionen verfügbar sind, kann je nach Minecraft-Version, Modloader und FrameGuard-Version leicht unterschiedlich sein.

## Unterstützte Modloader

FrameGuard kann je nach Version für unterschiedliche Modloader verfügbar sein:

* Forge
* NeoForge

Achte beim Download immer darauf, die richtige Datei für deine Minecraft-Version und deinen Modloader zu verwenden.

Beispiel:

* Forge-Versionen sind nur für Forge gedacht.
* NeoForge-Versionen sind nur für NeoForge gedacht.
* Eine Datei für Minecraft 1.20.1 funktioniert normalerweise nicht automatisch auf Minecraft 1.21.1.

## Installation

### Client

Lege die FrameGuard-`.jar` in den `mods`-Ordner deines Minecraft-Clients.

FrameGuard kann auf dem Client unter anderem für HUD-, FPS-, Anzeige- und Diagnosefunktionen verwendet werden.

### Server

Lege die FrameGuard-`.jar` in den `mods`-Ordner deines Servers.

Serverseitig kann FrameGuard je nach Version Funktionen für Performance, Entity-Kontrolle, Item-Cleanup, TNT-Schutz, Item-Bans, TPS-Synchronisierung und Diagnose bereitstellen.

### Client und Server zusammen

Für den vollen Funktionsumfang wird empfohlen, FrameGuard sowohl auf dem Server als auch auf dem Client zu installieren.

Einige Funktionen laufen nur clientseitig, andere nur serverseitig.

## Config-Dateien

FrameGuard erzeugt seine Config-Dateien automatisch beim ersten Start.

Typische Speicherorte:

```text
config/frameguard/frameguard-client.toml
config/frameguard/frameguard-server.toml
```

Die genauen Dateien können je nach Version leicht abweichen.

### Empfehlung beim Update

Wenn du von einer älteren FrameGuard-Version aktualisierst und sich die Config-Struktur geändert hat, solltest du die alten Config-Dateien sichern und anschließend löschen.

FrameGuard erzeugt beim nächsten Start neue saubere Config-Dateien.

Empfohlenes Vorgehen:

```text
1. Server/Client stoppen
2. Alte Config-Dateien sichern
3. Alte FrameGuard-Config löschen
4. Neue FrameGuard-Version starten
5. Neue Config prüfen und anpassen
```

## Client-Funktionen

Die Client-Funktionen helfen Spielern dabei, Performance-Probleme besser zu erkennen und die Anzeige anzupassen.

Je nach Version können folgende Funktionen vorhanden sein:

### Performance-HUD

Das FrameGuard-HUD kann Werte wie FPS, Framezeit, Ping, TPS und weitere Performance-Daten anzeigen.

Mögliche HUD-Modi:

* Normal
* Erweitert
* Debug

Je nach Version können Tastenbelegungen vorhanden sein, um das HUD ein- oder umzuschalten.

### FPS-Kontrolle

FrameGuard kann FPS-Limits für bestimmte Situationen bereitstellen, zum Beispiel:

* im Menü
* im Hintergrund
* während normalem Gameplay

Ziel ist es, unnötige Last zu reduzieren, ohne die normale Spielbarkeit zu verschlechtern.

### Debug-HUD

Das Debug-HUD kann zusätzliche technische Werte anzeigen.

Je nach Version können dazu gehören:

* RAM-Nutzung
* CPU-Nutzung
* GPU-Status oder N/A, wenn kein zuverlässiger Wert verfügbar ist

FrameGuard sollte keine irreführenden Werte anzeigen. Wenn bestimmte Daten nicht zuverlässig verfügbar sind, können sie als `N/A` angezeigt werden.

### Entity Render Guard

Der Entity Render Guard kann die clientseitige Darstellung sehr vieler Entities begrenzen.

Das kann helfen, FPS-Einbrüche zu reduzieren, wenn sich sehr viele Entities in der Nähe befinden.

Wichtige Schutzregeln können sein:

* Spieler werden nicht ausgeblendet.
* benannte Entities können geschützt werden.
* Bosse können geschützt werden.
* gezähmte Entities können geschützt werden.
* nahe Entities können immer sichtbar bleiben.

## Server-Funktionen

Die Server-Funktionen sind dafür gedacht, Lag-Spitzen zu reduzieren, Server stabiler zu halten und Admins bessere Kontrolle zu geben.

Welche Funktionen vorhanden sind, hängt von der jeweiligen FrameGuard-Version ab.

### XP-Orb-Optimierung

FrameGuard kann XP-Orbs aggressiver zusammenführen.

Wichtig:

* Die Menge an erzeugter XP wird dadurch nicht verändert.
* Farmen erzeugen nicht weniger XP.
* Es werden nur vorhandene XP-Orbs effizienter zusammengelegt.

Ziel ist es, die Entity-Anzahl zu reduzieren.

### Dropped-Item-Optimierung

FrameGuard kann gedroppte Items auf dem Boden besser zusammenführen.

Wichtig:

* Inventar-Stackgrößen werden nicht verändert.
* Kisten-Stackgrößen werden nicht verändert.
* Die Änderung betrifft nur Item-Entities auf dem Boden.
* Kürzlich von Spielern gedroppte Items können geschützt werden.

### Dropped-Item-Cleanup

FrameGuard kann zu viele ungeschützte Boden-Items entfernen.

Je nach Version können vorher Chat-Warnungen erscheinen, zum Beispiel als Countdown.

Typisches Ziel:

* Lag durch große Mengen an Items reduzieren
* Farm- oder Explosions-Spam entschärfen
* kürzlich gedroppte Spieler-Items schützen

### TNT Guard

Der TNT Guard kann verhindern, dass extrem viele TNT-Entities gleichzeitig aktiv ticken.

Mögliche Funktionen:

* aktive TNT-Menge begrenzen
* überschüssiges TNT warten lassen
* TNT-Explosionen kontrollierter abarbeiten
* TNT-Kettenreaktionen abmildern

Das Ziel ist nicht, TNT komplett zu verbieten, sondern extreme Lag-Spitzen zu reduzieren.

### Entity Cramming Guard

FrameGuard kann zusätzliche Schutzmechanismen gegen zu viele Entities an einer Stelle bereitstellen.

Je nach Config können bestimmte Entity-Typen ignoriert oder geschützt werden.

### Item Ban System

Das Item-Ban-System erlaubt Server-Admins, bestimmte Items zu verbieten.

Je nach Version können gebannte Items entfernt werden aus:

* Spielerinventaren
* gedroppten Items in der Welt

Das ist nützlich für:

* fehlerhafte Mod-Items
* verbotene Admin-/Creative-Items
* Items, die Servercrashes oder Exploits verursachen
* Items, die nicht in ein bestimmtes Serverkonzept passen

## Better-WorldGen-Diagnosen

Neuere FrameGuard-Versionen können Better-WorldGen-Diagnosen enthalten.

Diese Funktionen helfen Server-Admins, auffällige Weltgenerierungs- oder Chunk-Aktivität zu erkennen.

FrameGuard kann je nach Version unter anderem melden:

* hohe Chunk-Load-Aktivität
* hohe Chunk-Unload-Aktivität
* starke Chunk-Aktivität pro Sekunde
* betroffene Dimensionen
* hohe Server-/World-Last

Wichtig:

FrameGuard verändert durch diese Diagnosefunktionen keine Weltgenerierung.

Das bedeutet:

* keine Chunks werden gelöscht
* keine Strukturen werden blockiert
* kein Terrain wird verändert
* keine Dimension wird verändert
* keine Weltgenerierung wird ersetzt

Die Funktion dient nur zur Analyse und Diagnose.

## Befehle

Je nach Version können verschiedene FrameGuard-Befehle verfügbar sein.

Typische Befehle können sein:

```text
/frameguard item ban
/frameguard item banlist
/frameguard item list
/frameguard item unban <item>
/frameguard betterworldgen status
```

Die verfügbaren Befehle können sich je nach Mod-Version unterscheiden.

### Berechtigungen

Serverbefehle benötigen in der Regel OP-Rechte oder eine bestimmte Permission-Stufe.

Die benötigte Permission-Stufe kann je nach Version in der Server-Config einstellbar sein.

## Wichtige Config-Bereiche

Je nach Version können die Config-Dateien unterschiedliche Bereiche enthalten.

Typische Client-Bereiche:

```toml
[hud_thresholds]
[hud_state]
[hud]
[fps_control]
[performance.client]
[performance.client.entity_render_guard]
[debug_hud]
[hud_visible]
[network_thresholds]
[session]
[network]
[crash_export]
[log_export]
```

Typische Server-Bereiche:

```toml
[server]
[tps_sync]
[commands]
[performance]
[performance.server.entity_cramming_guard]
[performance.server.xp_orb_merge]
[performance.server.ground_item_merge]
[performance.server.ground_item_cleanup]
[performance.server.tnt_guard]
[item_ban]
[better_worldgen]
[better_worldgen.diagnostics]
[better_worldgen.chunk_save_optimizer]
[better_worldgen.structure_spacing_guard]
```

Nicht jede Version enthält zwingend alle Bereiche.

## Empfohlene Nutzung für Server

Für größere Server oder Modpacks empfiehlt sich ein vorsichtiger Start.

Empfohlene Vorgehensweise:

```text
1. FrameGuard installieren
2. Server einmal starten
3. Config erzeugen lassen
4. Config prüfen
5. Nur benötigte Funktionen aktivieren
6. Werte vorsichtig anpassen
7. Server unter realer Last beobachten
```

Für große Modpacks sollten aggressive Werte langsam getestet werden.

## Kompatibilität

FrameGuard ist so ausgelegt, möglichst kompatibel mit anderen Mods zu bleiben.

Trotzdem können Konflikte entstehen, wenn mehrere Mods ähnliche Bereiche verändern, zum Beispiel:

* Entity-Verhalten
* Rendering
* FPS-Limits
* TNT-Verhalten
* Item-Cleanup
* Weltgenerierungsdiagnosen
* Server-Tick-Events

Wenn Probleme auftreten, sollten einzelne FrameGuard-Funktionen testweise deaktiviert werden.

## Fehlerbehebung

### Minecraft startet nicht

Prüfe zuerst:

* richtige Minecraft-Version
* richtiger Modloader
* richtige FrameGuard-Datei
* richtige Java-Version
* keine Forge-Datei in NeoForge
* keine NeoForge-Datei in Forge

### Config sieht falsch aus

Wenn Config-Bereiche doppelt oder falsch verschachtelt aussehen, lösche die alte FrameGuard-Config und lasse sie neu generieren.

Beispiel:

```text
config/frameguard/frameguard-client.toml
config/frameguard/frameguard-server.toml
```

Vorher am besten ein Backup erstellen.

### Server laggt weiterhin

FrameGuard kann helfen, typische Lag-Quellen zu reduzieren oder sichtbar zu machen. Die Mod ersetzt aber keine vollständige Serveranalyse.

Prüfe zusätzlich:

* zu viele Entities
* zu viele Hopper
* zu viele Chunkloader
* aggressive Farmen
* fehlerhafte Mods
* zu wenig RAM
* schlechte JVM-Flags
* zu hohe Sichtweite
* stark belastete Dimensionen

### Better-WorldGen meldet hohe Chunk-Aktivität

Das bedeutet nicht automatisch, dass FrameGuard ein Problem verursacht.

Es bedeutet nur, dass viele Chunks geladen oder entladen wurden.

Mögliche Ursachen:

* Spieler erkunden neue Weltbereiche
* Teleports
* Chunkloader
* Weltgenerierung
* Mod-Strukturen
* Dimensionen mit hoher Aktivität
* Serverstart oder Weltladephase

## Update-Hinweise

Beim Update auf eine neue FrameGuard-Version gilt:

```text
1. Changelog lesen
2. Server/Client stoppen
3. Config sichern
4. Mod-Datei ersetzen
5. Bei Config-Änderungen alte Config neu generieren lassen
6. Server/Client starten
7. Logs prüfen
8. Werte bei Bedarf anpassen
```

## Hinweise für Modpacks

FrameGuard kann in Modpacks verwendet werden, solange die Lizenzbedingungen der jeweiligen Version eingehalten werden.

Für Modpacks ist besonders wichtig:

* passende Datei für Modloader und Minecraft-Version verwenden
* Config bewusst vorkonfigurieren
* aggressive Cleanup- oder Schutzwerte vorher testen
* Changelog bei Updates beachten
* Server- und Client-Konfiguration getrennt prüfen

## Zusammenfassung

FrameGuard ist eine flexible Mod für Performance, Schutz und Diagnose.

Die Mod kann helfen, typische Server- und Client-Probleme sichtbarer zu machen und bestimmte Lag-Quellen zu reduzieren.

FrameGuard ist besonders nützlich für:

* große Modpacks
* öffentliche Server
* Survival-Server
* technische Server
* Server mit vielen Entities
* Server mit vielen Items
* Server mit TNT- oder Farmlast
* Admins, die bessere Diagnosemöglichkeiten brauchen


Links

CurseForge Projektseite:

[https://www.curseforge.com/minecraft/mc-mods/frameguard](https://www.curseforge.com/minecraft/mc-mods/frameguard?utm_source=chatgpt.com)

Discord Server:

https://discord.gg/hH7mPYR9vG