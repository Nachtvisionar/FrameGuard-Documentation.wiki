# FrameGuard 0.6.7-beta.1 für Forge 1.16.5

Diese Seite gilt für die Beta zu **Minecraft 1.16.5** mit **Forge ab 36.2.42** und **Java 8**. FrameGuard läuft eigenständig und bietet getrennte Client- und Serverfunktionen. Server-TPS im HUD und Schiffsblockvorschauen setzen die passende FrameGuard-Funktion auf beiden Seiten voraus. Der Client braucht ein erkanntes CurseForge-Profil. Der dedizierte Server kann sein eigenes Verzeichnis verwenden. [Offizielle Dateien auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

## Installation und Konfiguration

Lege `frameguard-0.6.7-beta.1-forge-1.16.5.jar` in den `mods`-Ordner des 1.16.5-Profils oder deines dedizierten Servers. FrameGuard erzeugt unter `config/frameguard/` die zur Installation passenden Dateien. Sichere ein vorhandenes Profil und die Welt vor einem Wechsel auf die Beta.

| Datei | Einstellungen |
| --- | --- |
| `frameguard-client.toml` | HUD, Verdeckungsprüfung, Sichtweite, Renderbudgets, statische Lagerdarstellung, Shaderpacks, Chatfilter und Diagnoseexport |
| `frameguard-server.toml` | Serverdiagnosen, Mob- und Item-Systeme, TNT, Item-Banns, Chunk-Reset, Vorgenerierung, Schiffsphysik und Beitrittsregeln |
| `frameguard-blacklist.toml` | Ausnahmen für Entity- und Itemtypen, Dimensionen und Diagnosepfade sowie Freigaben für API-Einträge |

Öffne **Mods → FrameGuard → Konfigurieren**, um die lokale Datei auszuwählen. Servereinstellungen in diesem Menü gelten für die eigene Installation. Der Betreiber eines entfernten dedizierten Servers verwaltet dessen Dateien.

## Serverbeitritt

Ein Server mit `0.6.7-beta.1` verlangt bei installiertem FrameGuard eine offiziell signierte passende Ausgabe ab `0.6.6-beta.1`. Die Mindestversion ist fest. Clients ohne FrameGuard dürfen standardmäßig beitreten. In `config/frameguard/frameguard-server.toml` unter `[network]` verlangt `require_frameguard_client = true` die Installation für alle Spieler. `/frameguard version` und `/frameguard version <Spieler>` zeigen die geprüften Versionsinformationen. Neu stehen `/version` und `/Version` jeweils mit optionalem Spielernamen zur Verfügung, sofern die Befehlsnamen frei sind. [Beitrittsregeln](Serverbetrieb#mehrspieler-und-zugang)

## Für Spieler

- **F9** schaltet das HUD um. **F10** wechselt zwischen Normal, Advanced und Debug. **Alt+F9** setzt die laufende Messung zurück. Das HUD zeigt FPS, Framezeiten, Ping und verfügbare Server-TPS. In den erweiterten Modi sind zusätzliche Framezeit- sowie RAM- und CPU-Werte verfügbar.
- `performance.client.adaptive_view_distance.enabled` steuert die adaptive Sichtweite. Standardmäßig sinkt sie unter **45 FPS** und steigt ab **55 FPS**. Die Schwelle muss 40 aktive Ticks lang erfüllt sein, und zwischen Änderungen liegen mindestens **2.000 aktive Ticks**.
- `performance.client.occlusion_culling.enabled` ist standardmäßig aus. Der davon getrennte Entity Render Guard ist aktiv und kann die Darstellung in dichten Ansammlungen begrenzen.
- `display.borderless_window` aktiviert das rahmenlose Fenster. Schalte dafür den Minecraft-Vollbildmodus aus. `session.quiet_join_chat` filtert System-Chatmeldungen in der ersten Sekunde nach dem Beitritt. Spielerchat bleibt sichtbar.
- `/frameguard exportlogs` erzeugt ein lokales Diagnosepaket im Spielordner unter `frameguard-exports/`. Prüfe den Inhalt vor dem Weitergeben.

### Truhen, Chunk-Rendering und Shaderpacks

Vom 24. bis 26. Dezember übernimmt der Vanilla-Renderer bei normalen Truhen und Redstone-Truhen die Weihnachtsdarstellung. Die Endertruhe behält ihren verfügbaren statischen Renderpfad.

- Normale Truhen, Redstone-Truhen, Doppeltruhen und Endertruhen behalten beim Öffnen und Schließen die platzierte Richtung. Statische Truhenmodelle und wiederverwendbare Itemrahmen-Geometrie sparen Renderarbeit.
- Die drei Standardwerte für Chunk-Rendering sind `sync_rebuild_budget_ms = 1.5`, `frame_spike_threshold_ms = 42.0` und `share_upload_budget_across_frame = true`. Du findest sie unter `[performance.client.chunk_render_scheduler]`. [Einstellungen](Konfiguration#chunk-rendering-und-framezeit)
- Lege das Shaderpack als ZIP oder Ordner in `shaderpacks` und wähle es in den Video-Einstellungen unter **Shaderpacks …**. Der experimentelle Renderer ist standardmäßig aus und unterstützt Legacy-GLSL mit `final` und optionalen `composite`-Durchläufen. Complementary Unbound benötigt eine neuere Shader-Pipeline.

## Für Server und Modpacks

Die Beta führt passende XP-Orbs und Boden-Items zusammen. Spieler-Drops können vorübergehend geschützt werden. Bei erkanntem Create pausiert FrameGuards Boden-Item-Zusammenführung. Dazu kommen Cleanup, Item-Banns, die TNT-Bremse bei Überlast und der optionale Cramming-Schutz für leere Rüstungsständer.

Mob-Stapel unterstützen ausgewählte Vanilla-Monster an derselben Blockposition, darunter Witherskelette, normale Skelette und Spinnen. Ein wirksamer Spielerangriff entfernt ein Exemplar. Chunk-Aktivität und Tickzeit erscheinen in der WorldGen-Diagnose. Die Beta bündelt deren Meldungen für OPs.

| Befehl | Wirkung |
| --- | --- |
| `/frameguard build` | Laufende FrameGuard-Ausgabe anzeigen. |
| `/frameguard version` und `/frameguard version <Spieler>` | Die verifizierte Server- oder Spielerversion anzeigen. Alternativ `/version` und `/Version`. |
| `/frameguard status` | Status der Serverfunktionen anzeigen. |
| `/frameguard betterworldgen status` | Status der Chunk- und Tickdiagnose einschließlich Worker-Informationen. |
| `/frameguard blueprint status` | Betriebszustand und vorhandene, geschriebene oder verwendete WorldGen-Baupläne anzeigen. |
| `/frameguard blueprint prepare <chunkX> <chunkZ> <radius>` | Vorausplanung eines Gebiets anhand von Chunk-Koordinaten anstoßen (Radius 0–5). |
| `/frameguard betterworldgen timings start`, `report`, `stop` | Eine Messung der Generierungsphasen starten, auslesen und beenden. |
| `/frameguard load profile` und `/frameguard load profile here` | Gemessene Tick-Ursachen serverweit oder am eigenen Standort anzeigen. |
| `/frameguard pregenerate start <radius>` oder `/frameguard pregenerate between <x1> <z1> <x2> <z2>` | Chunks im Radius oder im Rechteck vorgenerieren. `status`, `pause`, `resume` und `cancel` verwalten den Auftrag. |
| `/frameguard history [seite]` oder `/frameguard history at <x> <y> <z> [seite]` | Spielerbewegungen in einem angesehenen oder geladenen Lager nachschlagen. |
| `/frameguard chunk reset` oder `/frameguard chunk reset between <x1> <z1> <x2> <z2>` | Chunk-Reset als Vorschau vorbereiten. `/frameguard chunk reset confirm <code>` startet den Reset. |
| `/frameguard chunk status`, `/frameguard chunk cancel`, `/frameguard chunk undo` | Fortschritt abrufen, Auftrag abbrechen oder den zuletzt bearbeiteten Chunk nach Bestätigung wiederherstellen. |
| `/frameguard ship list`, `/frameguard ship bring <uuid>`, `/frameguard ship delete <uuid>` | FrameGuard-Strukturen anzeigen, heranholen oder eine Löschung mit Bestätigung vorbereiten. Tab ergänzt bekannte UUIDs. |
| `/frameguard item ban` | Item in der Hand bannen. |
| `/frameguard item list` oder `/frameguard item banlist` | Gebannte Item-IDs anzeigen. |
| `/frameguard item unban <item_id>` | Eine Item-ID künftig wieder zulassen. |
| `/frameguard warnings enable` und `/frameguard warnings disable` | OP-Chat-Hinweise einschalten oder ausblenden. |
| `/frameguard warnings set <Typ> <true\|false>` | Einzelnen Typ regeln. Verfügbare Typen sind `worldgen_chunk_activity` und `worldgen_server_load`. |

Viele Befehle verwenden `[commands].permission_level`, standardmäßig OP-Stufe 3. Lastprofile und die Schiffsliste benötigen Stufe 2, das Heranholen Stufe 3, Chunk-Reset und Schiffslöschung Stufe 4. Die Schiffsverwaltung wird unter `[world_tools].ship_admin_enabled` aktiviert.

Der Chunk-Reset läuft im Spiel und verwendet den vorhandenen Weltseed. Er unterstützt Vanilla-Terrain- und Flachweltgeneratoren. Der Bestätigungscode gilt 90 Sekunden. FrameGuard sucht für betroffene Spieler einen freien Platz in einem geladenen Nachbarchunk. Sichere die Welt vor einem Reset, insbesondere bei Aufträgen mit mehreren Chunks.

`[better_worldgen.generation_workers].mode` bietet `SPLIT`, `SHARED` und `VANILLA`. Ab sechs verfügbaren logischen Prozessoren verwendet FrameGuard standardmäßig `SPLIT`, sofern der Generator unterstützt wird. Bei weniger Prozessoren bleibt der reguläre Scheduler aktiv. Neu kann der Pool bei wartenden Aufträgen von vier Workern dynamisch wachsen. `[better_worldgen.generation_workers].max_workers = 0` nutzt als automatische Grenze die verfügbaren logischen Prozessoren minus zwei. Das optionale Speicherbudget steht unter `[better_worldgen.autosave_budget]`. Geeignete entfernte Vanilla-`/forceload`-Tickets können bei anhaltender Überlast vorübergehend ausgesetzt und beim regulären Stopp wiederhergestellt werden.

Die WorldGen-Baupläne unterstützen geeignete Minecraft-Generatoren, bereiten Biomdaten und Strukturstarts noch unerforschter Chunks vor und speichern diese im Weltordner. Die Vorbereitung folgt der Bewegungsrichtung, pausiert bei hoher Last oder knapper Heap-Reserve und entfernt den Plan nach dem Speichern des fertigen Chunks. Die Einstellungen stehen unter `[better_worldgen.blueprints]`. Die TerraBlender-Oberflächenintegration der modernen Ausgaben gehört nicht zum Altport. [Bauplan-Konfiguration](Konfiguration#worldgen-baupläne)

## Blacklist-API für Java 8

Binde die für 1.16.5 bestimmte FrameGuard-JAR beim Kompilieren ein. Registriere eine Regel beim Mod-Setup mit deiner eigenen Mod-ID. Bei einer optionalen Integration prüfe zuerst über `ModList.get().isLoaded("frameguard")`, ob FrameGuard vorhanden ist, und referenziere seine API erst im optionalen Integrationscode. Die String-Überladung akzeptiert eine registrierte ID mit Namensraum. Ersetze die Platzhalter durch die IDs deiner Mod.

```java
import de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi;

FrameGuardBlacklistApi.RegistrationResult result =
        FrameGuardBlacklistApi.registerAlwaysRenderedEntity("examplemod", "examplemod:vehicle");
```

Dasselbe Muster gilt etwa für `registerProtectedGroundItem`, `registerMobStackingProtectedEntity`, `registerNeverScannedPath` und `registerNeverExportedPath`. Prüfe das Ergebnis der Registrierung. Die Freigabe für Laufzeiteinträge steht unter `[api]` in der Blacklist. Der Betreiber kann Registrierungen ablehnen. [Blacklist und Entwicklerhinweise](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Blacklist)

## Struktur- und Lager-API für Java 8

Auf dem Serverthread öffnet `FrameGuardStructureApi.world(ServerWorld)` den Strukturraum einer Dimension. `capabilities()` zeigt angebotene Funktionen. `materials(world)` verwaltet Materialregeln für Blockzustände und `joints(world)` stellt Gelenke, Motoren und Achsgrenzen bereit. `FrameGuardShipPhysics.bind` bindet eine Referenz für Masse, Teleportation, Kräfte und Impulse.

Mit `FrameGuardBoxBodies` können Add-ons unabhängige Box-Körper erstellen. `FrameGuardWorldAnchors` bietet Weltanker mit Geländekontaktregeln. `FrameGuardBlockContacts` meldet Kontaktpunkt, Normale und Geschwindigkeit am Kontaktpunkt. Bei rotierten Körpern wird der Kontaktpunkt aus den beteiligten Formen geschätzt. Aufgelöste Kontakte lassen sich beobachten. Wasserauftrieb gilt für Rumpfmaterialien mit Verdrängung. `[structure_engine.buoyancy]` enthält den Schalter und die Wasserdichte.

Die Beta zeigt auf entsprechend installierten Clients Blockvorschauen beweglicher Strukturen. Interaktive Decks, native Maschinenräume und die Sable-Weltmigration setzen dafür ausgelegte neuere Ausgaben voraus. Für platzierte Mod-Lager kann ein Add-on über `FrameGuardContainerHistoryApi.bindPlacedHandler` einen Forge-Item-Handler der Position zuordnen. [Gemeinsame Entwickler-API](API)

### Eigene Physikzeit

Die Beta besitzt `FrameGuardPhysicsTime` mit Java-8-Schnittstellen. Prüfe `PER_BODY_PHYSICS_TIME` beziehungsweise `OWNED_BODY_PHYSICS_TIME` in `FrameGuardStructureApi.capabilities()`. Auf dem Serverthread kann eine Integration die Physikrate für eigene Körper oder verbundene Gruppen anfordern. Bei mehreren Anforderungen gilt der langsamste Wert. Eine Rate von `1` gibt die eigene besitzerbezogene Anforderung wieder frei.

```java
import de.nachtvisionar.frameguard.api.structure.physics.FrameGuardPhysicsTime;
import net.minecraft.util.ResourceLocation;
import net.minecraft.world.server.ServerWorld;
import java.util.Collections;
import java.util.UUID;

static void setOwnRate(ServerWorld world, UUID ship, double scale) {
    FrameGuardPhysicsTime.setScale(world, new ResourceLocation("examplemod", "physics"),
            Collections.singleton(ship), scale);
}
```

`scale = 0` pausiert die Physikintegration, `1` entspricht der normalen Rate, maximal ist `4` unterstützt. `effectiveScale(world, ship)` liest die wirksame Rate. Eine separate native Maschinenraum-Zeitsteuerung ist in dieser Beta nicht verfügbar.

## Herkunft der Datei

Der Minecraft-Client verwendet Java 8 und prüft beim Start das CurseForge-Profil sowie die signierte FrameGuard-Datei. Der dedizierte Server prüft seine eigene Datei. Falls du einen passenden offiziellen Offline-Verifier verwendest, läuft dieser separat mit Java 17. [Dateiprüfung](Fehlerbehebung#herkunft-eines-offiziellen-builds-pr%C3%BCfen) · [Zurück zur FrameGuard-Wiki](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki)
