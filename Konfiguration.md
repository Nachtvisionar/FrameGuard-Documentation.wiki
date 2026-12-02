# Konfiguration von FrameGuard

## Welche Datei ist zuständig?

| Datei unter `config/frameguard/` | Zuständig für |
| --- | --- |
| `frameguard-client.toml` | HUD, Render- und Partikeloptimierungen, Sichtweite, Shader, Schiffsanzeige und lokalen Diagnoseexport |
| `frameguard-server.toml` | TPS, Serveroptimierungen, Item-Banns, Lagerhistorie, Weltwerkzeuge, Schiffstechnik und Integrationsfreigaben |
| `frameguard-blacklist.toml` | Ausnahmen, Pfade für die Diagnose, geschützte Block- und Itemtypen sowie Blacklist-Registrierungen |

### Einstellungen im Spiel bearbeiten

Öffne **Mods → FrameGuard → Konfigurieren** und wähle die Datei. Suche nach einer Option und lies Beschreibung, Standard und Wertebereich. **Speichern** übernimmt die Auswahl, **Abbrechen** verwirft offene Änderungen. Der Menüeintrag **API-Anforderungen anderer Mods** zeigt, welche Strukturdienste andere Mods angefordert haben. Das Menü ändert die lokale Installation. Bei einem entfernten Server verwaltet dessen Betreiber die Serverdateien.

### Dateien von Hand bearbeiten und aktualisieren

Beende Minecraft oder den Server für manuelle Änderungen. Sichere den Ordner `config/frameguard/`. Editiere vorhandene Abschnitte und verwende gültige TOML-Listen, Zeichenketten oder boolesche Werte. Die erzeugten Dateien dokumentieren weitere Wertebereiche und Einheiten. Starte die Instanz nach der Änderung neu, wenn ein Modul seine Einstellung beim Laden übernimmt.

- **NeoForge 0.6.3** behält gültige Werte der Client-, Server- und Blacklist-Datei. Neue Schlüssel erhalten Standardwerte. Bekannte alte Einträge können an eine neue Stelle übernommen werden. Ungültige oder nicht mehr unterstützte Werte werden einzeln korrigiert oder entfernt. Ist die ganze Datei unlesbar, legt FrameGuard eine Kopie des Originals im Config-Ordner ab und erzeugt eine gültige Datei.
- **Forge 0.6.1** verwendet beim Versionswechsel noch das frühere Verfahren. Eigene Werte wie Item-Banns, Grenzwerte und Blacklist-Regeln können durch Standardwerte ersetzt werden. Übernimm sie aus deiner Sicherung in die neuen Dateien.

Der Versionsmarker `frameguard-config-version.txt` wird von FrameGuard verwaltet. Übertrage nach einem Update nur Werte, die du tatsächlich weiterverwenden möchtest, und prüfe das Log auf Hinweise zur Migration.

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
| `[performance.client.occlusion_culling]` | Vollständig verdeckte Renderobjekte überspringen, Prüfzeit und Nahbereich begrenzen. Modded Typen bleiben standardmäßig aus dieser Prüfung ausgenommen. |
| `[performance.client.static_storage_rendering]` | Geeignete geschlossene Truhen und Itemrahmen statisch darstellen. Aktive Truhen können weiter animieren. Vanilla-Renderer für Karten und modded Rahmeninhalte sind separat einstellbar. |
| `[performance.client.particle_budget]`, `[performance.client.tnt_smoke]` | Ausgewählte dekorative Partikel sowie TNT-Rauch nach Dichte und Entfernung begrenzen. |
| `[performance.client.chunk_render_scheduler]` | Upload fertiger Chunk-Geometrie über Frames verteilen. `adaptive_budget` koppelt das Budget an die Darstellungsleistung. |
| `[performance.client.optimization_status].show_in_hud` | Im erweiterten HUD den Status der Clientoptimierungen anzeigen. |
| `[performance.client.experimental_shaders].terrain_pack` | Dateiname der ausgewählten ZIP. `""` lässt FrameGuards Shader-Renderer aus. `adaptive_water_reflections` steuert die adaptive Wasserreflexion. |
| `[structure_rendering]`, `[structure_targeting]` | Sichtbare Schiffe, spezielle Block-Entity-Renderer und Zielmarkierung einstellen. |
| `[log_export]`, `[crash_export]` | Lokale Diagnosepakete und optionalen Crash-Export einstellen. |

Wandverdeckung betrifft die Darstellung. Die Weltblöcke und Entities bleiben geladen und der Server simuliert sie weiter. Wenn ein Prüfbudget ausgeschöpft ist, kann FrameGuard unklare Objekte sichtbar lassen. Block-Entities, Partikel und Fahrzeuge lassen sich gezielt über die [Blacklist](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Blacklist) schützen.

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
| `[commands].permission_level` | Standard `3`, Bereich `0` bis `4`. |
| `[container_history]` | Aufzeichnung ein- oder ausschalten und Zugriff zwischen OP-Stufe 2 und 4 setzen. |
| `[item_ban].banned_items` | Liste konkreter Item-IDs. `[item_ban].enabled` schaltet das System. |
| `[performance]` | Hauptschalter und Serverprofil für angeschlossene Optimierungen. |
| `[performance.server.xp_orb_merge]`, `[performance.server.ground_item_merge]` | Radius, Intervall und Arbeitsbudgets für Erfahrung und Boden-Items. |
| `[performance.server.ground_item_cleanup]`, `[performance.server.entity_cramming_guard]` | Entfernung, Warnungen und passende Grenzwerte konfigurieren. |
| `[performance.server.hopper_optimizer]`, `[performance.server.tnt_optimization]`, `[performance.server.explosion_drops]` | Schalter und Budgets für Trichter, TNT und Drop-Bündelung. |
| `[better_worldgen.diagnostics]`, `[better_worldgen.scheduler]`, `[better_worldgen.chunk_delivery]` | Diagnose, Laststeuerung und Chunk-Versand separat steuern. |
| `[better_worldgen.forced_chunk_relief]` | `safe_pause = true`, `temporary_unload = false` und Spielerschutzbereich für geeignete Chunk-Tickets. |
| `[world_tools]` | Chunk-Reset und optionale Admin-Schalter für Schiffe. |

### Schiffe und Funktionsfreigaben

Die Struktur-Engine ist manuell standardmäßig aus. Typische Serveroptionen sind `structure_engine.enabled`, `overlap_hold_enabled`, `passenger_decks_enabled`, `transfers_enabled`, `sublevels_enabled`, `native_spaces.enabled` und `block_use.building_enabled`. Forge und NeoForge können sich im Umfang der verfügbaren Module unterscheiden.

Auf **NeoForge 0.6.3** begrenzen `structure_engine.max_blocks_per_structure`, `max_bodies_per_dimension` und `max_ships_on_server` Rumpfgröße, Strukturen je Dimension und Schiffe im Server. Die Standardwerte liegen bei 4.096 Blöcken beziehungsweise 256 Reservierungen je Dimension und Server. Niedrigere Grenzen lassen vorhandene Rümpfe gespeichert. Eine zulässige Integration kann für eigene Schiffe Ausnahmen anfordern. Dazu muss ihre ID in `structure_engine.ship_limit_exempt_mods` stehen.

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

In erzeugten TOMLs können ältere oder vorbereitete Schlüssel auftauchen. Die automatische Sichtweitenanpassung von FrameGuard läuft auf dem Client. Die Statusfelder `chunk_save_optimizer` und `structure_spacing_guard` stehen für vorbereitete Bereiche. Das reguläre FPS-Limit stellst du in den Minecraft-Videooptionen ein. Die hier dokumentierte Sichtweitenautomatik verwendet eigene FPS-Schwellen.

[Blacklist](Blacklist) · [Zur Startseite](Home)
