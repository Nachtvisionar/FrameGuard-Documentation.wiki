# Konfiguration von FrameGuard

## Welche Datei ist zuständig?

| Datei unter `config/frameguard/` | Inhalt |
| --- | --- |
| `frameguard-client.toml` | HUD, Sichtweite, Shaderpacks, Darstellung und Zielmarkierung von Schiffen, Partikel und Diagnoseexport |
| `frameguard-server.toml` | Serveroptimierungen, TPS, Item-Banns, Lagerhistorie, Weltwerkzeuge, Schiffstechnik und Freigaben für Integrationsmods |
| `frameguard-blacklist.toml` | Manuelle Ausnahmen, Diagnosepfade, ausgeschlossene Blöcke für Strukturübernahmen und Freigaben für die Blacklist-API |

Die Server- und Blacklist-Dateien sind lokale Konfigurationen im normalen `config`-Ordner der jeweiligen Installation. Im Einzelspieler gelten die dortigen Serverwerte für den integrierten Server. Der dedizierte Server lädt seine eigenen Dateien. Die meisten Spieler ändern nur die Client-Datei.

### Einstellungen im Spiel bearbeiten

1. Öffne **Mods → FrameGuard → Konfigurieren** und wähle eine der drei TOML-Dateien aus.
2. Suche nach dem Namen einer Einstellung, zum Beispiel `ship_admin_enabled`. Beim Überfahren des Eintrags siehst du Beschreibung, Standardwert und, wo vorhanden, den Wertebereich.
3. Ändere den Wert und klicke auf **Speichern**. **Standardwerte** bereitet die Standardwerte der gewählten Datei vor. Erst **Speichern** übernimmt sie. **Abbrechen / Zurück** verwirft offene Änderungen.

Im Mehrspielerbetrieb änderst du die Dateien deiner eigenen Installation. Wer über LAN eine eigene Welt hostet, verwaltet damit auch deren integrierten Server. Einen dedizierten Server konfiguriert der Betreiber über die Dateien dieser Serverinstallation. Über **API-Anforderungen anderer Mods** siehst du, welche Integrationen Dienste anfordern und welche Anforderungen freigegeben oder gesperrt wurden.

### Dateien von Hand bearbeiten und aktualisieren

Beende Minecraft oder den Server vor manuellen Änderungen. Sichere die betroffene TOML, ändere vorhandene Abschnitte und starte neu. Jeder Abschnitt soll pro Datei nur einmal deklariert sein. Textwerte stehen in Anführungszeichen, Listen verwenden eckige Klammern und boolesche Werte lauten `true` oder `false`. Die erzeugten Dateien enthalten Kommentare zu weiteren Grenzen und Einheiten.

**Beim Update auf 0.6.0** legt FrameGuard seine eigenen TOMLs mit den Standardwerten neu an. Sichere vor dem ersten Start die bisherigen Dateien, insbesondere eigene Item-Banns, Blacklist-Einträge und Grenzwerte. Übertrage gewünschte Werte anschließend in die neu erzeugten Abschnitte. Die Datei `frameguard-config-version.txt` verwaltet FrameGuard selbst.

## Häufige Client-Einstellungen

| Schlüssel | Standard | Wirkung |
| --- | --- | --- |
| `hud_state.hud_enabled` | `true` | HUD einschalten. |
| `hud.position_x` | `6` | Abstand nach rechts in GUI-Koordinaten. `position_y` setzt den Abstand nach unten. |
| `hud.sample_interval_ms` | `1000` | Abstand zwischen Aktualisierungen der Anzeige in Millisekunden. |
| `hud_visible.show_tps` | `true` | TPS-Zeile bei verfügbaren Serverwerten anzeigen. |
| `debug_hud.resource_monitoring_enabled` | `true` | Systemmessung für das Debug-HUD aktivieren. |
| `performance.client.enabled` | `true` | Hauptschalter für die angeschlossenen Clientoptimierungen. |
| `performance.client.adaptive_view_distance.enabled` | `true` | Persönliche Sichtweite automatisch anpassen. |
| `performance.client.occlusion_culling.enabled` | `true` | Vollständig durch eine Wand verdeckte Renderobjekte überspringen. |
| `performance.client.occlusion_culling.include_modded_types` | `false` | Geeignete modded Renderobjekte in die Prüfung einbeziehen. |
| `performance.client.occlusion_culling.vanilla_occluders_only` | `true` | Nur geeignete Vanilla-Blöcke als Wände prüfen. |
| `performance.client.entity_render_guard.enabled` | `true` | Renderlast durch große Ansammlungen lebender Entities begrenzen. |
| `performance.client.entity_render_guard.max_rendered_entities` | `250` | Schwelle für die Überlastprüfung. Geschützte und nahe Entities können sichtbar bleiben. |
| `performance.client.static_storage_rendering.static_chests` | `true` | Statisches Rendering für unterstützte geschlossene Truhen. |
| `performance.client.static_storage_rendering.static_item_frames` | `true` | Unterstützte Itemrahmen als Renderbatches zeichnen. |
| `performance.client.static_storage_rendering.animate_active_chests` | `true` | Aktive Truhen weiterhin animieren. |
| `performance.client.particle_budget.enabled` | `true` | Ausgewählte dekorative Partikel begrenzen. |
| `performance.client.tnt_smoke.enabled` | `true` | Eigene Regeln für Rauch von gezündetem TNT verwenden. |
| `performance.client.chunk_render_scheduler.enabled` | `true` | Uploads fertiger Chunk-Geometrie über Frames verteilen. |
| `performance.client.chunk_render_scheduler.adaptive_budget` | `true` | Upload-Budget anhand der gemessenen Darstellungsleistung anpassen. |
| `performance.client.optimization_status.show_in_hud` | `true` | Status der Optimierungen im erweiterten HUD anzeigen. |
| `structure_rendering.enabled` | `true` | Synchronisierte Schiffsblöcke, transparente Materialien und Flüssigkeiten zeichnen. |
| `structure_rendering.special` | `true` | Die ursprünglichen Block-Entity-Renderer auf sichtbaren Schiffen verwenden, etwa für Truhendeckel. |
| `structure_targeting.enabled` | `true` | Den anvisierten Schiffsblock in der Egoperspektive erkennen und umranden. |

`[hud_visible]` enthält die Schalter für einzelne Werte. `[hud_thresholds]`, `[network_thresholds]` und `[debug_hud]` enthalten Warnschwellen. `[session]` bestimmt, wann Messwerte zurückgesetzt werden. Details zu den Anzeigen stehen auf der [Spielerseite](Spieler).

### Sichtweite fein einstellen

| Schlüssel | Standard | Wirkung |
| --- | --- | --- |
| `performance.client.adaptive_view_distance.lower_fps` | `45` | Unterhalb dieser Schwelle darf FrameGuard reduzieren. |
| `performance.client.adaptive_view_distance.upper_fps` | `55` | Ab dieser Schwelle darf FrameGuard erhöhen. |
| `performance.client.adaptive_view_distance.sustained_fps_ticks` | `40` | Benötigte aufeinanderfolgende aktive Ticks im selben FPS-Bereich. |
| `performance.client.adaptive_view_distance.sample_window_ticks` | `200` | Fenster für den gleitenden FPS-Durchschnitt. |
| `performance.client.adaptive_view_distance.adjustment_interval_ticks` | `2000` | Zeitbasis in aktiven Ticks für die Sichtweitenautomatik. |
| `performance.client.adaptive_view_distance.minimum_distance` | `4` | Untergrenze in Chunks, begrenzt durch die Wahl des Spielers. |
| `performance.client.adaptive_view_distance.chunks_per_adjustment` | `1` | Größe eines automatischen Schritts in Chunks. |

Für eine feste Sichtweite ändere in der bestehenden Client-Datei den Abschnitt wie folgt.

```toml
[performance.client.adaptive_view_distance]
enabled = false
```

### Shaderpacks

| Schlüssel | Standard | Wirkung |
| --- | --- | --- |
| `performance.client.experimental_shaders.terrain_pack` | `""` | Dateiname einer ZIP im Ordner `shaderpacks` des Profils. Ein leerer Wert schaltet den Renderer aus. |
| `performance.client.experimental_shaders.adaptive_water_reflections` | `true` | Aufwand für entfernte Wasserreflexionen in unterstützten Packs reduzieren. |

Die Auswahl im Grafikmenü schreibt dieselben Shader-Einstellungen. Den Fenstermodus stellst du direkt in den Minecraft-Videooptionen ein. [Anleitung für Spieler](Spieler#fenstermodus-und-shaderpacks)

### Darstellung und Diagnose abstimmen

- Unter `occlusion_culling` steuern `maximum_checks_per_frame` und `maximum_check_ms_per_frame` den Prüfaufwand. `always_visible_distance` schützt den Nahbereich. Bei knappen Budgets bleiben ungeklärte Objekte sichtbar.
- Unter `particle_budget` steuern `filtered_particle_types`, `maximum_new_particles_per_tick` und `maximum_new_particles_per_cell_tick`, welche dekorativen Effekte wie stark reduziert werden. `tnt_smoke` besitzt eigene Dichte- und Distanzwerte.
- Unter `static_storage_rendering` kannst du bei Problemen mit Karten oder modded Items den normalen Itemrahmen-Renderer verwenden. `vanilla_renderer_for_maps` und `vanilla_renderer_for_modded_items` sind standardmäßig aktiv.
- Für den Export gilt `[log_export].include_raw_files = false` als Standard. `keep_only_latest_zip` entscheidet zwischen einer festen aktuellen ZIP und einzelnen Archiven. `[crash_export].auto_export_on_crash` steuert den automatischen Export. [Diagnose und Datenschutz](Fehlerbehebung)

## Server-Einstellungen

| Schlüssel | Standard | Wirkung |
| --- | --- | --- |
| `performance.enabled` | `true` | Hauptschalter für die angeschlossenen Serveroptimierungen. |
| `performance.profile` | `"balanced"` | Übergeordnetes Serverprofil. `off` schaltet die angeschlossenen Optimierungen ab. |
| `tps_sync.enabled` | `true` | TPS an kompatible FrameGuard-Clients übertragen. |
| `tps_sync.interval_ticks` | `20` | Abstand der TPS-Übertragung in Ticks. |
| `commands.permission_level` | `3` | Mindestberechtigung für Item-Banns, Better WorldGen und die Signaturabfrage. |
| `container_history.enabled` | `true` | Unterstützte Spieleraktionen an Lagerblöcken aufzeichnen. |
| `container_history.permission_level` | `3` | Mindestberechtigung für die Lagerhistorie. Erlaubt sind die Stufen 2 bis 4. |
| `world_tools.chunk_reset_enabled` | `true` | Chunk-Reset und Wiederherstellung für OP-Stufe 4 freigeben. |
| `world_tools.ship_admin_enabled` | `false` | Operatorbefehle für FrameGuard-Schiffe freigeben. Zusätzlich muss die Struktur-Engine aktiv sein. |
| `world_tools.aeronautics_enabled` | `false` | Auf NeoForge die separate Verwaltung von Aeronautics-Schiffen über eine kompatible Sable-Installation aktivieren. |
| `item_ban.enabled` | `true` | Item-Banns separat aktivieren. |
| `item_ban.banned_items` | `[]` | Liste gebannter Item-IDs. Manuelle Blacklist-Ausnahmen können Vorrang haben. |
| `performance.server.xp_orb_merge.enabled` | `true` | Nahe XP-Orbs zusammenführen. |
| `performance.server.ground_item_merge.enabled` | `true` | Kompatible Boden-Items zusammenführen. |
| `performance.server.ground_item_merge.player_dropped_protection_ticks` | `200` | Schutzdauer für neu von Spielern abgeworfene Items. |
| `performance.server.ground_item_cleanup.enabled` | `true` | Cleanup nach Überschreiten des Limits und Warnfrist. |
| `performance.server.ground_item_cleanup.max_unprotected_items` | `1000` | Anzahl ungeschützter Boden-Items, ab der der Cleanup eingreifen kann. |
| `performance.server.ground_item_cleanup.warning_seconds` | `30` | Warnfrist vor der Entfernung. |
| `performance.server.entity_cramming_guard.delete_excess_entities` | `true` | Entfernung überschüssiger geeigneter Entities erlauben. |
| `performance.server.hopper_optimizer.enabled` | `true` | Geeignete inaktive Trichter seltener prüfen. |
| `performance.server.tnt_optimization.enabled` | `true` | Angebundene TNT-Optimierungen aktivieren. |
| `performance.server.tnt_optimization.allow_legacy_ignition_limits` | `false` | Zusätzliche Freigabe für den älteren TNT Guard. |
| `performance.server.explosion_drops.enabled` | `true` | Kompatible Explosionsdrops vor dem Erzeugen der Entities bündeln. |
| `better_worldgen.enabled` | `true` | Übergeordneter Schalter des WorldGen-Bereichs. |
| `better_worldgen.diagnostics.enabled` | `true` | Aktivitäts- und Lastdiagnose. |
| `better_worldgen.scheduler.enabled` | `true` | Lastabhängige Chunk-Steuerung. |
| `better_worldgen.chunk_delivery.enabled` | `true` | Priorisierte Zustellung fertig geladener Chunks. |
| `better_worldgen.forced_chunk_relief.enabled` | `true` | Entlastung geeigneter dauerhaft geladener Chunks. |
| `better_worldgen.forced_chunk_relief.safe_pause` | `true` | Geeignete Chunks außerhalb des Spielerschutzes pausieren. |
| `better_worldgen.forced_chunk_relief.temporary_unload` | `false` | Das zeitweilige Aussetzen geeigneter Ladetickets erlauben. |
| `better_worldgen.forced_chunk_relief.player_protection_radius_chunks` | `3` | Schutzbereich um Spieler, in Chunks. |

Für Merge und Cleanup sind Suchradien, Scanintervalle und Arbeitsbudgets getrennt einstellbar. Erhöhe Arbeitsbudgets schrittweise. Größere Budgets können mehr Arbeit im selben Tick verursachen. Teste Entfernungsregeln, TNT und Chunkloader mit einer Weltkopie. [Serverbetrieb und Befehle](Serverbetrieb)

### Schiffe und Funktionsfreigaben

Diese Werte stehen in der **Server-TOML**. Sie betreffen die FrameGuard-eigene Schiffstechnik beider Editionen. Der Menüpunkt **API-Anforderungen anderer Mods** hilft zu erkennen, weshalb ein Dienst trotz ausgeschaltetem Eintrag automatisch läuft.

| Schlüssel | Standard | Wirkung |
| --- | --- | --- |
| `structure_engine.enabled` | `false` | Struktur-Engine manuell einschalten. |
| `structure_engine.max_bodies_per_dimension` / `max_blocks_per_structure` | `256` / `4096` | Anzahl der Strukturen je Dimension und Größe einer einzelnen Struktur begrenzen. Beide Werte stehen im Abschnitt `[structure_engine]`. |
| `structure_engine.overlap_hold_enabled` | `true` | Ineinander verhakte Rümpfe anhalten. |
| `structure_engine.transfers_enabled` / `max_blocks_per_transfer` | `false` / `64` | Blockübernahme manuell freigeben und die Anzahl Blöcke je Vorgang begrenzen. Beide Werte stehen im Abschnitt `[structure_engine]`. |
| `structure_engine.sublevels_enabled` | `false` | Isolierte lokale Ausführung geeigneter Schiffsmaschinen manuell freigeben. |
| `structure_engine.native_spaces.enabled` | `false` | Maschinen in echten Server-Chunks manuell freigeben. |
| `structure_engine.passenger_decks_enabled` | `false` | Mitfahren auf freigegebenen Decks manuell aktivieren. |
| `structure_engine.block_use.building_enabled` | `false` | Bauen auf Schiffen manuell freigeben. Die zuständige Integration vergibt die Baurechte. |
| `api_activation.automatic_activation_enabled` | `true` | Installierten Integrationsmods erlauben, benötigte Strukturdienste im laufenden Spiel anzufordern. |
| `api_activation.denied_mods` | `[]` | Automatische Anfragen der aufgelisteten Mod-IDs sperren. Manuelle Freigaben gelten weiter. |
| `api_activation.force_disabled_features` | `[]` | Dienste auch bei manueller Freigabe oder Anfrage einer Mod sperren. |

Beispiel für einen Server, auf dem Integrationsmods ihre übrigen Dienste aktivieren dürfen, während das Bauen auf Schiffen gesperrt bleiben soll. Bearbeite den vorhandenen Abschnitt:

```toml
[api_activation]
automatic_activation_enabled = true
denied_mods = []
force_disabled_features = ["SHIP_BUILDING"]
```

Mit `STRUCTURE_ENGINE` in `force_disabled_features` sperrst du auch alle abhängigen Dienste. Automatische Anfragen ändern keine TOML-Datei und gelten nur für die laufende Installation. Einzelne Blöcke lassen sich separat in der Blacklist unter `[structure_transfer]` mit `protected_blocks` von einer Übernahme ausnehmen. [Blacklist](Blacklist) · [Schiffsbefehle und Rechte](Serverbetrieb#frameguard-schiffe-verwalten) · [Entwickler-API](API)

## Zeitprofile

| Profil | Chunk-bezogene Aktionen bei Standardbasis | Andere sichtbare Aktionen |
| --- | --- | --- |
| `safe` | 4.000 aktive Ticks und mindestens 200 Sekunden | 60 Sekunden Echtzeit |
| `balanced` | 2.000 aktive Ticks und mindestens 100 Sekunden | 30 Sekunden Echtzeit |
| `aggressive` | 1.000 aktive Ticks und mindestens 50 Sekunden | 15 Sekunden Echtzeit |

Für Chunk-Aktionen müssen **beide** Grenzen erfüllt sein. Nachgeholte Ticks allein verkürzen die Wartezeit nicht. Die Profile verdoppeln, übernehmen oder halbieren die konfigurierten Zeitbasen. Beim Halbieren ungerader Werte wird aufgerundet. Die FPS-Bestätigungsdauer bleibt separat. Der Client und der Server wählen ihr Profil unabhängig.

| Seite | Einstellung | Geltungsbereich |
| --- | --- | --- |
| Client | `performance.client.visual_change_cooldown.profile` | Profil für automatische sichtbare Änderungen |
| Client | `performance.client.visual_change_cooldown.minimum_interval_ticks` | Gemeinsame Basis für Chunk-bezogene Änderungen. Für die persönliche Sichtweite kann `adjustment_interval_ticks` strenger sein. |
| Client | `performance.client.visual_change_cooldown.non_chunk_interval_seconds` | Echtzeitbasis für erneutes Ausblenden, Entity-Guard-Moduswechsel und reine Itemrahmen-Moduswechsel |
| Server | `better_worldgen.visual_change_cooldown.profile` | Profil für serverseitige Chunk-Aktionen |
| Server | `better_worldgen.scheduler.minimum_state_change_interval_ticks` | Mindestabstand für automatische Wechsel der Laststufe |
| Server | `better_worldgen.forced_chunk_relief.minimum_action_interval_ticks` | Mindestabstand für wiederholte automatische Entlastung und normale Wiederherstellung |

Für das erforderliche Wiederanzeigen und sicherheitsbedingte Wiederherstellen gilt Vorrang. Laufende Wartezeiten gelten auch, wenn du das Profil während der Sitzung umstellst.

### Ältere Einträge

In erzeugten TOMLs können ältere oder vorbereitete Schlüssel auftauchen. Die automatische Sichtweitenanpassung von FrameGuard läuft auf dem Client. Die Statusfelder `chunk_save_optimizer` und `structure_spacing_guard` stehen für vorbereitete Bereiche. Das reguläre FPS-Limit stellst du in den Minecraft-Videooptionen ein. Die hier dokumentierte Sichtweitenautomatik verwendet eigene FPS-Schwellen.

[Blacklist](Blacklist) · [Zur Startseite](Home)
