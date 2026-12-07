# FrameGuard Wiki

FrameGuard hilft dir, Ruckler einzuordnen, die Darstellung auf dem Client zu entlasten und eine Minecraft-Welt zu verwalten. Die Mod verbindet ein Performance-HUD und lokale Diagnose mit konfigurierbaren Serveroptimierungen. Für andere Mods stellt FrameGuard außerdem Schnittstellen für bewegliche Schiffe und Maschinen bereit.

Diese Wiki dokumentiert **FrameGuard 0.6.4** für NeoForge 1.21.1 und Forge 1.20.1. Die **0.6.4-beta.1 für Forge 1.16.5** hat einen eigenen Funktionsumfang und eine separate Anleitung. Versionsspezifische Unterschiede sind auf den jeweiligen Seiten gekennzeichnet.

## Was kann ich mit FrameGuard machen?

- **Ruckler einordnen.** Vergleiche im [HUD](Spieler#hud-bedienen) deine Framezeit mit Ping und Server-TPS. Die persönliche Sichtweite, Partikel und Darstellung lassen sich unabhängig voneinander einstellen.
- **Eine Welt verwalten.** Die [Serveranleitung](Serverbetrieb) erklärt, wie du Lagerbewegungen nachsiehst, hohe Ticklast lokalisierst und einzelne Chunks oder ein ganzes Rechteck nach Bestätigung neu generierst.
- **Auf beweglichen Schiffen spielen.** Seit 0.6.0 stellt FrameGuard die Technik für Decks, gemeinsame Inventare, bewegliche Blöcke und Maschinen bereit. Eine Integrationsmod bestimmt, wie du ein Schiff baust und steuerst. [An Bord spielen](Spieler#an-bord-eines-frameguard-schiffs)
- **Ein Schiff als Operator finden.** Für FrameGuard-Schiffe beginnt der Befehl auf Forge mit `/frameguard ship`, auf NeoForge mit `/frameguard structure`. Auf NeoForge gehört `/frameguard ship` zur optionalen Aeronautics-/Sable-Verwaltung. [Befehle und Rechte](Serverbetrieb)
- **Eine eigene Mod anbinden.** Die [Entwickleranleitung](API) erklärt die Struktur-API und die Blacklist-API. Unter **Mods → FrameGuard → Konfigurieren** kannst du die lokalen Einstellungen bearbeiten und sehen, welche Funktionen Integrationen anfordern.

### Was 0.6.4 auf Forge und NeoForge ergänzt

- FrameGuard priorisiert wartende Chunks in Bewegungsrichtung. Unter passender Weltgenerierung spart ein Cache wiederholte Vorbereitung der Strukturdekoration. Bei konkurrierenden WorldGen-Dateien aus Mods oder Datapacks kannst du gezielt eine Quelle bevorzugen.
- Regionale Lastwarnungen zeigen Position, geschätzte Tickzeit und die größte erfasste Ursache. WorldGen-Hinweise werden für OPs alle fünf Minuten gebündelt. Die Befehlsantworten gehen an die ausführende Person und ins Log.
- Geeignete Mobs desselben Typs werden an derselben Blockposition zu einem beschrifteten Stapel zusammengefasst. Bei installiertem Create pausiert FrameGuards Boden-Item-Zusammenführung.
- Der Live-Chunk-Reset verarbeitet ausgewählte Rechtecke. Für Spieler lässt sich der Systemchat während der ersten Sekunde eines Beitritts filtern. FrameGuard übernimmt beim Update vorhandene Einstellungen und setzt gezielt geänderte Standardwerte einmalig.
- Geräusche und Partikel können an schiffslokalen Positionen ausgelöst werden. Die erweiterten Physik-, Maschinen- und Integrationsschnittstellen aus NeoForge 0.6.3 sind in der [Entwickleranleitung](API) gekennzeichnet.

## Passende Ausgabe auswählen

| Edition | Minecraft | Modloader mindestens | Java |
| --- | --- | --- | --- |
| NeoForge **0.6.4** | **1.21.1** | **NeoForge 21.1.262** | **21** |
| Forge **0.6.4** | **1.20.1** | **Forge 47.4.20** | **17** |
| [Forge-1.16.5-Beta](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Forge-1.16.5-Beta) **0.6.4-beta.1** | **1.16.5** | **Forge 36.2.42** | **8** |

Installiere genau eine passende FrameGuard-Moddatei im `mods`-Ordner deiner Instanz. FrameGuard selbst hat keine Pflichtabhängigkeit zu Create, Sable, FAB, Iris oder Sodium. Erweiterungen und Shaderpacks haben eigene Anforderungen. [Offizielle Dateien auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

| Installation | Verfügbare Funktionen |
| --- | --- |
| Nur Client | FPS, Framezeiten und Ping im HUD, Clientoptimierungen, persönliche Sichtweite, Fenstermodus, optionale Shaderpacks und lokaler Diagnoseexport |
| Nur dedizierter Server | TPS-Erfassung, Item- und XP-Systeme, Trichter- und TNT-Optimierungen, Chunk-Steuerung, Lagerhistorie, Item-Banns und Weltwerkzeuge |
| Client und Server | Zusätzlich die jeweils gemeinsam unterstützten Funktionen, etwa Server-TPS im HUD oder die Darstellung und Bedienung von Schiffen mit passender Integration |
| Einzelspieler oder selbst gehostete LAN-Welt | Der Client und der integrierte Server verwenden die lokale FrameGuard-Installation. Mitspieler benötigen FrameGuard nur für deren eigene Clientfunktionen und gemeinsam genutzte Erweiterungen. |

**Mehrspieler.** FrameGuard kann auf einer Seite fehlen, und unterschiedliche FrameGuard-Versionen können zusammenspielen. Gemeinsame Funktionen wie Server-TPS im HUD verwenden kompatible Datenkanäle. Neuere Funktionen bleiben aus, wenn die Gegenstelle den jeweiligen Kanal nicht unterstützt. Die lokale Startprüfung der signierten modernen Ausgaben ist unter [Fehlerbehebung](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#herkunft-eines-offiziellen-builds-pr%C3%BCfen) erklärt.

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
| [Forge-1.16.5-Beta](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Forge-1.16.5-Beta) | Installation, Funktionsumfang, Befehle und Blacklist-API für Minecraft 1.16.5 |

## Lizenz

[Offizielle FrameGuard-Lizenz auf CurseForge einsehen](https://www.curseforge.com/minecraft/mc-mods/frameguard/license)

- [FrameGuard auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard)
- [FrameGuard Aeronautics Bridge](https://www.curseforge.com/minecraft/mc-mods/frameguard-aeronautics-bridge)
- [FrameGuard GitHub-Wiki](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki)
- [FrameGuard Discord](https://discord.gg/hH7mPYR9vG)
