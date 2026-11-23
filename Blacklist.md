# Blacklist und Kompatibilitätsausnahmen

Die Datei `config/frameguard/frameguard-blacklist.toml` gehört zur jeweiligen FrameGuard-Installation. Eine Client-Ausnahme für die Darstellung muss im betroffenen Clientprofil stehen. Eine Ausnahme für Server-Cleanup oder Item-Banns gehört auf den Server. Im Einzelspieler nutzen beide Teile dieselbe Installation.

Unter **Mods → FrameGuard → Konfigurieren → frameguard-blacklist.toml** kannst du die lokale Datei auch im Spiel bearbeiten. Für eine Regel auf einem dedizierten Server muss der Betreiber dessen Blacklist ändern. [Dateiauswahl und Geltungsbereich](Konfiguration)

Eine Registry-ID hat die Form `namespace:pfad`, beispielsweise `minecraft:diamond`. Namen im Spiel, Übersetzungen und Dateinamen einer Mod-JAR können von Registry-IDs abweichen. Achte darauf, ob du einen Block, eine Block-Entity, eine Entity, ein Item oder einen Partikeltyp eintragen willst.

| Was soll geschützt werden? | Bereich und Schlüssel |
| --- | --- |
| Inhalte eines ganzen Mods in angebundenen ID-basierten Systemen | `[global].ignored_mod_namespaces` |
| Eine Dimension, etwa für Serveroptimierungen, Chunk-Diagnose und ausgewählte Clientregeln | `[global].ignored_dimensions` |
| Ein Item vor allen angeschlossenen FrameGuard-Item-Systemen | `[global].protected_item_types` |
| Eine Entity bei Entity Render Guard und Wandverdeckung | `[entity_render_guard].always_render_entity_types` oder `always_render_namespaces` |
| Eine Entity vor serverseitigem Cramming | `[entity_cramming_guard].protected_entity_types` oder `protected_namespaces` |
| Eine Block-Entity bei der Wandverdeckung | `[client_visibility].always_render_block_entity_types` |
| Ein Partikeltyp vor dem dekorativen Filter und bei `minecraft:smoke` auch vor dem TNT-Rauchfilter | `[client_visibility].always_visible_particle_types` |
| Ein Block, der in FrameGuards Prüfung keine undurchsichtige Wand bilden soll | `[client_visibility].never_occluding_blocks` |
| Ein Boden-Item vor Merge, Cleanup und FrameGuards zusätzlicher Explosionsdrop-Bündelung | `[ground_items].protected_item_types` oder `protected_namespaces` |
| Ein Item vor dem Item-Ban-System | `[item_ban].protected_item_types` oder `protected_namespaces` |
| Eine Block-Entity bei unterstützter Truhendarstellung, Trichteroptimierung und Wandverdeckung | `[storage_optimizations].protected_block_entity_types` oder `protected_block_entity_namespaces` |
| Itemrahmen mit einem bestimmten Inhalt über den normalen Renderer zeichnen | `[storage_optimizations].vanilla_item_frame_renderer_for_items` |
| Einem TNT-Quelltyp die normale Verarbeitung ohne die neueren TNT-Eingriffe erhalten | `[tnt].protected_entity_types` oder `protected_namespaces` |
| Einen platzierten Block von einer neuen Übernahme in ein FrameGuard-Schiff ausschließen | `[structure_transfer].protected_blocks` |

Für dauerhaft geladene Chunks kann `ignored_mod_namespaces` auch den bekannten Inhaber eines Mod-Tickets schützen. Verwende dafür die tatsächliche Mod-ID des Ticket-Inhabers. Eine Ausnahme für die ganze Dimension ist breiter. Der Renderer- oder Item-Namespace ist nicht zwangsläufig der Inhaber des Tickets.

## Beispiel für ein Mod-Fahrzeug

Ergänze die tatsächlich registrierte ID in der vorhandenen Liste unter `[entity_render_guard]`. Dieses Beispiel verwendet absichtlich eine Platzhalter-ID.

```toml
[entity_render_guard]
always_render_entity_types = ["minecraft:player", "minecraft:ender_dragon", "minecraft:wither", "examplemod:ship"]
```

Wenn eine separate Block-Entity das sichtbare Modell zeichnet, ergänze stattdessen oder zusätzlich deren Block-Entity-Typ unter `[client_visibility].always_render_block_entity_types`. Für ein als unsichtbare Hülle verwendetes Mod-Blockmodell ist `never_occluding_blocks` der passende Test. Eine FrameGuard-Ausnahme bewirkt, dass FrameGuard diese Darstellung in Ruhe lässt. Sichtregeln von Minecraft, vom Fahrzeug-Mod und anderen Renderern gelten weiterhin.

## Einen Block am ursprünglichen Standort behalten

Ein Chunkloader oder ein an Weltkoordinaten gebundener Maschinencontroller soll beim Zusammenbau eines FrameGuard-Schiffs am Standort bleiben. Ergänze dafür seine **Block-ID** auf dem Server. Ersetze die Platzhalter durch tatsächlich registrierte IDs und behalte bestehende Einträge.

```toml
[structure_transfer]
protected_blocks = ["examplemod:chunk_loader", "examplemod:network_controller"]
```

Ein Zusammenbau, der einen geschützten Block enthält, wird abgewiesen. Der Spieler oder die Integration muss die Blockauswahl ändern. Die Regel greift auch dann, wenn ein Add-on die Maschinenfamilie als übertragbar registriert hat. Sie betrifft neue Übernahmen. Für die Sichtbarkeit oder den Betrieb einer bereits gespeicherten Konstruktion gelten die jeweiligen eigenen Regeln. [Struktur-API für Integrationen](API)

## Dateien von der Diagnose ausnehmen

| Schlüssel unter `[log_processing]` | Wirkung |
| --- | --- |
| `scan_vanilla_files_only` | Standardmäßig `true`. Der Analysebereich orientiert sich an der vorgesehenen Positivliste. |
| `allowed_vanilla_scan_paths` | Standardmäßig `logs/latest.log`, `logs/debug.log` und `crash-reports/*.txt`. Der Exporter arbeitet mit fest vorgesehenen Quellen. Die Liste macht ihn zu keinem Scanner für beliebige Mod-Ordner. |
| `never_scan_paths` | Blockiert die Analyse des Pfades. Wenn Rohdateien erlaubt sind, wird ihre Aufnahme separat geprüft. |
| `never_export_paths` | Schließt die Quelle vom Diagnosearchiv aus, einschließlich der Analyse aus dieser Quelle. |

Muster sind relativ zum Minecraft-Spielordner. `*` steht für beliebig viele Zeichen innerhalb einer Pfadkomponente, `?` für ein einzelnes Zeichen und `**` kann auch mehrere Verzeichnisebenen abdecken. Verwende beispielsweise `crash-reports/private-*.txt` und behalte die vorhandenen Standardeinträge. Für vertrauliche Dateien, die weder gelesen noch im ZIP enthalten sein sollen, ergänze beide Sperrlisten. Logzeilen, die ein anderer Mod bereits nach `logs/latest.log` geschrieben hat, sind Inhalt dieser Logdatei.

## Automatische Einträge anderer Mods steuern

```toml
[api]
allow_mod_registrations = true
log_registrations = true
allowed_mod_ids = ["examplemod"]
blocked_mod_ids = []
```

Das Beispiel erlaubt API-Einträge von `examplemod`. Eine leere `allowed_mod_ids` lässt alle gültigen, nicht gesperrten Mod-IDs zu. `blocked_mod_ids` hat Vorrang. Mit `allow_mod_registrations = false` werden neue Registrierungen abgelehnt und bereits gespeicherte Laufzeit-Einträge wirken unter dieser Richtlinie nicht. Manuelle TOML-Regeln gelten weiterhin.

Bei einem früh beim Start nachgeholten Crash-Export können Entwicklerregistrierungen noch fehlen. Trage dauerhaft benötigte Dateiausnahmen vor dem Start manuell ein. Bei der Aktualisierung auf 0.6.0 erzeugt FrameGuard seine eigenen TOML-Dateien neu. Sichere die bisherigen Ausnahmen vor dem ersten Start und übernimm weiterhin benötigte Regeln in die neue Datei.

Die Blacklist-Registrierung und die automatische Aktivierung benötigter Schiffsdienste haben getrennte Schalter. Für Schiffsdienste ist `[api_activation]` in der Server-TOML zuständig. [API-Freigaben](Konfiguration)

[API für Mod-Entwickler](API) · [Diagnose und Fehlerbehebung](Fehlerbehebung) · [Zur Startseite](Home)
