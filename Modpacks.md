# FrameGuard für Modpack-Ersteller

## Edition und Installation festlegen

Verwende FrameGuard **0.6.7** für NeoForge 1.21.1 (ab 21.1.262, Java 21) oder Forge 1.20.1 (ab 47.4.20, Java 17). Für 1.16.5 gibt es **0.6.7-beta.1**, die [Forge-1.16.5-Beta](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Forge-1.16.5-Beta) (Forge ab 36.2.42, Java 8) mit eigener Funktionsliste. Verwende die offizielle Plattformreferenz im Pack-Manifest. Alle drei aktuellen Clientausgaben prüfen beim Start ihr CurseForge-Profil. Der dedizierte Server kann sein eigenes Verzeichnis verwenden. [CurseForge-Dateien](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

FrameGuard darf gemäß der für die Datei geltenden Lizenz in kostenlosen Modpacks eingesetzt werden. Die FSL sieht Plattform- und Downloadreferenzen für die Einbindung vor. Verwende für Weitergabe, Konfigurationen und Monetarisierung die dafür vorgesehenen Lizenzabschnitte. [FrameGuard Software License](https://www.curseforge.com/minecraft/mc-mods/frameguard/license)

### Client- und Serverpaket abstimmen

Aktualisiere bei einem Wechsel auf 0.6.7 die FrameGuard-Datei im Clientpaket und die Serverdatei gemeinsam, wenn beide FrameGuard enthalten. FrameGuard-Clients brauchen eine offiziell signierte passende Version ab `0.6.6`, auf Minecraft 1.16.5 ab `0.6.6-beta.1`. Clients ohne FrameGuard dürfen standardmäßig beitreten. Wenn dein Server `[network].require_frameguard_client = true` setzt, gehört FrameGuard in jedes Clientpaket. Gemeinsame Funktionen hängen zusätzlich von den auf beiden Seiten unterstützten Kanälen ab. [Serverbetrieb](Serverbetrieb#mehrspieler-und-zugang)

## Konfigurationen für die Verteilung vorbereiten

1. Starte ein sauberes Profil einmal und übernimm `config/frameguard/` als Basis. Verteile Clientwerte für HUD und Darstellung. Lege Werte für dedizierte Server in deren eigenem Paket fest. Eine Client-Config ändert die Einstellung des entfernten Servers nicht.
2. Dokumentiere für Betreiber aktive Funktionen, Item-Banns, Entfernungsregeln, sichere Chunk-Entlastung, manuelle Ausnahmen und automatisch angeforderte Schiffs-Module.
3. Sichere beim Versionswechsel eine Weltkopie und die drei FrameGuard-TOMLs. Gültige Einstellungen bleiben beim Update erhalten. Prüfe nach dem ersten Start die Beitrittsregeln, das Chunk-Renderbudget und die gewählten Serverfunktionen. [Config-Migration](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Konfiguration#dateien-von-hand-bearbeiten-und-aktualisieren)

## Einstellungen auswählen

| Einsatz | Womit anfangen? | Was prüfen? |
| --- | --- | --- |
| Modpack mit vielen Grafikmods | Persönliche Sichtweite und Wandverdeckung getrennt testen. Bei betroffenen Mod-Entitäten zuerst eine gezielte Blacklist-Ausnahme verwenden oder `include_modded_types = false` setzen. | Portale, transparentes Glas, Schiffe, Maschinen, Kisten, Karten, Itemrahmen und Renderer-Kombinationen |
| Technische Farmen und große Lager | XP, Mob-Stapel, Cleanup, Trichter und Chunk-Entlastung einzeln prüfen. Bei erkanntem Create pausiert FrameGuards Boden-Item-Zusammenführung. | XP- und Item-Ausbeute, Create-Förderbänder, Filter, Redstone-Timing und Maschinen außerhalb der Spielerreichweite |
| Viele WorldGen-Mods oder Datapacks | Meldungen zu identischen Ressourcen prüfen. Für eine bestimmte kollidierende Datei bei Bedarf eine Quelle bevorzugen. | Neue Chunks bei unverändertem Seed, zügige Erkundung, Tickzeiten und gezielte regionale Lastwarnungen |
| Öffentlicher Survival-Server | Warnmeldungen, Spieler-Drop-Schutz und Befehlsrechte prüfen. Item-Banns und Ausnahmen im Pack dokumentieren. | Verlust wichtiger Items, vollständiges Aufheben nach großen Explosionen, Warnzeiten und Rechte im laufenden Betrieb |
| Viel Weltgenerierung und Erkundung | WorldGen-Diagnose, `/frameguard betterworldgen status` und `timings` benutzen. Dynamische Worker und Baupläne getrennt testen. Sichtweite, Simulationsweite, Zustellung und Upload-Budget getrennt betrachten. | Laufgeschwindigkeit, Elytra, Teleport, Portalwechsel und Erholung nach einer Lastspitze |

Die Standardwerte für das Zeitprofil sind auf beiden Seiten `balanced`. Wähle `safe`, wenn automatische Änderungen in deinem Pack seltener passieren sollen. Die serverseitigen Performanceprofile und die Zeitprofile sind getrennte Einstellungen. [Konfiguration](Konfiguration)

### Kompatibilitätsfälle

- **EntityCulling.** Bei erkannter Mod-ID `entityculling` delegiert FrameGuard die eigene Wandverdeckung. Der separate Entity Render Guard hat seinen eigenen Schalter.
- **Andere Optimierungsmods.** Prüfe besonders Überschneidungen bei Chunk-Laden, Hoppern, TNT, XP- und Item-Merge, Cleanup sowie den Renderern für Lager. Schalte für den Vergleich nur die betroffene Funktion um.
- **Item Banning.** Bei aktivem `[item_ban].enabled` zeigt das Konfigurationsmenü Item Banning als inkompatibel an. Schaltest du FrameGuards Item-Bann aus, entfällt dieser konkrete Konflikthinweis.
- **Shaderpacks.** Ist FrameGuards Shader-Renderer aktiviert, zeigt das Konfigurationsmenü für erkannte Installationen von Sodium, Iris, Oculus oder Embeddium den Konflikt an. Mit ausgeschaltetem FrameGuard-Shader-Renderer entfällt dieser Hinweis. Bei einem erkannten alternativen Renderer bleibt FrameGuards Shader-Pfad inaktiv. Die 1.16.5-Beta unterstützt Legacy-Packs mit `final` und optionalem `composite`. [Shader-Auswahl](Spieler#fenstermodus-und-shaderpacks)
- **Create Aeronautics.** Die optionale Schiffsverwaltung auf NeoForge kann bei erkanntem Create Aeronautics über `world_tools.ship_commands_auto_with_aeronautics` automatisch freigegeben werden. Teste sie mit einer zur Pack-Version passenden Sable-Installation und einer Weltkopie. [Schiffsbefehle](Serverbetrieb#create-aeronautics-nur-neoforge)
- **Create: CROWNS 2.2.5.** Der NeoForge-Server aktiviert automatisch einen Schutz für die Tick-Historie des Wärmetauschers. Prüfe das Server-Log auf die Aktivierung, wenn dein Pack genau diese CROWNS-Version enthält. [Fehlerbehebung](Fehlerbehebung#der-server-st%C3%BCrzt-beim-crowns-w%C3%A4rmetauscher-ab)
- **Benutzerdefinierte Renderer.** Eine Ausnahme muss zum tatsächlich betroffenen Typ passen. Ein Schiff kann zum Beispiel eine Entity, mehrere Block-Entities oder reine Render-Geometrie verwenden. [Blacklist](Blacklist)

### Weltgenerierung in großen Modpacks

- Vergleiche bei gleichbleibendem Seed und denselben Mods ausschließlich eine FrameGuard-Funktion beziehungsweise Konfiguration pro Test. Trenne bereits gespeicherte Chunks von erstmals generierten Chunks.
- Standardmäßig nutzt 0.6.7 bei mindestens sechs verfügbaren CPU-Threads `SPLIT` mit dynamischen Workern. Für einen Vergleich kannst du unter `[better_worldgen.generation_workers].mode` vor dem nächsten Start `VANILLA` einstellen. In `[better_worldgen.blueprints]` kannst du die neue Bauplan-Vorbereitung unabhängig davon regulieren.
- Mit TerraBlender (Forge) 3.0.1.10 beziehungsweise TerraBlender (NeoForge) 4.1.0.8 aktiviert die jeweilige moderne FrameGuard-Ausgabe die gezielten Oberflächen-Hooks. Ist TerraBlenderFix installiert, verbleibt diese Oberflächenoptimierung dort. Beobachte Chunks/s und MSPT in deinem Pack. Die [Testwerte](Serverbetrieb#gemessene-worldgen-leistung-in-067) belegen unterschiedliche Wirkungen auf Forge und NeoForge.
- NeoForge 1.21.1 mit Create 6.0.10 erhält automatisch Schutz für ausstehende Registrierungen sowie, bei aktivem Standardschalter, eine Begrenzung auf einen Mod-Lade-Thread. Das ist von den WorldGen-Workern im laufenden Spiel unabhängig. [Startkompatibilität](Konfiguration#neoforge-startschutz-für-create)

## Bewegliche Schiffe und Maschinen im Pack

FAB ist ein separates NeoForge-Add-on. Verwende die für deine konkrete FAB-Version ausgewiesenen Versionen von FrameGuard, Create, Create Aeronautics und weiteren Komponenten. Die Installations- und Abhängigkeitsanforderungen von FAB gelten für das Add-on auf Client und Server. Folge für Sable der Anleitung der konkreten FAB-Datei. Der optionale `/frameguard ship`-Zweig für eine bestehende Sable-Installation ist eine andere Integration als FABs Nutzung der FrameGuard-Struktur-Engine. [Offizielle FAB-Projektseite](https://www.curseforge.com/minecraft/mc-mods/frameguard-aeronautics-bridge)

FrameGuard und der jeweilige Adapter können unterschiedliche Renderer und Add-ons unterstützen. Prüfe im fertigen Pack den Beitritt, das Bewegen und Teilen von Schiffen, Maschinen und Lager an Bord sowie Wasser und Transparenz mit deiner tatsächlichen Iris-/Sodium-Kombination. Die FrameGuard-API beschreibt die technische Schnittstelle für den Adapter. [API-Funktionen](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/API#interaktion-anzeige-und-datenimport)

## Test und Rollback

| Fall | Was du vergleichst |
| --- | --- |
| Zielgerichtete Leistungsprüfung | Gleiche Szene, Welt, Sichtweite, Bewegung und Shaderpack-Einstellungen. Vergleiche Framezeiten und 1% Lows auf dem Client sowie TPS und Tickzeiten auf dem Server. |
| Farmen und Lager | XP-Ausbeute, Spieler-Drop-Schutz, Cleanup-Countdown, Item-Banns, Trichter und modded Lagerblöcke. |
| Weltgenerierung | Erkundung, Elytra, Teleports, große Strukturen und Dimensionswechsel. Prüfe Baupläne, dynamische Worker und bereits gespeicherte Chunks getrennt. Prüfe zusätzlich Chunks mit Maschinen und Mod-Tickets. |
| Darstellung | Truhen und Endertruhen in Welt, Inventar und JEI, Itemrahmen mit Karten oder Mod-Items, Partikel, Flüssigkeiten und schiffseigene Block-Entity-Renderer. |
| Mehrspieler beim Versionswechsel | Prüfe einen passenden signierten Client, einen älteren FrameGuard-Client und einen Client ohne FrameGuard. Teste den letzten Fall mit freiwilliger und mit verpflichtender Installation. Prüfe lokale Clientfunktionen zusätzlich auf einem kompatiblen Server ohne FrameGuard. |
| Modded Schiffe | Montage, Speichern und Laden, Gelenke, geparkte Schiffe, Maschinenzustände, Interaktionen und die Add-on-eigenen Aktionen einzeln testen. |

Bei überlappenden Funktionen wie Chunk-Entlastung, Rendering, Item-Cleanup oder Hopper-Optimierung schalte für den Vergleich jeweils genau eine Funktion aus. Probiere einen Shader möglichst zunächst mit nur einem aktiven Shader-Renderer aus. Stelle bei einer Störung eine gesicherte Welt und die zugehörigen Versionen und Configs gemeinsam wieder her.

1. Sichere Welt und Configs und erstelle eine getrennte Testkopie.
2. Wähle dieselbe Route, Sichtweite, Simulationsweite, Grafikoptionen und dieselbe Testlast für beide Messläufe. Dokumentiere FPS, P99, 1% Low FPS sowie die Server-Tickdauer, soweit verfügbar.
3. Schalte jeweils nur eine betroffene Funktion um. Wiederhole denselben Ablauf nach vollständigem Neustart.
4. Prüfe funktionales Verhalten zusätzlich zur Messung. Dazu gehören ein Farmzyklus, ein voller Lagertransfer samt Lagerhistorie, Chunk-Reset und Undo, TNT-Ketten, ein Item im Cleanup-Countdown, neu generierte Chunks und das Verhalten von Chunkloadern beim Verlassen und erneuten Annähern.
5. Tritt eine Regression auf, starte zuerst mit der betroffenen Funktion aus oder einer gezielten Ausnahme. Für ein vollständiges Rollback verwende die zur früheren JAR gehörende Welt- und Config-Sicherung.

[Serverbetrieb](Serverbetrieb) · [Diagnose und Fehlerbehebung](Fehlerbehebung) · [Zur Startseite](Home)
