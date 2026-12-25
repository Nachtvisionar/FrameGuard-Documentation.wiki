# Blacklist und Kompatibilitätsausnahmen

Bearbeite `config/frameguard/frameguard-blacklist.toml` auf der Seite, auf der die betroffene Funktion läuft. Renderausnahmen gehören in das Clientprofil. Ausnahmen für Cleanup, Item-Banns, Chunk-Tickets oder Schiffsübernahme gehören auf den Server. Eine Registry-ID hat die Form `namespace:pfad`. Verwende die tatsächlich registrierte ID für Item, Block, Entity, Block-Entity oder Partikeltyp.

| Was möchtest du ausnehmen? | Abschnitt und Schlüssel |
| --- | --- |
| Inhalte eines ganzen Mods | `[global].ignored_mod_namespaces` |
| Eine Dimension | `[global].ignored_dimensions` |
| Ein Item in angebundenen Item-Systemen | `[global].protected_item_types` |
| Eine Entity bei Render Guard und Wandverdeckung | `[entity_render_guard].always_render_entity_types` oder `always_render_namespaces` |
| Eine Entity beim serverseitigen Cramming | `[entity_cramming_guard].protected_entity_types` oder `protected_namespaces` |
| Einen Mob-Typ beim Stapeln an derselben Blockposition | `[mob_stacking].protected_entity_types` oder `protected_namespaces` |
| Eine Block-Entity bei der Wandverdeckung | `[client_visibility].always_render_block_entity_types` |
| Einen Partikeltyp bei dekorativen Filtern | `[client_visibility].always_visible_particle_types` |
| Einen Block als Sichtbarriere bei FrameGuards Verdeckungsprüfung | `[client_visibility].never_occluding_blocks` |
| Ein Item als Boden-Entity beim Merge, Cleanup und bei der Drop-Bündelung | `[ground_items].protected_item_types` oder `protected_namespaces` |
| Ein Item beim Bann | `[item_ban].protected_item_types` oder `protected_namespaces` |
| Einen Typ bei Lager-, Trichter- und ausgewählten Renderoptimierungen | `[storage_optimizations].protected_block_entity_types` oder `protected_block_entity_namespaces` |
| Den Itemrahmen-Renderer für einen bestimmten Inhalt | `[storage_optimizations].vanilla_item_frame_renderer_for_items` |
| Einen TNT-Quelltyp | `[tnt].protected_entity_types` oder `protected_namespaces` |
| Einen platzierten Block bei neuer Übernahme in ein Schiff | `[structure_transfer].protected_blocks` |

Für Minecraft 1.16.5 sind Regeln wirksam, wenn das zugehörige Modul in der Beta vorhanden ist. Die dort verfügbare Java-API und das Einrichten der Ausnahmen stehen auf der Seite [Forge-1.16.5-Beta](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Forge-1.16.5-Beta).

## Beispiel für ein Mod-Fahrzeug

Ergänze die tatsächliche ID in der vorhandenen Liste und behalte andere Einträge.

```toml
[entity_render_guard]
always_render_entity_types = ["minecraft:player", "minecraft:ender_dragon", "minecraft:wither", "examplemod:ship"]
```

Wenn eine Block-Entity das Fahrzeug zeichnet, betrifft die Ausnahme deren Typ unter `always_render_block_entity_types`. Eine Clientausnahme überlässt die Darstellung Minecraft und dem jeweiligen Fahrzeug- oder Rendering-Mod. Bei einem über Mod-Tickets geladenen Chunk kann `ignored_mod_namespaces` den bekannten Ticket-Inhaber schützen. Prüfe dessen echte Mod-ID. Der Namespace eines Blockmodells und der Inhaber des Tickets können verschieden sein.

## Einen Block am ursprünglichen Standort behalten

Um einen Chunkloader oder positionsabhängigen Maschinenblock am Standort zu behalten, ergänze seine Block-ID im vorhandenen Abschnitt.

```toml
[structure_transfer]
protected_blocks = ["examplemod:chunk_loader", "examplemod:network_controller"]
```

Eine Auswahl mit einem geschützten Block kann beim neuen Zusammenbau abgewiesen werden. Bereits gespeicherte Rümpfe behalten ihren Zustand.

## Dateien von der Diagnose ausnehmen

| Schlüssel unter `[log_processing]` | Geltung |
| --- | --- |
| `scan_vanilla_files_only` | Standard `true`. Die Analyse arbeitet mit vorgesehenen Log- und Crash-Quellen. |
| `allowed_vanilla_scan_paths` | Enthält standardmäßig `logs/latest.log`, `logs/debug.log` und `crash-reports/*.txt`. Diese Positivliste bestimmt zulässige Pfade im Rahmen der angebotenen Quellen. |
| `never_scan_paths` | Sperrt die Analyse eines Pfads. Für die Aufnahme der Rohdatei gilt die eigene Exportregel. |
| `never_export_paths` | Schließt die Quelle samt ihrer Analyse aus dem Diagnosepaket aus. |

Pfadmuster beziehen sich auf den Spielordner. `*` gilt innerhalb eines Pfadteils, `?` für ein Zeichen und `**` über Verzeichnisebenen hinweg. Wenn eine vertrauliche Datei weder analysiert noch ins ZIP aufgenommen werden soll, ergänze beide Sperrlisten. Meldungen, die ein anderer Mod bereits in `logs/latest.log` geschrieben hat, gehören zum Inhalt dieser Datei. [Diagnose und Datenschutz](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#diagnose-zip-erstellen-und-lesen)

## Automatische Einträge anderer Mods steuern

```toml
[api]
allow_mod_registrations = true
log_registrations = true
allowed_mod_ids = ["examplemod"]
blocked_mod_ids = []
```

Eine leere `allowed_mod_ids` lässt alle gültigen, nicht blockierten Mod-IDs zu. `blocked_mod_ids` hat Vorrang. `allow_mod_registrations = false` sperrt automatische Registrierungen und deren Wirkung unter der aktuellen Richtlinie. Manuelle Blacklist-Werte gelten weiter. Trage dauerhafte Diagnoseausnahmen vor dem Start manuell ein, damit sie auch bei einem früh nachgeholten Crash-Export vorhanden sind. Die automatische Freigabe von Schiffsmodulen läuft separat über `[api_activation]` in der Server-TOML. [Blacklist-API](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/API#kompatibilit%C3%A4tsausnahmen-mit-der-blacklist-api)

## Ausnahmen bei WorldGen und beweglichen Decks in 0.6.7

Bereits eingerichtete gültige Blacklist-Regeln werden beim Update übernommen. Die WorldGen-Baupläne und Worker werden in der Server-TOML eingestellt. Die Deckkontakt-API der modernen Ausgaben (`FrameGuardDecks`) erfüllt einen eigenständigen Zweck: Integrationen können zusätzliche geeignete Entity-Typen für das Mitfahren anmelden. Eine Render-Ausnahme in der Blacklist allein aktiviert keinen Deckdienst. Für die Modulfreigabe gelten weiterhin die serverseitige API-Richtlinie und die Einstellungen des Betreibers. [Deckkontakt und Hängedekoration](API#deckkontakt-und-hängedekoration)
