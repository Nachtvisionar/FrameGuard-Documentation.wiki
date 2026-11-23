# Diagnose und Fehlerbehebung

## In welcher Schicht tritt das Problem auf?

| Symptom | Zuerst prüfen |
| --- | --- |
| Bild ruckelt, Interaktionen reagieren normal | FPS, Framezeit, P99, 1% Low FPS, Shader und Renderdistanz im Client |
| Blöcke, Mobs, Redstone oder Maschinen reagieren verzögert | Server-TPS, MSPT, belastete Dimensionen und Server-Log |
| Figuren springen zurück oder Interaktionen kommen verzögert an | Ping und Netzwerkbedingungen, danach TPS |
| In neuen Gebieten fehlen kurz Blöcke | Erstmalige Weltgenerierung, Chunk-Versand auf dem Server und Upload-Budget im Client getrennt vergleichen |
| Nur ein Modell oder Effekt fehlt | Betroffenen Typ und das zugehörige Rendering oder Partikelbudget isolieren |

Wiederhole den gleichen Ablauf mit denselben Einstellungen und schalte jeweils nur eine verdächtige FrameGuard-Funktion um. Verwende für Tests mit Item-Entfernung, TNT oder Chunkloadern eine Weltkopie.

## Häufige Probleme

### Minecraft startet mit der Mod nicht

Kontrolliere Edition, Minecraft-Version, Java und die Mindestversion des Modloaders in der [Versionsmatrix](Home). Prüfe, ob nur eine FrameGuard-Moddatei im aktiven `mods`-Ordner liegt. Lies die erste zum Absturz passende Fehlermeldung in `logs/latest.log` oder im Crash-Report. Ein späterer Folgefehler kann weniger aussagekräftig sein.

### Das HUD fehlt oder zeigt N/A

Prüfe, ob FrameGuard im **Clientprofil** installiert ist. Drücke F9 und kontrolliere Belegung, `hud_state.hud_enabled` sowie die HUD-Position. Mit F10 wechselst du die Modi. Für Server-TPS benötigt der Client eine kompatible Gegenstelle mit `[tps_sync].enabled = true`. Bei RAM, CPU oder GPU hängen verfügbare Messwerte von System und Umgebung ab. Prüfe `[debug_hud]`. [HUD-Anleitung](Spieler)

### Die Sichtweite ändert sich oder kehrt zu langsam zurück

Für eine feste Reichweite schalte `[performance.client.adaptive_view_distance].enabled` in der Client-Config aus. Prüfe für die Automatik das Zeitprofil, das FPS-Messfenster und die 40 aufeinanderfolgenden aktiven Ticks als Standard. Ein FPS-Limit oder VSync unter 55 FPS kann die Rückkehr zur eingestellten Reichweite verhindern. Das erweiterte HUD kann Wartegrund und Restzeit anzeigen. [Sichtweite einstellen](Spieler)

### Shaderpack fehlt oder die Grafik bleibt gleich

- Steht die ZIP im `shaderpacks`-Ordner des richtigen Profils? Öffne ihn über **FrameGuard-Shaderpacks → Shaderordner öffnen** und aktualisiere anschließend die Liste.
- Klicke nach der Auswahl auf **Übernehmen** und öffne eine Welt. Prüfe anschließend den Status im Shader-Menü. Warte bei **Shaderpack wird vorbereitet** kurz auf den ersten Renderdurchlauf.
- Zeigt der Status einen anderen Renderer an, verwende dessen Shader-Menü oder teste FrameGuard separat. Für den FrameGuard-Renderer muss `performance.client.enabled` aktiviert sein.
- Bei fehlerhaften Wasserreflexionen vergleiche dieselbe Szene mit ausgeschalteten **Adaptiven Wasserreflexionen**. Bei einem inkompatiblen Pack oder anhaltenden Darstellungsfehlern wähle **Aus** und prüfe `logs/latest.log`.

### Lagerhistorie bleibt leer oder ein Weltbefehl fehlt

Prüfe, ob FrameGuard auf dem Server läuft, die Funktion in der Server-Config aktiv ist und dein Konto die nötige OP-Stufe hat. Die Lagerhistorie erfasst unterstützte Spieleraktionen ab Beginn der Aufzeichnung. Bei Reset oder Undo starte die Vorschau erneut, wenn der Bestätigungscode abgelaufen ist. Für die Schiffsverwaltung richtet sich der Befehlsname nach dem Loader und dem Schiffssystem. [Befehle und Berechtigungen](Serverbetrieb)

### Ein Schiff fehlt in der Liste oder lässt sich nicht heranholen

| Welches Schiff? | Liste | Freigaben in der Server-TOML |
| --- | --- | --- |
| FrameGuard-Schiff, Forge | `/frameguard ship list` | Unter `[world_tools]` den Schalter `ship_admin_enabled` aktivieren. Die Struktur-Engine muss manuell oder durch eine erlaubte Integration aktiv sein. |
| FrameGuard-Schiff, NeoForge | `/frameguard structure list` | Dieselben Freigaben wie auf Forge. |
| Aeronautics-/Sable-Schiff, NeoForge | `/frameguard ship list` | Passende Aeronautics-/Sable-Installation und `aeronautics_enabled = true` unter `[world_tools]`. |

Die Liste der FrameGuard-Schiffe umfasst registrierte und erfolgreich importierte Strukturen, auch wenn ihre Gelände-Chunks entladen sind. Drücke hinter `bring ` oder `delete ` die Tabulatortaste, um die UUID zu ergänzen. Auflisten benötigt OP 2, Heranholen OP 3, Löschen OP 4. Zum Heranholen eines FrameGuard-Schiffes muss der Spieler in derselben Dimension stehen. Prüfe freie Zielfläche, Besatzung, Verbindungen und die maximale Ausdehnung von 128 Blöcken je Achse. Zeigt die Löschvorschau einen abgelaufenen Code, fordere die Vorschau für genau diese UUID erneut an. [Befehle und Bestätigung](Serverbetrieb)

### Eine Maschine arbeitet an Land, aber nicht an Bord

Halte die Minecraft-, Loader-, FrameGuard- und Maschinenmod-Version fest. Prüfe in einer Weltkopie zuerst einen einzelnen Rezept- oder Transportzyklus. Vergleiche danach denselben Aufbau an Bord, zähle Ein- und Ausgaben und lade die Welt neu. Prüfe die Anforderung der Integration im Konfigurationsmenü, vorhandene Sperren unter `[api_activation]` und Ausnahmen für den Blocktransfer. Bei Maschinen mit externen Netzen, absoluten Positionen oder einem eigenen Speicherformat kann der Integrationsentwickler zusätzliche Unterstützung vorsehen. Gib ihm die Block-ID und den kleinsten betroffenen Aufbau. [Pack-Tests](Modpacks#bewegliche-schiffe-und-maschinen-im-pack) · [Entwickler-API](API)

### Eine Entity, ein Schiff oder ein Effekt verschwindet

Ist ein registriertes FrameGuard-Schiff für einen Spieler unsichtbar, prüfe zunächst dessen Clientinstallation und `[structure_rendering].enabled`. Fehlt beim Anvisieren die Markierung, kontrolliere auch `[structure_targeting].enabled`. Für die übrige Darstellung schalte zum Vergleich zuerst `occlusion_culling` und danach separat `entity_render_guard` aus. Prüfe bei Itemrahmen und Kisten zusätzlich `static_storage_rendering` und bei Effekten `particle_budget` beziehungsweise `tnt_smoke`. Füge anschließend die engste passende Ausnahme mit der tatsächlichen Registry-ID hinzu. [Blacklist](Blacklist)

### Items fehlen oder eine Farm pausiert

Prüfe `item_ban.banned_items`, den Boden-Item-Cleanup, die Schutzdauer für Spieler-Drops und den Cramming Guard. Bei pausierenden Chunkloadern prüfe `better_worldgen.forced_chunk_relief`, die aktuelle Laststufe und den Mod-ID-Inhaber des Tickets. Bei Trichtern vergleiche einen vollständigen Transferzyklus mit deaktiviertem `hopper_optimizer`. [Serverbetrieb](Serverbetrieb)

### Eine Einstellung oder API-Regel greift nicht

Prüfe die richtige Datei im betroffenen Profil, gültige TOML-Syntax, den übergeordneten Schalter und einen vollständigen Neustart. Beim Versionswechsel auf 0.6.0 werden die FrameGuard-TOMLs mit Standardwerten neu erzeugt. Öffne im Spiel **Mods → FrameGuard → Konfigurieren** und kontrolliere, welche Datei du bearbeitest. Eine auf einem fremden Server im eigenen Menü bearbeitete Server-TOML gehört weiter zu deiner lokalen Installation. Für Blacklist-Registrierungen prüfe die Mod-ID-Freigabe der Blacklist, das Rückgabeergebnis und die Registry-ID. Bei Funktionen einer Struktur-Integration prüfe die gemeldeten Anforderungen und Sperrgründe in der Übersicht im Konfigurationsmenü. [Konfiguration](Konfiguration) · [API](API)

## Diagnose-ZIP erstellen und lesen

Gib im Client-Chat `/frameguard exportlogs` ein. Der Export läuft im Hintergrund und legt die ZIP unter `frameguard-exports/` im lokalen Spielordner ab. Mit der Standardoption `keep_only_latest_zip = true` wird `FrameGuard_logs_latest.zip` beim nächsten erfolgreichen Export aktualisiert. Ohne diese Option werden getrennte Archive erzeugt.

1. Öffne `analysis/summary.txt`. Die Zusammenfassung zeigt berücksichtigte Quellen, übersprungene Dateien und erreichte Limits.
2. Lies `analysis/important_latest.log` und gegebenenfalls `analysis/important_debug.log` sowie gefilterte Crash-Ausschnitte. Die Dateien sind abhängig von den vorhandenen Quellen und Blacklist-Regeln.
3. Standardmäßig ist `[log_export].include_raw_files = false`. Bei Bedarf kann der Betreiber ausgewählte Rohdateien zusätzlich erlauben. Die Pfadregeln und Grenzen für Größe, Laufzeit und Zeilen gelten weiterhin.
4. Prüfe vor dem Teilen alle enthaltenen Dateien auf Namen, Serveradressen, lokale Pfade, Tokens und private Konfigurationswerte. Die Filterung reduziert sensible Inhalte, kann unbekannte Formate aber übersehen. Der Export bleibt lokal, bis du ihn selbst teilst.

Wenn der automatische Crash-Export aktiv ist, kann FrameGuard einen aufgezeichneten Absturz beim nächsten geeigneten Start auswerten. Ein sehr früher Fehler oder ein harter Prozessabbruch kann die Aufzeichnung verhindern. Manuelle Blacklist-Regeln für vertrauliche Pfade müssen bereits beim Auswerten aktiv sein. Prüfe sie insbesondere nach einem Update mit Config-Reset.

### Was gehört in einen Fehlerbericht?

- FrameGuard-Version, Minecraft, Loader mit Versionsnummer und Java-Version.
- Client, dedizierter Server oder Einzelspieler sowie Name und Version des betroffenen Modpacks.
- Schritte zum Nachstellen, erwartetes und beobachtetes Verhalten sowie die ungefähre Uhrzeit.
- Die betroffene Einstellung und das Ergebnis eines Vergleichslaufs mit nur dieser Funktion ausgeschaltet.
- Nach eigener Prüfung das relevante Log oder die gefilterte ZIP. Bei Serverproblemen zusätzlich Server-Log und, falls sinnvoll, `/frameguard betterworldgen status`.

[FrameGuard Discord](https://discord.gg/hH7mPYR9vG)

## Herkunft eines offiziellen Builds prüfen

Der Serverbefehl `/frameguard authenticity` meldet die in Minecraft erkannte Herkunft. Er verwendet die Server-Berechtigungsstufe. Für eine unabhängige Prüfung starte den separaten Verifier außerhalb von Minecraft mit Java 17 für Forge oder Java 21 für NeoForge. Beziehe Prüfprogramm und erwarteten Fingerabdruck aus einem offiziellen Projektkanal.

```text
java -jar frameguard-release-verifier.jar frameguard-0.6.0-forge-1.20.1.jar 28781f5ea4ad9067545cc25ddf42540b0f13ab7617c8c65e48a981f6396b4e95
java -jar frameguard-release-verifier.jar frameguard-0.6.0-neoforge-1.21.1.jar 28781f5ea4ad9067545cc25ddf42540b0f13ab7617c8c65e48a981f6396b4e95
```

Ein offizieller, unveränderter Build wird als `VERIFIED` gemeldet. Der Verifier ist ein separat gestartetes Prüfprogramm. In `mods` gehört die FrameGuard-Moddatei deiner Edition.

[Zur Startseite](Home)
