# FrameGuard Wiki

FrameGuard hilft dir, Ruckler einzuordnen, die Darstellung auf dem Client zu entlasten und eine Minecraft-Welt zu verwalten. Die Mod verbindet ein Performance-HUD und lokale Diagnose mit konfigurierbaren Serveroptimierungen. Für andere Mods stellt FrameGuard außerdem Schnittstellen für bewegliche Schiffe und Maschinen bereit.

Diese Wiki dokumentiert **FrameGuard 0.6.7** für NeoForge 1.21.1 und Forge 1.20.1 sowie **0.6.7-beta.1** für Forge 1.16.5. Die Beta hat einen eigenen Funktionsumfang und eine separate Anleitung.

## Was kann ich mit FrameGuard machen?

- **Ruckler einordnen.** Vergleiche im [HUD](Spieler#hud-bedienen) deine Framezeit mit Ping und Server-TPS. Die persönliche Sichtweite, Partikel und Darstellung lassen sich unabhängig voneinander einstellen.
- **Eine Welt verwalten.** Die [Serveranleitung](Serverbetrieb) erklärt, wie du Lagerbewegungen nachsiehst, hohe Ticklast lokalisierst und einzelne Chunks oder ein ganzes Rechteck nach Bestätigung neu generierst.
- **Auf beweglichen Schiffen spielen.** Auf Forge 1.20.1 und NeoForge können dafür geeignete Integrationen bewegliche Decks, Inventare und Maschinen anbinden. Für Forge 1.16.5 stehen Add-ons eine eigene Physik-API und Blockvorschauen zur Verfügung. [An Bord spielen](Spieler#an-bord-eines-frameguard-schiffs)
- **Ein Schiff als Operator finden.** Für FrameGuard-Schiffe beginnt der Befehl auf Forge mit `/frameguard ship`, auf NeoForge mit `/frameguard structure`. Auf NeoForge gehört `/frameguard ship` zur optionalen Aeronautics-/Sable-Verwaltung. [Befehle und Rechte](Serverbetrieb)
- **Eine eigene Mod anbinden.** Die [Entwickleranleitung](API) erklärt die Struktur-API und die Blacklist-API. Unter **Mods → FrameGuard → Konfigurieren** kannst du die lokalen Einstellungen bearbeiten und sehen, welche Funktionen Integrationen anfordern.

## Neu in FrameGuard 0.6.7

- Die serverseitige Weltgenerierung verteilt unterstützte Biome und Geländeberechnungen nach Bedarf auf zusätzliche Worker. Der Split-Modus priorisiert Aufträge in Spielernähe. Bei weniger als sechs für Java verfügbaren logischen Prozessoren verwendet FrameGuard die Minecraft-Planung.
- Die neue WorldGen-Bauplan-Funktion bereitet Biomdaten und Strukturstarts noch unerforschter Chunks vor. Dynamische Vorbereitung, ein begrenzter RAM-Cache und die Speicherung im Weltordner sollen neue Chunks schneller verfügbar machen. Nach dem Speichern des fertig generierten Chunks wird sein Bauplan entfernt. [WorldGen und Baupläne](Serverbetrieb#worldgen-baupläne)
- Für TerraBlender (Forge) 3.0.1.10 und TerraBlender (NeoForge) 4.1.0.8 stehen gezielte Optimierungen der Oberflächenregeln und exakter Biomproben bereit. Bei installiertem TerraBlenderFix bleibt die Oberflächenoptimierung dort.
- Auf Forge 1.20.1 und NeoForge können Spieler nach dem Wiederbeitritt an ihre gespeicherte Deckposition zurückkehren. Weitere Objekte können mitfahren. Add-ons können Bilderrahmen und Gemälde an einem bewegten Rumpf befestigen. Die Physikzeit kann pro Körper oder Gelenkgruppe angefordert werden. In den modernen Ausgaben lässt sich zusätzlich die Zeit des nativen Maschinenraums pausieren. [Entwickler-API](API#deckkontakt-und-hängedekoration)
- NeoForge schützt bei erkanntem Create 6.0.10 die ausstehenden Registrierungen beim Modstart. Auf beiden Forge-Ausgaben stehen zusätzlich `/version` und `/Version` zur Verfügung.
- Der [Leistungsvergleich](Serverbetrieb#gemessene-worldgen-leistung-in-067) zeigt Ergebnisse für alle drei Editionen, einschließlich separater Tests mit zusätzlichen WorldGen-Mods. Die Wirkung hängt von Weltgenerator, Modkombination und Hardware ab.

## Neu in FrameGuard 0.6.6

- Normale Truhen, Redstone-Truhen, Doppeltruhen und Endertruhen öffnen wieder in ihrer platzierten Richtung. FrameGuard verteilt synchrone Chunk-Neuaufbauten und Grafik-Uploads über mehrere Bilder und reduziert die Arbeit im Bild nach einer Framezeitspitze. [Client-Einstellungen](Konfiguration#chunk-rendering-und-framezeit)
- Server prüfen beim Beitritt die signierte Version installierter FrameGuard-Clients. Mit `/frameguard version` kannst du die geprüfte Ausgabe nachsehen. [Mehrspieler und Zugang](Serverbetrieb#mehrspieler-und-zugang)
- Die Struktur-API unterstützt Wasserauftrieb für ausdrücklich dafür konfigurierte Rumpfblöcke. Forge 1.20.1 erhält genauere Kontaktabfragen, erweiterte Gelenke und Weltanker. Die 1.16.5-Beta stellt dafür eigene Java-8-Schnittstellen bereit. [Entwickler-API](API)
- NeoForge aktiviert bei erkanntem **Create: CROWNS 2.2.5** einen Schutz für die Tick-Historie des Wärmetauschers. [Fehlerbehebung](Fehlerbehebung#der-server-st%C3%BCrzt-beim-crowns-w%C3%A4rmetauscher-ab)

### Weitere Funktionen seit 0.6.5

- Vorgenerierung mit speicherbarem Fortschritt, regionale Lastprofile und optionale WorldGen-Worker auf geeigneten Systemen. [Chunk-Steuerung](Serverbetrieb#chunk-steuerung)
- Im Konfigurationsmenü hängt die Kompatibilitätsanzeige von den eingeschalteten Funktionen ab. [Hinweise für Modpacks](Modpacks#kompatibilit%C3%A4tsf%C3%A4lle)

## Passende Ausgabe auswählen

| Edition | Minecraft | Modloader mindestens | Java |
| --- | --- | --- | --- |
| [NeoForge **0.6.7**](https://www.curseforge.com/minecraft/mc-mods/frameguard/files/10390962) | **1.21.1** | **NeoForge 21.1.262** | **21** |
| [Forge **0.6.7**](https://www.curseforge.com/minecraft/mc-mods/frameguard/files/10555033) | **1.20.1** | **Forge 47.4.20** | **17** |
| [Forge-1.16.5-Beta](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Forge-1.16.5-Beta) [**0.6.7-beta.1**](https://www.curseforge.com/minecraft/mc-mods/frameguard/files/10555078) | **1.16.5** | **Forge 36.2.42** | **8** |

Installiere genau eine passende FrameGuard-Moddatei im `mods`-Ordner deiner Instanz. FrameGuard selbst hat keine Pflichtabhängigkeit zu Create, Sable, FAB, Iris oder Sodium. Erweiterungen und Shaderpacks haben eigene Anforderungen. [Offizielle Dateien auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

| Installation | Verfügbare Funktionen |
| --- | --- |
| Nur Client | FPS, Framezeiten und Ping im HUD, Clientoptimierungen, persönliche Sichtweite, Fenstermodus, optionale Shaderpacks und lokaler Diagnoseexport |
| Nur dedizierter Server | TPS-Erfassung, Item- und XP-Systeme, Trichter- und TNT-Optimierungen, Chunk-Steuerung, Lagerhistorie, Item-Banns und Weltwerkzeuge |
| Client und Server | Zusätzlich die jeweils gemeinsam unterstützten Funktionen, etwa Server-TPS im HUD oder die Darstellung und Bedienung von Schiffen mit passender Integration |
| Einzelspieler oder selbst gehostete LAN-Welt | Der Client und der integrierte Server verwenden die lokale FrameGuard-Installation. Mitspieler benötigen FrameGuard nur für deren eigene Clientfunktionen und gemeinsam genutzte Erweiterungen. |

**Mehrspieler.** FrameGuard ist auf dem Client standardmäßig freiwillig. Ist FrameGuard installiert, verlangt ein aktueller FrameGuard-Server eine offiziell signierte, passende Ausgabe ab **0.6.6** beziehungsweise ab **0.6.6-beta.1** für Minecraft 1.16.5. Der Betreiber kann FrameGuard für alle Spieler zur Pflicht machen. Gemeinsame Funktionen wie Server-TPS im HUD werden freigeschaltet, wenn beide Seiten den jeweiligen Datenkanal unterstützen. [Mehrspieler und Zugang](Serverbetrieb#mehrspieler-und-zugang)

Forge 1.20.1 und NeoForge 1.21.1 sind reguläre öffentliche Releases. Forge 1.16.5 ist eine öffentliche Beta mit eigenem Funktionsumfang.

## Anleitungen

| Seite | Inhalt |
| --- | --- |
| [Spieler](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Spieler) | Installation, HUD, Sichtweite, Shaderpacks und Spiel an Bord |
| [Modpacks](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Modpacks) | Configs verteilen, Updates vorbereiten, FAB und Renderer-Kombinationen testen |
| [Serverbetrieb](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Serverbetrieb) | TPS, Farmen, Chunk-Entlastung, Befehle, Lagerhistorie und Schiffsverwaltung |
| [Konfiguration](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Konfiguration) | TOML-Dateien, Migration, Zeitprofile, Modulfreigaben und Rumpfgrenzen |
| [Blacklist](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Blacklist) | Ausnahmen für Entities, Items, Maschinen und Diagnosepfade |
| [Entwickler-API](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/API) | Abhängigkeiten, Beispiele, Struktur-, Maschinen-, Netzwerk- und Blacklist-API |
| [Fehlerbehebung](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung) | Ruckler, Start- und Beitrittsprobleme, Diagnose-ZIP und Signaturprüfung |
| [Forge-1.16.5-Beta](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Forge-1.16.5-Beta) | Installation, Befehle und Java-8-APIs für Minecraft 1.16.5 |

## Lizenz

[Offizielle FrameGuard-Lizenz auf CurseForge einsehen](https://www.curseforge.com/minecraft/mc-mods/frameguard/license)

- [FrameGuard auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard)
- [FrameGuard Aeronautics Bridge](https://www.curseforge.com/minecraft/mc-mods/frameguard-aeronautics-bridge)
- [FrameGuard GitHub-Wiki](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki)
- [FrameGuard Discord](https://discord.gg/hH7mPYR9vG)
