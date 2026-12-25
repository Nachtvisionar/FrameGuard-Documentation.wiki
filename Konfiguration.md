# Konfiguration von FrameGuard

## Welche Datei ist zuständig?

| Datei unter `config/frameguard/` | Zuständig für |
| --- | --- |
| `frameguard-client.toml` | HUD, Render- und Partikeloptimierungen, Sichtweite, Shader, Schiffsanzeige und lokalen Diagnoseexport |
| `frameguard-server.toml` | TPS, Serveroptimierungen, Item-Banns, Lagerhistorie, Weltwerkzeuge, Schiffstechnik und Integrationsfreigaben |
| `frameguard-blacklist.toml` | Ausnahmen, Pfade für die Diagnose, geschützte Block- und Itemtypen sowie Blacklist-Registrierungen |

### Einstellungen im Spiel bearbeiten

Öffne **Mods → FrameGuard → Konfigurieren** und wähle die Datei. Suche nach einer Option und lies Beschreibung, Standard und Wertebereich. **Speichern** übernimmt die Auswahl, **Abbrechen** verwirft offene Änderungen. Der Menüeintrag **API-Anforderungen anderer Mods** zeigt in den modernen Ausgaben, welche Strukturdienste andere Mods angefordert haben. Das Menü ändert die lokale Installation. Bei einem entfernten Server verwaltet dessen Betreiber die Serverdateien. Für die eigenen Schalter der 1.16.5-Beta siehe [Forge-1.16.5-Beta](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Forge-1.16.5-Beta).

### Dateien von Hand bearbeiten und aktualisieren

Beende Minecraft oder den Server für manuelle Änderungen. Sichere den Ordner `config/frameguard/`. Editiere vorhandene Abschnitte und verwende gültige TOML-Listen, Zeichenketten oder boolesche Werte. Die erzeugten Dateien dokumentieren weitere Wertebereiche und Einheiten. Starte die Instanz nach der Änderung neu, wenn ein Modul seine Einstellung beim Laden übernimmt.

Die aktuellen Ausgaben behalten beim Update gültige Werte der Client-, Server- und Blacklist-Datei. Neue Schlüssel erhalten Standardwerte und bekannte alte Einträge können an eine neue Stelle wandern. Ein ungültiger Einzelwert kann korrigiert werden. Ist die ganze Datei unlesbar, legt FrameGuard eine Kopie des Originals im Config-Ordner ab und erzeugt eine gültige Datei.

Die in 0.6.4 eingeführte einmalige Migration betrifft die folgenden Standardwerte.

- **Server** `performance.server.mob_stacking.enabled`, `better_worldgen.forced_chunk_relief.temporary_unload`, `better_worldgen.generation_efficiency.cache_structure_decoration`, `better_worldgen.diagnostics.notify_ops_in_chat`, `regional_load.enabled` und `regional_load.notify_ops_in_chat`.
- **Client** `performance.client.occlusion_culling.include_modded_types`.
- **Nur NeoForge** `world_tools.ship_commands_auto_with_aeronautics`.

Nach der einmaligen Migration kannst du diese Werte wieder ändern. Beim normalen Neustart werden die gespeicherten Werte übernommen. Prüfe beim ersten Start das Log auf Hinweise zur Migration.

## Häufige Client-Einstellungen

| Abschnitt oder Schlüssel | Wofür er steht |
| --- | --- |
| `[hud_state].hud_enabled` | HUD einschalten. Standard `true`. |
| `[hud]`, `[hud_visible]` | Position, Abstände, Aktualisierung und sichtbare Zeilen auswählen. |
| `[hud_thresholds]`, `[network_thresholds]`, `[session]` | Warnfarben und Sitzungs-Resets einstellen. |
| `[debug_hud].resource_monitoring_enabled` | CPU-, RAM- und GPU-Messung für den Debug-Modus ein- oder ausschalten. |
| `[performance.client].enabled` | Hauptschalter der angebundenen Clientoptimierungen. |
| `[performance.client.adaptive_view_distance]` | `enabled`, `lower_fps`, `upper_fps`, `sustained_fps_ticks`, `sample_window_ticks`, `adjustment_interval_ticks`, `minimum_distance` und `chunks_per_adjustment` steuern die persönliche Reichweite. |
| `[performance.client.entity_render_guard]` | Rendergrenze für große Ansammlungen und Schutzregeln für nahe, benannte, gezähmte oder andere geschützte Entities. |
| `[performance.client.occlusion_culling]` | Vollständig verdeckte Renderobjekte überspringen, Prüfzeit und Nahbereich begrenzen. `include_modded_types = true` bezieht Mod-Entitäten ein, sofern die Verdeckungsprüfung aktiv ist und keine Ausnahme greift. |
| `[performance.client.static_storage_rendering]` | Geeignete geschlossene Truhen und Itemrahmen statisch darstellen. Aktive Truhen können weiter animieren. Vanilla-Renderer für Karten und modded Rahmeninhalte sind separat einstellbar. |
| `[performance.client.particle_budget]`, `[performance.client.tnt_smoke]` | Ausgewählte dekorative Partikel sowie TNT-Rauch nach Dichte und Entfernung begrenzen. |
| `[performance.client.chunk_render_scheduler]` | Zeit und Menge für Neuaufbau und Upload verteilen. `adaptive_budget` koppelt das Budget an die Darstellungsleistung. |
| `[performance.client.optimization_status].show_in_hud` | Im erweiterten HUD den Status der Clientoptimierungen anzeigen. |
| `[performance.client.experimental_shaders].terrain_pack` | Dateiname der ausgewählten ZIP. `""` lässt FrameGuards Shader-Renderer aus. `adaptive_water_reflections` steuert die adaptive Wasserreflexion. |
| `[structure_rendering]`, `[structure_targeting]` | Sichtbare Schiffe, spezielle Block-Entity-Renderer und Zielmarkierung einstellen. |
| `[join_chat].hide_system_messages` | Systemmeldungen im Chat während der ersten Sekunde eines Welt- oder Serverbeitritts ausblenden. Standard `true`. |
| `[log_export]`, `[crash_export]` | Lokale Diagnosepakete und optionalen Crash-Export einstellen. |

Wandverdeckung betrifft die Darstellung. Die Weltblöcke und Entities bleiben geladen und der Server simuliert sie weiter. Wenn ein Prüfbudget ausgeschöpft ist, kann FrameGuard unklare Objekte sichtbar lassen. Block-Entities, Partikel und Fahrzeuge lassen sich gezielt über die [Blacklist](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Blacklist) schützen.

### Chunk-Rendering und Framezeit

In `config/frameguard/frameguard-client.toml` stehen die Optionen unter `[performance.client.chunk_render_scheduler]`. Sie sind in allen drei aktuellen Ausgaben verfügbar.

| Schlüssel | Standard | Wirkung |
| --- | --- | --- |
| `sync_rebuild_budget_ms` | `1.5` | Zeitbudget für synchrone Neuberechnungen von Chunk-Abschnitten pro Bild. `0` schaltet dieses Zeitbudget ab. |
| `frame_spike_threshold_ms` | `42.0` | Nach einem Bild ab dieser Dauer höchstens ein synchroner Neuaufbau und das konfigurierte Upload-Minimum im Folgebild. `0` schaltet diese Reaktion ab. |
| `share_upload_budget_across_frame` | `true` | Alle Upload-Durchläufe eines Bildes teilen sich Zeit- und Mengenbudget. |

Ausstehende Abschnitte werden weiter bearbeitet, wenn wieder Budget verfügbar ist. Kleine Budgets können die Zeit verlängern, bis eine Änderung sichtbar wird. Wenn ein kompatibler alternativer Renderer den Chunk-Aufbau übernimmt, verwendet dieser seine eigene Planung.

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

| Abschnitt oder Schlüssel | Typische Einstellung und Wirkung |
| --- | --- |
| `[tps_sync]` | `enabled = true` und `interval_ticks = 20` übertragen Werte an kompatible Clients. |
| `[network].require_frameguard_client` | Standard `false`. Mit `true` müssen alle Spieler eine passende FrameGuard-Version installiert haben. Die Versionsuntergrenze für installierte Clients ist fest. |
| `[commands].permission_level` | Standard `3`, Bereich `0` bis `4`. |
| `[container_history]` | Aufzeichnung ein- oder ausschalten und Zugriff zwischen OP-Stufe 2 und 4 setzen. |
| `[item_ban].banned_items` | Liste konkreter Item-IDs. `[item_ban].enabled` schaltet das System. |
| `[performance]` | Hauptschalter und Serverprofil für angeschlossene Optimierungen. |
| `[performance.server.xp_orb_merge]`, `[performance.server.ground_item_merge]` | Radius, Intervall und Arbeitsbudgets für Erfahrung und Boden-Items. |
| `[performance.server.ground_item_cleanup]`, `[performance.server.entity_cramming_guard]` | Entfernung, Warnungen und passende Grenzwerte konfigurieren. |
| `[performance.server.hopper_optimizer]`, `[performance.server.tnt_optimization]`, `[performance.server.explosion_drops]` | Schalter und Budgets für Trichter, TNT und Drop-Bündelung. |
| `[performance.server.mob_stacking]` | `enabled = true`. `min_mobs = 4`, `max_mobs = 64` und `allowed_entity_types` steuern die Stapel. |
| `[better_worldgen.diagnostics]`, `[better_worldgen.scheduler]`, `[better_worldgen.chunk_delivery]` | Diagnose, Laststeuerung und Chunk-Versand getrennt regeln. |
| `[better_worldgen.generation_workers].mode` | `SPLIT` (Standard) priorisiert spielernahe Aufträge in eigener Warteschlange und verteilt zusätzliche Worker dynamisch. `SHARED` nutzt eine gemeinsame Warteschlange. `VANILLA` verwendet den Minecraft-Scheduler. Bei weniger als sechs für Java verfügbaren logischen Prozessoren greift der Vanilla-Pfad. |
| `[better_worldgen.generation_workers].max_workers` | Standard `0` bedeutet automatische Obergrenze von logischen Prozessoren minus zwei. Werte `1` bis `3` verwenden mindestens vier Worker. Wirksam beim nächsten Start der Welt/des Servers. |
| `[better_worldgen.blueprints]` | Aktiviert und steuert die Vorbereitung von Biomdaten und Strukturstarts noch unerforschter Chunks. |
| `[better_worldgen.pregeneration]`, `[better_worldgen.autosave_budget]` | Vorgenerierung und optionales Budget für periodische Chunk-Speichervorgänge. |
| `[better_worldgen.generation_efficiency].cache_structure_decoration` | Wiederverwendung von Vorbereitung für Strukturdekoration, standardmäßig aktiv. |
| `[better_worldgen.pack_coordination].preferred_sources` | Pro konkurrierender Datei eine Quelle in der Form `namespace:pfad/datei.json=pack-id` auswählen. Verwende die tatsächlichen IDs aus der Konfliktmeldung im Log. |
| `[better_worldgen.forced_chunk_relief]` | `safe_pause = true`, `temporary_unload = true` und Schutzbereich für Spieler. `respect_mod_chunk_tickets` berücksichtigt standardmäßig Mod-Tickets. |
| `[regional_load]` | Messung und OP-Meldungen sind aktiv. Standardmäßig 8 × 8 Chunks, 200 Ticks Messfenster, Stichprobe alle 4 Ticks, Warnschwelle 8 ms/Tick und 60 s Warnabstand. |
| `[operator_warnings].muted_worldgen` | Liste einzelner WorldGen-Warnungstypen, die in der OP-Chat-Zusammenfassung ausgeblendet werden. |
| `[world_tools]` | Chunk-Reset und optionale Admin-Schalter für Schiffe. `chunk_reset_max_chunks = 0` setzt kein Auswahlmaximum in der Config. |
| `[structure_engine.buoyancy]` | `enabled = true`, `water_density = 1.0`. Wasserauftrieb für ausdrücklich dafür konfigurierte Rumpfmaterialien. |
| `[compatibility.crowns].auto_fix_heat_exchanger` | Standard `true`. Greift nur auf NeoForge bei erkanntem Create: CROWNS 2.2.5. Änderung benötigt einen Neustart. |

### WorldGen-Baupläne

Die folgende Tabelle gilt für die Server-TOML der drei 0.6.7-Ausgaben. Forge 1.16.5 unterstützt dabei nur geeignete Minecraft-Generatoren.

| Schlüssel unter `[better_worldgen.blueprints]` | Standard | Wertebereich / Wirkung |
| --- | ---: | --- |
| `enabled` | `true` | Vorbereitungsfunktion ein- oder ausschalten. |
| `prepare_spawn` | `true` | Geeignete unerforschte Spawn-Umgebung vorbereiten. |
| `follow_players` | `true` | Spielerbewegung bei der Vorausplanung berücksichtigen. |
| `disk_entries` | `2048` | Gespeicherte Einträge begrenzen (32–32.768). |
| `memory_entries` | `48` | RAM-Cache begrenzen (0–256 Einträge). |
| `minimum_free_heap_mib` | `256` | Benötigte freie Heap-Reserve (64–8.192 MiB). |
| `interval_ticks` | `8` | Prüfabstand in Serverticks (1–200). |
| `max_lookahead_chunks` | `6` | Maximaler Vorausblick (1–16 Chunks). |
| `pause_at_mspt` | `32.0` | Tickzeitgrenze für Vorbereitung (5–49 ms). |

Beispiel für einen Server, der weniger Einträge im RAM halten soll:

```toml
[better_worldgen.blueprints]
enabled = true
memory_entries = 16
minimum_free_heap_mib = 512
```

Übernimm nur die gewünschten Werte in den bereits vorhandenen TOML-Abschnitt. Baupläne werden im Weltordner verwaltet. Bei hoher Last oder zu wenig freiem Heap pausiert ihre Vorbereitung. [Bauplan-Befehle](Serverbetrieb#worldgen-baupläne)

### Zusätzliche WorldGen-Kompatibilität

Der Server-Schalter `[compatibility.terrablender].optimize_surface_rules` hat standardmäßig `true`. Er aktiviert die gezielte Oberflächenoptimierung bei unterstützten TerraBlender-Versionen (Forge 3.0.1.10 beziehungsweise NeoForge 4.1.0.8), sofern Better WorldGen seine Optimierungen ausführt. Bei installiertem TerraBlenderFix ist die gezielte FrameGuard-Integration für dessen Oberflächenoptimierung bereits ausgenommen.

### NeoForge-Startschutz für Create

Auf NeoForge 1.21.1 wird bei erkannter Create-Version 6.0.10 eine zusätzliche Startkompatibilität angewendet. Auf dem Client gilt die persönliche `frameguard-client.toml`, auf einem dedizierten Server dessen `frameguard-server.toml`.

```toml
[compatibility.create_registration]
guard_parallel_registrations = true
limit_mod_loading_threads = true
```

Beide Schalter sind standardmäßig aktiviert, wirken gezielt auf Create 6.0.10 und erfordern nach Änderung einen Neustart. Die zweite Funktion setzt NeoForges `config/fml.toml` auf einen Mod-Lade-Thread (`maxThreads = 1`) und kann den zuvor gespeicherten Wert beim Deaktivieren oder wenn die betroffene Version fehlt beim nächsten Start wiederherstellen. Dies betrifft das Laden der Mods beim Start. Die Worker für die eigentliche Weltgenerierung werden weiterhin separat gesteuert.

### Schiffe und Funktionsfreigaben

Die Struktur-Engine ist manuell standardmäßig aus. Typische Serveroptionen sind `structure_engine.enabled`, `overlap_hold_enabled`, `passenger_decks_enabled`, `transfers_enabled`, `sublevels_enabled`, `native_spaces.enabled` und `block_use.building_enabled`. Forge und NeoForge können sich im Umfang der verfügbaren Module unterscheiden.

Für moderne Schiffe steuert der Serverabschnitt `[structure_engine.deck_lifecycle]` vier Standardwerte, die jeweils `true` sind: `restore_positions` speichert und stellt geeignete Deckpositionen wieder her, `carry_objects` erlaubt unterstützten Bodenobjekten das Mitfahren, `inherit_momentum` übergibt geeigneten Entitäten beim Verlassen des Decks dessen Bewegung, und `mounted_decorations` erlaubt angebundene Bilderrahmen und Gemälde. Diese Optionen wirken bei einem verfügbaren und freigegebenen Strukturdienst. Die Beta für 1.16.5 besitzt keine entsprechende vollständige Deck- und Maschinenraumtechnik.

Auf **NeoForge** begrenzen `structure_engine.max_blocks_per_structure`, `max_bodies_per_dimension` und `max_ships_on_server` Rumpfgröße, Strukturen je Dimension und Schiffe im Server. Die Standardwerte liegen bei 4.096 Blöcken beziehungsweise 256 Reservierungen je Dimension und Server. Niedrigere Grenzen lassen vorhandene Rümpfe gespeichert. Eine zulässige Integration kann für eigene Schiffe Ausnahmen anfordern. Dazu muss ihre ID in `structure_engine.ship_limit_exempt_mods` stehen.

```toml
[api_activation]
automatic_activation_enabled = true
denied_mods = []
force_disabled_features = ["SHIP_BUILDING"]
```

Das Beispiel sperrt den Dienst zum Bauen an Bord. `denied_mods` blockiert automatische Anfragen der angegebenen Mod-IDs. `force_disabled_features` hat auch bei manueller Freigabe Vorrang. Ein gesperrter `STRUCTURE_ENGINE`-Dienst blockiert abhängige Strukturdienste. Anforderungen gelten pro laufender Installation. Der Betreiber behält die Kontrolle über seinen Server. [API-Freigaben für Entwickler](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/API#nur-die-ben%C3%B6tigten-dienste-anfordern)

## Zeitprofile

| Profil | Chunkbezogene Aktionen bei Standardbasis | Andere sichtbare Änderungen |
| --- | --- | --- |
| `safe` | 4.000 aktive Ticks und 200 Sekunden | 60 Sekunden |
| `balanced` | 2.000 aktive Ticks und 100 Sekunden | 30 Sekunden |
| `aggressive` | 1.000 aktive Ticks und 50 Sekunden | 15 Sekunden |

Für Chunk-Aktionen müssen beide Grenzen erfüllt sein. Das Profil skaliert die konfigurierten Zeitbasen. Die Dauer der FPS-Bestätigung bleibt separat. Sicherheitsbedingtes Wiederanzeigen und Wiederherstellen kann sofort erfolgen. Die nächste automatische Entlastung wartet wieder auf den Mindestabstand.

Der Client wählt `performance.client.visual_change_cooldown.profile`. Für die Sichtweite kann `adjustment_interval_ticks` zusätzlich gelten. Der Server wählt `better_worldgen.visual_change_cooldown.profile`. `minimum_state_change_interval_ticks` unter dem Scheduler und `minimum_action_interval_ticks` unter der Chunk-Entlastung bestimmen die jeweiligen Tickbasen.

### Ältere Einträge

In erzeugten TOMLs können ältere oder vorbereitete Schlüssel auftauchen. Die automatische Sichtweitenanpassung von FrameGuard läuft auf dem Client. Das optionale Speicherbudget hat den eigenen Abschnitt `[better_worldgen.autosave_budget]`. `structure_spacing_guard` kann als vorbereiteter Eintrag erscheinen. Das reguläre FPS-Limit stellst du in den Minecraft-Videooptionen ein. Die hier dokumentierte Sichtweitenautomatik verwendet eigene FPS-Schwellen.

[Blacklist](Blacklist) · [Zur Startseite](Home)
