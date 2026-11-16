# FrameGuard für Modpack-Ersteller

## Edition und Installation festlegen

Verwende pro Pack-Profil den Loader und die Java-Version aus der [Versionsmatrix](Home). Ein Pack für Forge 1.20.1 und ein Pack für NeoForge 1.21.1 brauchen jeweils ihre eigene FrameGuard-JAR. Teste das Clientprofil und das tatsächlich angebotene Serverpaket getrennt. In Einzelspielerwelten läuft der Serverteil im selben Prozess wie der Client.

- Enthält nur das Clientprofil FrameGuard, erhält der Spieler Anzeige, Rendering und lokale Diagnose.
- Enthält nur das Serverpaket FrameGuard, stehen die serverseitigen Systeme allen Spielern zur Verfügung. Das FrameGuard-HUD erfordert eine Clientinstallation.
- Sollen beide Seiten zusammenarbeiten, verwende passende Builds derselben Edition. Der Server verschickt TPS an unterstützende Clients, während FrameGuard seine Konfiguration je Installation lokal lädt.

Die unveränderte Mod-JAR und eigene FrameGuard-Configs dürfen unter den Lizenzbedingungen in einem kostenlosen Modpack enthalten sein. [Lizenzübersicht](Home)

## Konfigurationen für die Verteilung vorbereiten

1. Starte eine saubere Testinstanz mit der vorgesehenen FrameGuard-Version einmal vollständig und beende sie anschließend.
2. Verwende die erzeugten Dateien unter `config/frameguard/` als Vorlage. Lege HUD- und Grafikvorgaben in die Client-Datei, Serverregeln in die Server-Datei und Ausnahmen in die Blacklist.
3. Lege die Dateien über das dafür vorgesehene Override-Verfahren deines Launchers oder Modpack-Formats im gleichen relativen Pfad ab. Prüfe das tatsächlich importierte Pack.
4. Prüfe eine frische Installation und einen Updatepfad von der vorherigen Pack-Version. Beim Versionswechsel auf 0.5.0 legt FrameGuard seine TOMLs mit Standardwerten neu an. Übertrage die Pack-Vorgaben danach in die erzeugten Dateien und kontrolliere den nächsten Neustart.
5. Prüfe auf einem getrennten dedizierten Server, ob der Server seine eigene Config und Blacklist aus dem dortigen `config/frameguard/` liest. Eigene Client-Ausnahmen müssen im Clientpaket vorhanden sein, wenn sie dort wirken sollen.

`frameguard-config-version.txt` ist eine von FrameGuard verwaltete Markierung für den Config-Stand. Belasse die von der Instanz erzeugte Datei. Bei einem geplanten Upgrade sichere alte Einstellungen außerhalb des aktiven Config-Ordners und übertrage Werte gezielt in die neu erzeugten TOMLs.

## Einstellungen auswählen

| Einsatz | Womit anfangen? | Was prüfen? |
| --- | --- | --- |
| Modpack mit vielen Grafikmods | Persönliche Sichtweite und Wandverdeckung getrennt testen. Mod-Typen für die Wandverdeckung zunächst bei `include_modded_types = false` belassen. | Portale, transparentes Glas, Schiffe, Maschinen, Kisten, Karten, Itemrahmen und Shader- oder Renderer-Kombinationen |
| Technische Farmen und große Lager | XP- und Item-Merge sowie Trichter einzeln vergleichen. Cleanup, Cramming und Chunk-Entlastung bewusst konfigurieren. | XP-Ausbeute, Itemmengen, sortierte Filter, Redstone-Timing und Maschinen außerhalb der Spielerreichweite |
| Öffentlicher Survival-Server | Warnmeldungen, Spieler-Drop-Schutz und Befehlsrechte prüfen. Item-Banns und Ausnahmen im Pack dokumentieren. | Verlust wichtiger Items, vollständiges Aufheben nach großen Explosionen, Warnzeiten und Rechte im laufenden Betrieb |
| Viel Weltgenerierung und Erkundung | WorldGen-Diagnose und `betterworldgen status` benutzen. Sichtweite, Simulationsweite, Zustellung und Upload-Budget getrennt betrachten. | Laufgeschwindigkeit, Elytra, Teleport, Portalwechsel und Erholung nach einer Lastspitze |

Die Standardwerte für das Zeitprofil sind auf beiden Seiten `balanced`. Wähle `safe`, wenn automatische Änderungen in deinem Pack seltener passieren sollen. Die serverseitigen Performanceprofile und die Zeitprofile sind getrennte Einstellungen. [Konfiguration](Konfiguration)

### Kompatibilitätsfälle

- **EntityCulling.** Bei erkannter Mod-ID `entityculling` delegiert FrameGuard die eigene Wandverdeckung. Der separate Entity Render Guard hat seinen eigenen Schalter.
- **Andere Optimierungsmods.** Prüfe besonders Überschneidungen bei Chunk-Laden, Hoppern, TNT, XP- und Item-Merge, Cleanup sowie den Renderern für Lager. Schalte für den Vergleich nur die betroffene Funktion um.
- **Shaderpacks.** Lege für jedes Profil einen Renderer fest. Erkennt FrameGuard einen anderen unterstützten Renderer wie Iris oder Sodium, bleibt der experimentelle FrameGuard-Renderer inaktiv. Prüfe die gewählte Kombination an Wasseroberflächen, durchsichtigem Glas und beim Beitritt zur Welt. [Shader-Auswahl](Spieler#fenstermodus-und-shaderpacks)
- **Create Aeronautics.** Die Schiffsverwaltung ist eine optionale NeoForge-Serverfunktion und bleibt ohne Freigabe aus. Teste sie mit einer zur Pack-Version passenden Sable-Installation und einer Weltkopie. [Schiffsbefehle](Serverbetrieb#create-aeronautics-nur-neoforge)
- **Benutzerdefinierte Renderer.** Eine Ausnahme muss zum tatsächlich betroffenen Typ passen. Ein Schiff kann zum Beispiel eine Entity, mehrere Block-Entities oder reine Render-Geometrie verwenden. [Blacklist](Blacklist)

## Test und Rollback

1. Sichere Welt und Configs und erstelle eine getrennte Testkopie.
2. Wähle dieselbe Route, Sichtweite, Simulationsweite, Grafikoptionen und dieselbe Testlast für beide Messläufe. Dokumentiere FPS, P99, 1% Low FPS sowie die Server-Tickdauer, soweit verfügbar.
3. Schalte jeweils nur eine betroffene Funktion um. Wiederhole denselben Ablauf nach vollständigem Neustart.
4. Prüfe funktionales Verhalten zusätzlich zur Messung. Dazu gehören ein Farmzyklus, ein voller Lagertransfer samt Lagerhistorie, Chunk-Reset und Undo, TNT-Ketten, ein Item im Cleanup-Countdown, neu generierte Chunks und das Verhalten von Chunkloadern beim Verlassen und erneuten Annähern.
5. Tritt eine Regression auf, starte zuerst mit der betroffenen Funktion aus oder einer gezielten Ausnahme. Für ein vollständiges Rollback verwende die zur früheren JAR gehörende Welt- und Config-Sicherung.

[Serverbetrieb](Serverbetrieb) · [Diagnose und Fehlerbehebung](Fehlerbehebung) · [Zur Startseite](Home)