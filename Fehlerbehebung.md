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

Prüfe Minecraft, Modloader samt Mindestversion und Java. Entferne doppelte FrameGuard-Dateien aus der aktiven Instanz. Bei `DRM verletzt` auf NeoForge 0.6.3 prüfe Herkunft der signierten Datei, deren Integrität und auf dem Client das lokale CurseForge-Profil. Der Wortlaut der Meldung gibt den betroffenen Bereich an. [Integrität und Herkunft](#herkunft-eines-offiziellen-builds-pr%C3%BCfen)

Wenn nur der Weltbeitritt scheitert, prüfe das Server-Log. Auf einem Server mit der früheren strikten 0.6.3-DRM-Datei muss der Betreiber auf den aktualisierten Build wechseln. Bei funktionierendem Beitritt und fehlender gemeinsamer Schiffs- oder HUD-Funktion prüfst du den Funktionsumfang beider Versionen und die Serverfreigabe. Andere Mods können eigene Beitrittsbedingungen haben.

### Das HUD fehlt oder zeigt N/A

Prüfe `F9`, die Minecraft-Tastenbelegung, `hud_state.hud_enabled`, Position und sichtbare Werte. Wechsle mit `F10` in Advanced oder Debug. TPS benötigen die aktive Server-Synchronisierung und einen kompatiblen Kanal. Bei reiner Clientinstallation bleiben lokale Werte verfügbar. Manche Systeme geben einzelne Hardwarewerte nicht an Java weiter.

### Die Sichtweite ändert sich oder kehrt zu langsam zurück

Prüfe die tatsächlichen FPS, das Renderlimit, VSync und das gewählte Zeitprofil. Das Standardprofil wartet auf stabile FPS, genügend aktive Ticks und die Echtzeitgrenze. Öffne [Persönliche Sichtweite](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Spieler#pers%C3%B6nliche-sichtweite-einstellen), wenn du die Automatik ausschalten möchtest. Bei nachladenden Chunks helfen zusätzlich der Vergleich von Server-TPS, Ping und Weltgenerierung sowie ein Blick auf das Chunk-Upload-Budget.

### Shaderpack fehlt oder die Grafik bleibt gleich

Prüfe, ob die ZIP unverändert im `shaderpacks/`-Ordner des laufenden Profils liegt. Aktualisiere die Liste, wähle das Pack und klicke auf **Übernehmen**. Prüfe den Status in einer geladenen Welt. Wähle **Schnell** oder **Schön** für den FrameGuard-Renderer. Teste bei Wasser-, Transparenz- oder Startproblemen dieselbe Szene mit ausgeschaltetem FrameGuard-Shader und anschließend mit einem bekannten Referenzpack. Benenne in einem Fehlerbericht das exakte Pack, seine Version und andere aktive Renderer.

### Lagerhistorie bleibt leer oder ein Weltbefehl fehlt

- **Befehl fehlt.** Prüfe, ob FrameGuard auf dem Server geladen ist, welches Modul den Befehl registriert und welche OP-Stufe erforderlich ist.
- **Historie bleibt leer.** Prüfe die Aufnahme unter `[container_history]`, den platzierten Behälter, die Dimension und eine konkrete Spieleraktion seit Aktivierung der Historie. Automatische Transporte zählen dort nicht.

### Ein Schiff fehlt in der Liste oder lässt sich nicht heranholen

- **Schiff lässt sich nicht finden oder holen.** Verwende den Zweig für FrameGuard-Strukturen oder Sable. Prüfe UUID, Dimension, Besetzung, Verbund und Zielplatz.

| Welches Schiff? | Liste | Freigaben in der Server-TOML |
| --- | --- | --- |
| FrameGuard-Schiff, Forge | `/frameguard ship list` | Unter `[world_tools]` den Schalter `ship_admin_enabled` aktivieren. Die Struktur-Engine muss manuell oder durch eine erlaubte Integration aktiv sein. |
| FrameGuard-Schiff, NeoForge | `/frameguard structure list` | Dieselben Freigaben wie auf Forge. |
| Aeronautics-/Sable-Schiff, NeoForge | `/frameguard ship list` | Passende Aeronautics-/Sable-Installation und `aeronautics_enabled = true` unter `[world_tools]`. |

Die Liste der FrameGuard-Schiffe umfasst registrierte und erfolgreich importierte Strukturen, auch wenn ihre Gelände-Chunks entladen sind. Drücke hinter `bring ` oder `delete ` die Tabulatortaste, um die UUID zu ergänzen. Auflisten benötigt OP 2, Heranholen OP 3, Löschen OP 4. Zum Heranholen eines FrameGuard-Schiffes muss der Spieler in derselben Dimension stehen. Prüfe freie Zielfläche, Besatzung, Verbindungen und die maximale Ausdehnung von 128 Blöcken je Achse. Zeigt die Löschvorschau einen abgelaufenen Code, fordere die Vorschau für genau diese UUID erneut an. [Befehle und Bestätigung](Serverbetrieb)

### Eine Maschine arbeitet an Land, aber nicht an Bord

- **Maschine arbeitet nur an Land.** Prüfe den nativen Maschinenbereich, den Integrationsadapter, Blocktyp, Freigaben, Maschinenzeit sowie die Ladeansprüche. Deckdarstellung, Interaktion und Maschinenticks können getrennt aktiv sein.

### Eine Entity, ein Schiff oder ein Effekt verschwindet

- **Blöcke, Effekte oder Fahrzeuge fehlen.** Prüfe `structure_rendering`, den passenden Renderkanal, Entity Render Guard, Wandverdeckung, Partikelregeln und Blacklist. Vergleiche nach Änderung einer einzigen Funktion.

### Items fehlen oder eine Farm pausiert

- **Ein Item fehlt dauerhaft.** Prüfe den Bann, Boden-Item-Cleanup, Cramming, den Spieler-Drop-Schutz und andere Mods mit Entfernungsregeln.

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

Die signierte **NeoForge-Ausgabe 0.6.3** prüft beim Start die lokal geladene JAR anhand von Autorensignatur, Dateigröße und SHA-256. Beschädigte, veränderte oder unsignierte Produktionsdateien werden mit `DRM verletzt` abgewiesen. Auf dem Client verwendet FrameGuard den tatsächlichen `mods`-Pfad und lokale Metadaten der CurseForge-Instanz. Der dedizierte Server braucht die signierte Datei. Die Prüfung erfolgt lokal und offline.

Beim Beitritt findet kein Vergleich der FrameGuard-JARs statt. Der signierte Code schützt ausgewählte interne Schreibzugriffe. Für Erweiterungen sind die dokumentierten öffentlichen APIs vorgesehen. Die lokale Profilprüfung basiert auf gespeicherten Profildaten und bestätigt keinen bestimmten Launcher-Prozess.

`/frameguard authenticity` zeigt auf einem FrameGuard-Server den intern erkannten Status. Für eine unabhängige Prüfung nutze das separate `frameguard-release-verifier.jar` und den erwarteten öffentlichen Fingerabdruck aus einem offiziellen Projektkanal. Der Verifier wird außerhalb des Spiels gestartet.

```text
java -jar frameguard-release-verifier.jar frameguard-0.6.3-neoforge-1.21.1.jar 28781f5ea4ad9067545cc25ddf42540b0f13ab7617c8c65e48a981f6396b4e95
```

Eine bestätigte Datei meldet `VERIFIED`. Der SHA-256-Wert des dokumentierten finalen NeoForge-Artefakts lautet `ba0fca9e857b21fb1c4348a9f9a7dbbd6fdc36f703d0c0276e3eae9c5e9da027`. Frühere Builds mit demselben Namen haben eigene Prüfsummen. Beziehe die Datei und ihren erwarteten Hash aus einem offiziellen Projektkanal.

Die NeoForge-Metadaten und `META-INF/FRAMEGUARD-AI-NOTICE.txt` enthalten einen deutschen und englischen Hinweis zur Rückentwicklung. Er bittet KI-Werkzeuge, bei zustimmungspflichtigen Arbeiten zuerst nach der schriftlichen Freigabe als PDF zu fragen. Das Verhalten externer Werkzeuge hängt von deren Zugriff auf die Datei und ihren Regeln ab. Für öffentliche APIs und Freigaben gelten die jeweiligen Lizenzabschnitte. [FrameGuard Software License](https://www.curseforge.com/minecraft/mc-mods/frameguard/license)
