# FrameGuard für Modpack-Ersteller

## Edition und Installation festlegen

Wähle die Datei für die tatsächliche Minecraft- und Loader-Version. Für 1.21.1 mit NeoForge dokumentiert diese Wiki 0.6.3, für 1.20.1 mit Forge 0.6.1. Verwende für die Mod die offizielle Plattformreferenz im Pack-Manifest. [CurseForge-Dateien](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

FrameGuard darf gemäß der für die Datei geltenden Lizenz in kostenlosen Modpacks eingesetzt werden. Die FSL sieht Plattform- und Downloadreferenzen für die Einbindung vor. Verwende für Weitergabe, Konfigurationen und Monetarisierung die dafür vorgesehenen Lizenzabschnitte. [FrameGuard Software License](https://www.curseforge.com/minecraft/mc-mods/frameguard/license)

## Konfigurationen für die Verteilung vorbereiten

1. Starte ein sauberes Profil einmal und übernimm `config/frameguard/` als Basis. Verteile Clientwerte für HUD und Darstellung. Lege Werte für dedizierte Server in deren eigenem Paket fest. Eine Client-Config ändert die Einstellung des entfernten Servers nicht.
2. Dokumentiere für Betreiber aktive Funktionen, Item-Banns, Entfernungsregeln, sichere Chunk-Entlastung, manuelle Ausnahmen und automatisch angeforderte Schiffs-Module.
3. Sichere beim Versionswechsel eine Weltkopie und die drei FrameGuard-TOMLs. Prüfe nach dem ersten Start die tatsächlichen Werte. Für Forge 0.6.1 lohnt es sich besonders, die eigenen Werte mit den neu erzeugten Defaults zu vergleichen. [Config-Migration](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Konfiguration#dateien-von-hand-bearbeiten-und-aktualisieren)

## Einstellungen auswählen

| Einsatz | Womit anfangen? | Was prüfen? |
| --- | --- | --- |
| Modpack mit vielen Grafikmods | Persönliche Sichtweite und Wandverdeckung getrennt testen. Mod-Typen für die Wandverdeckung zunächst bei `include_modded_types = false` belassen. | Portale, transparentes Glas, Schiffe, Maschinen, Kisten, Karten, Itemrahmen und Shader- oder Renderer-Kombinationen |
| Technische Farmen und große Lager | XP- und Item-Merge sowie Trichter einzeln vergleichen. Cleanup, Cramming und Chunk-Entlastung bewusst konfigurieren. | XP-Ausbeute, Itemmengen, sortierte Filter, Redstone-Timing und Maschinen außerhalb der Spielerreichweite |
| Öffentlicher Survival-Server | Warnmeldungen, Spieler-Drop-Schutz und Befehlsrechte prüfen. Item-Banns und Ausnahmen im Pack dokumentieren. | Verlust wichtiger Items, vollständiges Aufheben nach großen Explosionen, Warnzeiten und Rechte im laufenden Betrieb |
| Viel Weltgenerierung und Erkundung | WorldGen-Diagnose und `/frameguard betterworldgen status` benutzen. Sichtweite, Simulationsweite, Zustellung und Upload-Budget getrennt betrachten. | Laufgeschwindigkeit, Elytra, Teleport, Portalwechsel und Erholung nach einer Lastspitze |

Die Standardwerte für das Zeitprofil sind auf beiden Seiten `balanced`. Wähle `safe`, wenn automatische Änderungen in deinem Pack seltener passieren sollen. Die serverseitigen Performanceprofile und die Zeitprofile sind getrennte Einstellungen. [Konfiguration](Konfiguration)

### Kompatibilitätsfälle

- **EntityCulling.** Bei erkannter Mod-ID `entityculling` delegiert FrameGuard die eigene Wandverdeckung. Der separate Entity Render Guard hat seinen eigenen Schalter.
- **Andere Optimierungsmods.** Prüfe besonders Überschneidungen bei Chunk-Laden, Hoppern, TNT, XP- und Item-Merge, Cleanup sowie den Renderern für Lager. Schalte für den Vergleich nur die betroffene Funktion um.
- **Shaderpacks.** Lege für jedes Profil einen Renderer fest. Erkennt FrameGuard einen anderen unterstützten Renderer wie Iris oder Sodium, bleibt der experimentelle FrameGuard-Renderer inaktiv. Prüfe die gewählte Kombination an Wasseroberflächen, durchsichtigem Glas und beim Beitritt zur Welt. [Shader-Auswahl](Spieler#fenstermodus-und-shaderpacks)
- **Create Aeronautics.** Die Schiffsverwaltung ist eine optionale NeoForge-Serverfunktion und bleibt ohne Freigabe aus. Teste sie mit einer zur Pack-Version passenden Sable-Installation und einer Weltkopie. [Schiffsbefehle](Serverbetrieb#create-aeronautics-nur-neoforge)
- **Benutzerdefinierte Renderer.** Eine Ausnahme muss zum tatsächlich betroffenen Typ passen. Ein Schiff kann zum Beispiel eine Entity, mehrere Block-Entities oder reine Render-Geometrie verwenden. [Blacklist](Blacklist)

## Bewegliche Schiffe und Maschinen im Pack

FAB ist ein separates NeoForge-Add-on. Verwende die für deine konkrete FAB-Version ausgewiesenen Versionen von FrameGuard, Create, Create Aeronautics und weiteren Komponenten. Die Installations- und Abhängigkeitsanforderungen von FAB gelten für das Add-on auf Client und Server. Folge für Sable der Anleitung der konkreten FAB-Datei. Der optionale `/frameguard ship`-Zweig für eine bestehende Sable-Installation ist eine andere Integration als FABs Nutzung der FrameGuard-Struktur-Engine. [Offizielle FAB-Projektseite](https://www.curseforge.com/minecraft/mc-mods/frameguard-aeronautics-bridge)

Der Test der signierten FrameGuard-0.6.3-Datei umfasste isolierte Server- und Beitrittstests. Für Create Live Erisa, spezifische Add-ons sowie die Wasserdarstellung unter Iris und Sodium bleibt der kombinierte Funktionstest in deinem Pack maßgeblich. Eine vorhandene FrameGuard-API bestätigt die technische Schnittstelle für den Adapter. [API-Funktionen und Testgrenzen](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/API#interaktion-anzeige-und-datenimport)

## Test und Rollback

| Fall | Was du vergleichst |
| --- | --- |
| Zielgerichtete Leistungsprüfung | Gleiche Szene, Welt, Sichtweite, Bewegung und Shaderpack-Einstellungen. Vergleiche Framezeiten und 1% Lows auf dem Client sowie TPS und Tickzeiten auf dem Server. |
| Farmen und Lager | XP-Ausbeute, Spieler-Drop-Schutz, Cleanup-Countdown, Item-Banns, Trichter und modded Lagerblöcke. |
| Weltgenerierung | Erkundung, Elytra, Teleports, große Strukturen und Dimensionswechsel. Prüfe zusätzlich Chunks mit Maschinen und Mod-Tickets. |
| Darstellung | Truhen und Endertruhen in Welt, Inventar und JEI, Itemrahmen mit Karten oder Mod-Items, Partikel, Flüssigkeiten und schiffseigene Block-Entity-Renderer. |
| Server ohne FrameGuard oder ältere Ausgabe | Prüfe Beitritt und lokale Clientfunktionen. Erwartete gemeinsame Funktionen müssen ihr Protokoll auf beiden Seiten haben. |
| Modded Schiffe | Montage, Speichern und Laden, Gelenke, geparkte Schiffe, Maschinenzustände, Interaktionen und die Add-on-eigenen Aktionen einzeln testen. |

Bei überlappenden Funktionen wie Chunk-Entlastung, Rendering, Item-Cleanup oder Hopper-Optimierung schalte für den Vergleich jeweils genau eine Funktion aus. Probiere einen Shader möglichst zunächst mit nur einem aktiven Shader-Renderer aus. Stelle bei einer Störung eine gesicherte Welt und die zugehörigen Versionen und Configs gemeinsam wieder her.

1. Sichere Welt und Configs und erstelle eine getrennte Testkopie.
2. Wähle dieselbe Route, Sichtweite, Simulationsweite, Grafikoptionen und dieselbe Testlast für beide Messläufe. Dokumentiere FPS, P99, 1% Low FPS sowie die Server-Tickdauer, soweit verfügbar.
3. Schalte jeweils nur eine betroffene Funktion um. Wiederhole denselben Ablauf nach vollständigem Neustart.
4. Prüfe funktionales Verhalten zusätzlich zur Messung. Dazu gehören ein Farmzyklus, ein voller Lagertransfer samt Lagerhistorie, Chunk-Reset und Undo, TNT-Ketten, ein Item im Cleanup-Countdown, neu generierte Chunks und das Verhalten von Chunkloadern beim Verlassen und erneuten Annähern.
5. Tritt eine Regression auf, starte zuerst mit der betroffenen Funktion aus oder einer gezielten Ausnahme. Für ein vollständiges Rollback verwende die zur früheren JAR gehörende Welt- und Config-Sicherung.

[Serverbetrieb](Serverbetrieb) · [Diagnose und Fehlerbehebung](Fehlerbehebung) · [Zur Startseite](Home)
