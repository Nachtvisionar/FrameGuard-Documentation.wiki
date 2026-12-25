# Diagnose und Fehlerbehebung

## In welcher Schicht tritt das Problem auf?

| Symptom | Nächster Vergleich |
| --- | --- |
| Bild stockt, Welt reagiert normal | Framezeiten, 1% Lows, Shader, Partikel, Entitymenge und Chunk-Uploads auf dem Client. |
| Blockabbau, Mobs oder Maschinen verzögern sich | TPS und Tickzeiten im Server-Log. Prüfe neue Weltgenerierung, Chunks, Farmen, Maschinen und Chunkloader. |
| Bewegung springt bei guten FPS und TPS zurück | Ping und Verbindung messen. Vergleiche einen anderen Server oder eine lokale Welt. |
| Items, Rahmen oder ein Fahrzeug verschwinden | Prüfe zuerst, ob nur der Client das Objekt ausblendet. Für Boden-Items kontrolliere zusätzlich Cleanup und Item-Banns. |

## Häufige Probleme

### Minecraft startet mit der Mod nicht

Prüfe Minecraft, Mindestversion des Modloaders und Java. Im aktiven `mods`-Ordner gehört genau eine passende FrameGuard-Datei. Bei `DRM verletzt` steht der Grund in der Meldung. Öffne in CurseForge die Minecraft-Einstellungen und kontrolliere den angegebenen Minecraft-Modding-Ordner, wenn FrameGuard das Profil nicht erkennt. [Integrität und Herkunft](#herkunft-eines-offiziellen-builds-pr%C3%BCfen)

### Der Server verlangt eine neuere FrameGuard-Version

Ein aktueller FrameGuard-Server verlangt bei installiertem FrameGuard eine offiziell signierte passende Ausgabe ab `0.6.6`, für Forge 1.16.5 ab `0.6.6-beta.1`. Aktualisiere das Profil. Wer FrameGuard entfernen kann und nur an einem Server mit freiwilliger Installation spielt, kann auch ohne die Mod beitreten. Wenn eine aktuelle Installation abgelehnt wird, prüfe die passende Moddatei und das Server-Log. Sind nur Server-TPS oder Schiffsbedienung betroffen, prüfe die auf beiden Seiten unterstützten Funktionen und die Freigabe des Servers. [Serverregeln](Serverbetrieb#mehrspieler-und-zugang)

### Das HUD fehlt oder zeigt N/A

Prüfe `F9`, die Minecraft-Tastenbelegung, `hud_state.hud_enabled`, Position und sichtbare Werte. Wechsle mit `F10` in Advanced oder Debug. TPS benötigen die aktive Server-Synchronisierung und einen kompatiblen Kanal. Bei reiner Clientinstallation bleiben lokale Werte verfügbar. Manche Systeme geben einzelne Hardwarewerte nicht an Java weiter.

### Die Sichtweite ändert sich oder kehrt zu langsam zurück

Prüfe die tatsächlichen FPS, das Renderlimit, VSync und das gewählte Zeitprofil. Das Standardprofil wartet auf stabile FPS, genügend aktive Ticks und die Echtzeitgrenze. Öffne [Persönliche Sichtweite](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Spieler#pers%C3%B6nliche-sichtweite-einstellen), wenn du die Automatik ausschalten möchtest. Bei nachladenden Chunks helfen zusätzlich der Vergleich von Server-TPS, Ping und Weltgenerierung sowie ein Blick auf das Chunk-Upload-Budget.

### Shaderpack fehlt oder die Grafik bleibt gleich

Prüfe, ob die ZIP unverändert im `shaderpacks/`-Ordner des laufenden Profils liegt. Aktualisiere die Liste, wähle das Pack und klicke auf **Übernehmen**. Prüfe den Status in einer geladenen Welt. Wähle **Schnell** oder **Schön** für den FrameGuard-Renderer. Teste bei Wasser-, Transparenz- oder Startproblemen dieselbe Szene mit ausgeschaltetem FrameGuard-Shader und anschließend mit einem bekannten Referenzpack. Benenne in einem Fehlerbericht das exakte Pack, seine Version und andere aktive Renderer.

### Lagerhistorie bleibt leer oder ein Weltbefehl fehlt

- **Befehl fehlt.** Prüfe, ob FrameGuard auf dem Server geladen ist, welches Modul den Befehl registriert und welche OP-Stufe erforderlich ist.
- **Ein Chunk-Reset hängt.** `/frameguard chunk cancel force` erzwingt den Abbruch. Die Frist von 60 Sekunden gilt je verarbeitetem Chunk. Für einen Ersatzauftrag gibt es `/frameguard chunk reset force` mit eigener Vorschau und Bestätigung. Siehe [Chunk-Reset](Serverbetrieb#chunk-neu-generieren-oder-wiederherstellen).
- **Historie bleibt leer.** Prüfe die Aufnahme unter `[container_history]`, den platzierten Behälter, die Dimension und eine konkrete Spieleraktion seit Aktivierung der Historie. Automatische Transporte zählen dort nicht.

### Ein Schiff fehlt in der Liste oder lässt sich nicht heranholen

- **Schiff lässt sich nicht finden oder holen.** Verwende den Zweig für FrameGuard-Strukturen oder Sable. Prüfe UUID, Dimension, Besetzung, Verbund und Zielplatz.

| Welches Schiff? | Liste | Freigaben in der Server-TOML |
| --- | --- | --- |
| FrameGuard-Schiff, Forge | `/frameguard ship list` | Unter `[world_tools]` den Schalter `ship_admin_enabled` aktivieren. Die Struktur-Engine muss manuell oder durch eine erlaubte Integration aktiv sein. |
| FrameGuard-Schiff, NeoForge | `/frameguard structure list` | Dieselben Freigaben wie auf Forge. |
| Aeronautics-/Sable-Schiff, NeoForge | `/frameguard ship list` | Passende Aeronautics-/Sable-Installation. Automatische Freigabe über `ship_commands_auto_with_aeronautics` oder manuell über `aeronautics_enabled`. |

Die Liste der FrameGuard-Schiffe umfasst registrierte und erfolgreich importierte Strukturen, auch wenn ihre Gelände-Chunks entladen sind. Drücke hinter `bring ` oder `delete ` die Tabulatortaste, um die UUID zu ergänzen. Auflisten benötigt OP 2, Heranholen OP 3, Löschen OP 4. Zum Heranholen eines FrameGuard-Schiffes muss der Spieler in derselben Dimension stehen. Prüfe freie Zielfläche, Besatzung, Verbindungen und die maximale Ausdehnung von 128 Blöcken je Achse. Zeigt die Löschvorschau einen abgelaufenen Code, fordere die Vorschau für genau diese UUID erneut an. [Befehle und Bestätigung](Serverbetrieb)

### Eine Maschine arbeitet an Land, aber nicht an Bord

- **Maschine arbeitet nur an Land.** Prüfe den nativen Maschinenbereich, den Integrationsadapter, Blocktyp, Freigaben, Maschinenzeit sowie die Ladeansprüche. Deckdarstellung, Interaktion und Maschinenticks können getrennt aktiv sein.

### Eine Entity, ein Schiff oder ein Effekt verschwindet

- **Blöcke, Effekte oder Fahrzeuge fehlen.** Prüfe `structure_rendering`, den passenden Renderkanal, Entity Render Guard, Wandverdeckung, Partikelregeln und Blacklist. Vergleiche nach Änderung einer einzigen Funktion.
- **Eine Vanilla-Truhe ist in der Welt unsichtbar.** Vergleiche die Szene mit ausgeschaltetem `performance.client.static_storage_rendering` und nenne weitere Renderer oder Ressourcenpakete im Fehlerbericht.

### Wenn eine Truhe falsch herum öffnet

0.6.6 korrigiert die Öffnungsrichtung normaler Truhen, Redstone-Truhen, Doppeltruhen und Endertruhen. Für Minecraft 1.16.5 gilt der Fix ab `0.6.6-beta.1`. Die beiden Forge-0.6.7-Versionen wurden mit 28 Kisten-Ausrichtungsvarianten nachgeprüft. In der Beta übernimmt Vanilla vom 24.–26. Dezember die Weihnachtsdarstellung normaler und Redstone-Truhen. Bleibt der Fehler sichtbar, teste dieselbe Ausrichtung mit ausgeschalteter statischer Lagerdarstellung und vergleiche die Kombination mit den übrigen Render-Mods. [Client-Einstellungen](Konfiguration#h%C3%A4ufige-client-einstellungen)

### Die Darstellung stockt bei vielen Blockänderungen

Vergleiche bei gleicher Sichtweite FPS und Framezeiten im HUD. Unter `[performance.client.chunk_render_scheduler]` lassen sich das Zeitbudget für synchrone Neuaufbauten, die Reaktion auf langsame Bilder und das gemeinsame Upload-Budget einstellen. [Einstellwerte](Konfiguration#chunk-rendering-und-framezeit)

### Der Server generiert neue Chunks zu langsam

Prüfe zunächst, ob nur erstmals erkundete Chunks betroffen sind. Schau in das Server-Log und nutze `/frameguard betterworldgen status`, `/frameguard blueprint status` sowie `/frameguard betterworldgen timings start` und `report`. Vergleiche gegebenenfalls mit `mode = "VANILLA"` unter `[better_worldgen.generation_workers]` beim nächsten Weltstart. Weniger als sechs für Java verfügbare logische Prozessoren führen automatisch zur Minecraft-Planung. WorldGen-Baupläne können bei knapper Heap-Reserve oder hoher Ticklast vorübergehend aufhören, neue Bereiche vorzubereiten.

Bei TerraBlender (Forge) 3.0.1.10 beziehungsweise TerraBlender (NeoForge) 4.1.0.8 prüfe das Log auf die Meldungen zur schnellen Auswahl von Oberflächenregeln und dem exakten Biom-Cache. Bei installiertem TerraBlenderFix bleibt dessen Oberflächenoptimierung zuständig. Für einen fairen Vergleich verwende denselben Seed und eine frische, identisch konfigurierte Welt je Test. [WorldGen-Einstellungen](Konfiguration#server-einstellungen)

### Create startet nicht oder meldet fehlende Registrierung

Für Create 6.0.10 auf NeoForge 1.21.1 aktiviert FrameGuard passende Schutzfunktionen für parallele Registrierungen. Ein bisher bekannter Fehler betraf unter anderem einen fehlenden Schokoladeneimer. In der jeweiligen Client- oder dedizierten Server-TOML steht `[compatibility.create_registration]` mit `guard_parallel_registrations` und `limit_mod_loading_threads`, beide standardmäßig `true`. Kontrolliere im Log, ob die Startkorrektur aktiv wurde. Die Änderung der Mod-Lade-Threads gilt für den nächsten Start. Bei abweichenden Create-Versionen oder technischen Fehlern sind genaue Modversionen und der Crashbericht entscheidend. [NeoForge-Startschutz für Create](Konfiguration#neoforge-startschutz-für-create)

### Der Server stürzt beim CROWNS-Wärmetauscher ab

Auf **NeoForge** greift der automatische Wärmetauscher-Fix für **Create: CROWNS 2.2.5**. Prüfe im Server-Log `CROWNS-Kompatibilität aktiv` und in der Server-TOML `[compatibility.crowns].auto_fix_heat_exchanger`. Standard ist `true`. Starte den Server nach einer Änderung neu. Bei einem anderen CROWNS-Stand oder einem fortbestehenden Absturz helfen die genaue Modversion und der aktuelle Crashbericht.

### Items fehlen oder eine Farm pausiert

- **Ein Item fehlt dauerhaft.** Prüfe den Bann, Boden-Item-Cleanup, Cramming, den Spieler-Drop-Schutz und andere Mods mit Entfernungsregeln.

### Viele Lastmeldungen oder eine Farm stoppt

Vergleiche bei regionalen Warnungen die gemessene Ursache vor Ort. Den Teleport-Link können OPs ab Stufe 2 benutzen. Nur die Chat-Ausgabe steuerst du mit `/frameguard warnings disable` oder für einen Typ mit `/frameguard warnings set <Typ> false`. Nach einem unerwarteten Prozessabbruch prüfe, ob FrameGuard `better_worldgen.forced_chunk_relief.temporary_unload` beim Start ausgeschaltet hat. Bei installiertem Create pausiert die Boden-Item-Zusammenführung automatisch. [Serverbetrieb](Serverbetrieb)

### Eine Einstellung oder API-Regel greift nicht

Prüfe die richtige Datei im betroffenen Profil, gültige TOML-Syntax, den übergeordneten Schalter und einen vollständigen Neustart. Prüfe nach einem Update, welche Werte übernommen wurden. Die Regeln unterscheiden sich zwischen [NeoForge und Forge](Konfiguration#dateien-von-hand-bearbeiten-und-aktualisieren). Öffne im Spiel **Mods → FrameGuard → Konfigurieren** und kontrolliere, welche Datei du bearbeitest. Eine auf einem fremden Server im eigenen Menü bearbeitete Server-TOML gehört weiter zu deiner lokalen Installation. Für Blacklist-Registrierungen prüfe die Mod-ID-Freigabe der Blacklist, das Rückgabeergebnis und die Registry-ID. Bei Funktionen einer Struktur-Integration prüfe die gemeldeten Anforderungen und Sperrgründe in der Übersicht im Konfigurationsmenü. [Konfiguration](Konfiguration) · [API](API)

## Diagnose-ZIP erstellen und lesen

Führe im Client-Chat `/frameguard exportlogs` aus. FrameGuard erstellt die ZIP im Hintergrund unter `frameguard-exports/` im Spielordner. `keep_only_latest_zip = true` aktualisiert standardmäßig `FrameGuard_logs_latest.zip`. Mit ausgeschaltetem Schalter werden getrennte Archive erzeugt.

1. Öffne `analysis/summary.txt` für berücksichtigte Quellen, übersprungene Dateien und erreichte Grenzen.
2. Lies gefilterte Dateien wie `analysis/important_latest.log`, `analysis/important_debug.log` oder Crash-Ausschnitte, sofern sie im Archiv vorhanden sind.
3. `[log_export].include_raw_files` ist standardmäßig `false`. Die Blacklist und Exportgrenzen wirken weiter. Bei aktiviertem automatischem Crash-Export kann FrameGuard einen erfassten Absturz beim nächsten geeigneten Start auswerten. Ein früher Startfehler oder harter Prozessabbruch kann die Erfassung verhindern.
4. Prüfe die ZIP vor dem Teilen auf Spielernamen, Serveradressen, Dateipfade, Tokens und private Config-Werte. FrameGuard erstellt die ZIP lokal. Für Probleme eines dedizierten Servers brauchst du zusätzlich den relevanten Ausschnitt aus dessen Server-Log.

### Was gehört in einen Fehlerbericht?

Ein Fehlerbericht sollte Minecraft-, Java-, Loader- und FrameGuard-Version, Modpack-Version, Zeitpunkt, beobachtetes Verhalten und Schritte zum Nachstellen enthalten. Nenne die betroffene Config-Option und das Ergebnis eines Vergleichslaufs. Für Chunk-Probleme helfen gegebenenfalls `/frameguard betterworldgen status` und `top`. [Projekt-Support auf Discord](https://discord.gg/hH7mPYR9vG)

## Herkunft eines offiziellen Builds prüfen

Die aktuellen signierten Dateien prüfen beim Start ihre Signatur und Build-Version. Der Client muss sich in einer zum Spiel und Modloader passenden CurseForge-Instanz befinden. Bei einem eigenen CurseForge-Speicherort muss der in CurseForge eingestellte Minecraft-Modding-Ordner zur aktiven Instanz passen. Dedizierte Server laden die signierte Datei aus ihrem eigenen `mods`-Ordner.

`/frameguard version` zeigt auf dem Server die geprüfte Ausgabe an. Auf Forge 1.20.1 und NeoForge zeigt `/frameguard authenticity` zusätzlich den intern erkannten Signaturstatus. Steht ein passender offizieller Verifier zur Verfügung, gib ihm die unveränderte Moddatei und den öffentlichen Fingerabdruck aus einem offiziellen Projektkanal. Eine bestätigte Datei meldet `VERIFIED`.

```text
java -jar frameguard-release-verifier.jar frameguard-0.6.7-neoforge-1.21.1.jar <öffentlicher-Fingerabdruck>
```

Setze für Forge 1.20.1 `frameguard-0.6.7-forge-1.20.1.jar` ein. Für Forge 1.16.5 gilt `frameguard-0.6.7-beta.1-forge-1.16.5.jar`. Vergleiche einen SHA-256-Wert immer mit dem Wert für genau die jeweilige Datei. Die signierten Freigabedateien von 0.6.7 wurden mit den folgenden Prüfsummen verifiziert.

| Datei | SHA-256 |
| --- | --- |
| `frameguard-0.6.7-forge-1.20.1.jar` | `d0aaa8419ac7429b6ffb01eb2ded7cadf810625353208f43b156b3013a1f4390` |
| `frameguard-0.6.7-neoforge-1.21.1.jar` | `4f397ce3be3df082d3279eadabb2bc9e32ce34bb43e05813b8e2260f3aef541d` |
| `frameguard-0.6.7-beta.1-forge-1.16.5.jar` | `4b4ff262eb8683f6c5a68a1a10c8166457f3e19814f7e1f1bff005ee6a6673e1` |

[Offizielle Dateien](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

Die NeoForge-Ausgabe enthält unter `META-INF/FRAMEGUARD-AI-NOTICE.txt` einen Hinweis zur Rückentwicklung und zur schriftlichen Freigabe. Für öffentliche Schnittstellen und Weitergabe gelten die jeweiligen Lizenzabschnitte. [FrameGuard Software License](https://www.curseforge.com/minecraft/mc-mods/frameguard/license)
