# FrameGuard Wiki

FrameGuard verbindet ein Performance-HUD und lokale Diagnose mit einstellbaren Optimierungen für Minecraft-Clients und Server. Die Mod hilft dabei, Ursachen für Ruckler einzugrenzen und unnötige Arbeit bei der Darstellung, beim Chunk-Versand und in stark belasteten Welten zu reduzieren.

Diese Wiki beschreibt **FrameGuard 0.6.0** für Forge und NeoForge. Wähle im [Dateibereich auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard/files) deine Minecraft-Version und deinen Modloader. Die Schiffs- und Maschinenfunktionen auf diesen Seiten setzen 0.6.0 voraus.

## Was kann ich mit FrameGuard machen?

- **Ruckler einordnen.** Vergleiche im [HUD](Spieler#hud-bedienen) deine Framezeit mit Ping und Server-TPS. Die persönliche Sichtweite, Partikel und Darstellung lassen sich unabhängig voneinander einstellen.
- **Eine Welt verwalten.** Die [Serveranleitung](Serverbetrieb) erklärt, wie du aufgezeichnete Lagerbewegungen nachsiehst, einen Chunk mit Bestätigung neu generierst und die Änderung bei Bedarf rückgängig machst.
- **Auf beweglichen Schiffen spielen.** Seit 0.6.0 stellt FrameGuard die Technik für Decks, gemeinsame Inventare, bewegliche Blöcke und Maschinen bereit. Eine Integrationsmod bestimmt, wie du ein Schiff baust und steuerst. [An Bord spielen](Spieler#an-bord-eines-frameguard-schiffs)
- **Ein Schiff als Operator finden.** Für FrameGuard-Schiffe beginnt der Befehl auf Forge mit `/frameguard ship`, auf NeoForge mit `/frameguard structure`. Auf NeoForge gehört `/frameguard ship` zur optionalen Aeronautics-/Sable-Verwaltung. [Befehle und Rechte](Serverbetrieb)
- **Eine eigene Mod anbinden.** Die [Entwickleranleitung](API) erklärt die Struktur-API und die Blacklist-API. Unter **Mods → FrameGuard → Konfigurieren** kannst du die lokalen Einstellungen bearbeiten und sehen, welche Funktionen Integrationen anfordern.

## Passende Ausgabe auswählen

| Edition | Minecraft | Mindestversion des Loaders | Java |
| --- | --- | --- | --- |
| Forge | 1.20.1 | Forge 47.4.20 | Java 17 |
| NeoForge | 1.21.1 | NeoForge 21.1.230 | Java 21 |

Verwende genau eine FrameGuard-JAR für die Minecraft-Version und den Loader deiner Instanz. Client und Server verwenden im Mehrspieler dieselbe passende Edition, sofern beide FrameGuard installiert haben.

| Installation | Welche Funktionen stehen zur Verfügung? |
| --- | --- |
| Nur auf dem Client | HUD, persönliche Sichtweite, Render- und Partikeloptimierungen, Fenstermodus, experimentelle Shaderpacks und lokaler Diagnoseexport |
| Nur auf dem dedizierten Server | Item- und XP-Systeme, Trichter- und TNT-Optimierungen, Serverdiagnose, Chunk-Steuerung, Lagerhistorie, Chunk-Reset und Item-Banns. Spieler brauchen FrameGuard für diese Serverfunktionen nicht auf ihrem Client. |
| Auf beiden Seiten | Client- und Serverfunktionen. Der Client kann den vom Server übertragenen TPS-Wert anzeigen. Mit einer passenden Integration können Spieler FrameGuard-Schiffe sehen und an Bord interagieren. |
| Einzelspieler | Die lokale Installation stellt sowohl die Clientfunktionen als auch die Funktionen des integrierten Servers bereit. |

## Anleitungen

| Seite | Inhalt |
| --- | --- |
| [Für Spieler](Spieler) | Installation, Tasten, HUD, Sichtweite, Shaderpacks und Bedienung an Bord |
| [Für Modpack-Ersteller](Modpacks) | Ausgaben auswählen, Configs verteilen, Upgrade vorbereiten, Kompatibilität und Last testen |
| [Serverbetrieb und Befehle](Serverbetrieb) | Chunk-Entlastung, Farmen, Lagerhistorie, Schiffsverwaltung und Befehlsrechte |
| [Konfiguration](Konfiguration) | Dateien, Schalter und Zeitprofile mit TOML-Beispielen |
| [Blacklist](Blacklist) | IDs und Mod-Namespaces ausnehmen, Dateizugriffe begrenzen und API-Zugriff steuern |
| [API für Mod-Entwickler](API) | Gradle, Java-Beispiele, Struktur- und Maschinen-API, Blacklist und Funktionsfreigaben |
| [Diagnose und Fehlerbehebung](Fehlerbehebung) | Startprobleme, verschwundene Objekte, Ruckler, Diagnose-ZIP und Signaturprüfung |

> **Vor dem Update auf 0.6.0** – beim ersten Start nach dem Versionswechsel ersetzt FrameGuard seine aktiven Client-, Server- und Blacklist-Konfigurationen durch die Standards des Builds. Sichere eigene Grenzwerte, Item-Banns, Ausnahmen und API-Freigaben vorher. Übertrage die benötigten Werte nach dem ersten Start in die neu erzeugten Dateien.

## Lizenz

FrameGuard erscheint unter **All Rights Reserved**. Die unveränderte JAR darf auf privaten und öffentlichen Servern und in kostenlosen Modpacks verwendet werden. Angepasste FrameGuard-Configs dürfen weitergegeben werden. Freiwillige Spenden sind erlaubt, solange Download und Zugang zu FrameGuard kostenlos bleiben. Verkauf der Mod, Weitergabe modifizierter JARs oder des Quellcodes sowie die Ausgabe als eigenes Werk sind untersagt. Die gesonderten Nutzungsbedingungen der öffentlichen Struktur-API erlauben das Entwickeln und Veröffentlichen eigener Integrationsmods. [Offizielle Projektseite](https://www.curseforge.com/minecraft/mc-mods/frameguard)

- [FrameGuard auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard)
- [FrameGuard Discord](https://discord.gg/hH7mPYR9vG)
