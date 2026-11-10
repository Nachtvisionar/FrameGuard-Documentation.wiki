# FrameGuard Wiki

FrameGuard verbindet ein Performance-HUD und lokale Diagnose mit einstellbaren Optimierungen für Minecraft-Clients und Server. Die Mod hilft dabei, Ursachen für Ruckler einzugrenzen und unnötige Arbeit bei der Darstellung, beim Chunk-Versand und in stark belasteten Welten zu reduzieren.

Diese Wiki beschreibt **FrameGuard 0.4.1** für beide Modloader. Welche Datei öffentlich verfügbar ist, steht im Dateibereich des Projekts. Ältere Builds können einen anderen Funktionsumfang haben. [FrameGuard auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

## Passende Ausgabe auswählen

| Edition | Minecraft | Mindestversion des Loaders | Java |
| --- | --- | --- | --- |
| Forge | 1.20.1 | Forge 47.4.20 | Java 17 |
| NeoForge | 1.21.1 | NeoForge 21.1.230 | Java 21 |

Verwende genau eine FrameGuard-JAR für die Minecraft-Version und den Loader deiner Instanz. Client und Server verwenden im Mehrspieler dieselbe passende Edition, sofern beide FrameGuard installiert haben.

| Installation | Welche Funktionen stehen zur Verfügung? |
| --- | --- |
| Nur auf dem Client | HUD, persönliche Sichtweite, Render- und Partikeloptimierungen, lokaler Diagnoseexport |
| Nur auf dem dedizierten Server | Item- und XP-Systeme, Trichter- und TNT-Optimierungen, Serverdiagnose, Chunk-Steuerung und Item-Banns. Spieler brauchen FrameGuard für diese Serverfunktionen nicht auf ihrem Client. |
| Auf beiden Seiten | Client- und Serverfunktionen. Der Client kann zusätzlich den vom Server übertragenen TPS-Wert anzeigen. |
| Einzelspieler | Die lokale Installation stellt sowohl die Clientfunktionen als auch die Funktionen des integrierten Servers bereit. |

## Anleitungen

| Seite | Inhalt |
| --- | --- |
| [Für Spieler](Spieler) | Installation, Tasten, FPS und TPS verstehen, Sichtweite einstellen, Ausnahmen und Diagnoseexport |
| [Für Modpack-Ersteller](Modpacks) | Ausgaben auswählen, Configs verteilen, Upgrade vorbereiten, Kompatibilität und Last testen |
| [Serverbetrieb und Befehle](Serverbetrieb) | Chunk-Entlastung, Farmen, Item-Schutz, Befehle und Berechtigungen |
| [Konfiguration](Konfiguration) | Dateien, Schalter und Zeitprofile mit TOML-Beispielen |
| [Blacklist](Blacklist) | IDs und Mod-Namespaces ausnehmen, Dateizugriffe begrenzen und API-Zugriff steuern |
| [API für Mod-Entwickler](API) | Optionale Gradle-Integration, Java-Beispiele, Methoden und Rückgabewerte |
| [Diagnose und Fehlerbehebung](Fehlerbehebung) | Startprobleme, verschwundene Objekte, Ruckler, Diagnose-ZIP und Signaturprüfung |

> **Update auf 0.4.1:** Beim ersten Start ersetzt FrameGuard seine aktiven Client-, Server- und Blacklist-Konfigurationen durch die Standards des Builds. Sichere eigene Grenzwerte, Item-Banns, Ausnahmen und API-Freigaben vorher. Übertrage die benötigten Werte nach dem ersten Start in die neu erzeugten Dateien.

## Lizenz

FrameGuard erscheint unter **All Rights Reserved**. Die unveränderte JAR darf auf privaten und öffentlichen Servern und in kostenlosen Modpacks verwendet werden. Angepasste FrameGuard-Configs dürfen weitergegeben werden. Freiwillige Spenden sind erlaubt, solange Download und Zugang zu FrameGuard kostenlos bleiben. Verkauf der Mod, Weitergabe modifizierter JARs oder des Quellcodes sowie die Ausgabe als eigenes Werk sind untersagt. [Offizielle Projektseite](https://www.curseforge.com/minecraft/mc-mods/frameguard)

- [FrameGuard auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard)
- [FrameGuard Discord](https://discord.gg/hH7mPYR9vG)## ### # 