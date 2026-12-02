# FrameGuard Wiki

FrameGuard hilft dir, Ruckler einzuordnen, die Darstellung auf dem Client zu entlasten und eine Minecraft-Welt zu verwalten. Die Mod verbindet ein Performance-HUD und lokale Diagnose mit konfigurierbaren Serveroptimierungen. Für andere Mods stellt FrameGuard außerdem Schnittstellen für bewegliche Schiffe und Maschinen bereit.

Diese Wiki beschreibt **NeoForge 0.6.3** und den separaten **Forge-Stand 0.6.1**. Angaben zur neuen Physik- und Maschinen-API, zur lokalen Startprüfung und zur Config-Migration gelten für NeoForge 0.6.3, sofern die jeweilige Seite keinen anderen Stand nennt.

## Was kann ich mit FrameGuard machen?

- **Ruckler einordnen.** Vergleiche im [HUD](Spieler#hud-bedienen) deine Framezeit mit Ping und Server-TPS. Die persönliche Sichtweite, Partikel und Darstellung lassen sich unabhängig voneinander einstellen.
- **Eine Welt verwalten.** Die [Serveranleitung](Serverbetrieb) erklärt, wie du aufgezeichnete Lagerbewegungen nachsiehst, einen Chunk mit Bestätigung neu generierst und die Änderung bei Bedarf rückgängig machst.
- **Auf beweglichen Schiffen spielen.** Seit 0.6.0 stellt FrameGuard die Technik für Decks, gemeinsame Inventare, bewegliche Blöcke und Maschinen bereit. Eine Integrationsmod bestimmt, wie du ein Schiff baust und steuerst. [An Bord spielen](Spieler#an-bord-eines-frameguard-schiffs)
- **Ein Schiff als Operator finden.** Für FrameGuard-Schiffe beginnt der Befehl auf Forge mit `/frameguard ship`, auf NeoForge mit `/frameguard structure`. Auf NeoForge gehört `/frameguard ship` zur optionalen Aeronautics-/Sable-Verwaltung. [Befehle und Rechte](Serverbetrieb)
- **Eine eigene Mod anbinden.** Die [Entwickleranleitung](API) erklärt die Struktur-API und die Blacklist-API. Unter **Mods → FrameGuard → Konfigurieren** kannst du die lokalen Einstellungen bearbeiten und sehen, welche Funktionen Integrationen anfordern.

**Neu in NeoForge 0.6.3:**

- Präzisere Körperkontakte mit Kontaktpunkt, Normale und relativer Geschwindigkeit am Berührungspunkt. Integrationen können die Gleitbewegung vorgeben und bestätigte Kollisionsauflösungen beobachten.
- Weltfeste Gelenkanker, zusätzliche Rumpfverbindungen über Luftlücken sowie Ereignisse für Teilung, Zusammenbau, Rückstoß und Lebenszyklus.
- Gespeicherte Schiffs-Ladeansprüche, graphbasierte Ladegruppen, räumliche Abfragen für Schiffe, Blöcke und Maschinen sowie gefilterte Strahl- und Geschossabfragen.
- Baupläne mit Maschinenzuständen, native Rumpfänderungen über mehrere Server-Ticks und getrennt steuerbare Physikzeit und Maschinenzeit.
- Lokale Prüfung der offiziellen NeoForge-JAR beim Start. Der Serverbeitritt prüft keine identische FrameGuard-Datei auf der Gegenstelle.

Die FrameGuard-API liefert die Technik für Fahrzeuge. Eine Integrationsmod bestimmt weiterhin, wie Spieler ein Schiff bauen, bedienen und steuern. Die neuen Schnittstellen allein garantieren keine Kompatibilität mit jedem Aeronautics-Add-on oder Renderer. [API für Integrationen](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/API)

## Passende Ausgabe auswählen

| Edition | Minecraft | Modloader mindestens | Java |
| --- | --- | --- | --- |
| NeoForge **0.6.3** | **1.21.1** | **NeoForge 21.1.262** | **21** |
| Forge **0.6.1** | **1.20.1** | **Forge 47.4.20** | **17** |

Installiere genau eine passende FrameGuard-Moddatei im `mods`-Ordner deiner Instanz. FrameGuard selbst hat keine Pflichtabhängigkeit zu Create, Sable, FAB, Iris oder Sodium. Erweiterungen und Shaderpacks haben eigene Anforderungen. [Offizielle Dateien auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

| Installation | Verfügbare Funktionen |
| --- | --- |
| Nur Client | FPS, Framezeiten und Ping im HUD, Clientoptimierungen, persönliche Sichtweite, Fenstermodus, optionale Shaderpacks und lokaler Diagnoseexport |
| Nur dedizierter Server | TPS-Erfassung, Item- und XP-Systeme, Trichter- und TNT-Optimierungen, Chunk-Steuerung, Lagerhistorie, Item-Banns und Weltwerkzeuge |
| Client und Server | Zusätzlich die jeweils gemeinsam unterstützten Funktionen, etwa Server-TPS im HUD oder die Darstellung und Bedienung von Schiffen mit passender Integration |
| Einzelspieler oder selbst gehostete LAN-Welt | Der Client und der integrierte Server verwenden die lokale FrameGuard-Installation. Mitspieler benötigen FrameGuard nur für deren eigene Clientfunktionen und gemeinsam genutzte Erweiterungen. |

**Mehrspieler mit NeoForge 0.6.3.** FrameGuard darf auf jeder Seite fehlen. Client und Server dürfen unterschiedliche FrameGuard-Versionen einsetzen. Jede gemeinsame Funktion verwendet ihren eigenen kompatiblen Netzwerkkanal. Wenn ein älterer Server TPS-Daten senden kann, bleibt die TPS-Anzeige verfügbar. Eine neuere Schiffsfunktion bleibt aus, sobald die Gegenstelle ihr Protokoll nicht unterstützt. Ein früherer 0.6.3-Build mit strikter DRM-Beitrittssperre muss auf dem Server durch den aktualisierten Build ersetzt werden. [Startprüfung und Herkunft](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Fehlerbehebung#herkunft-eines-offiziellen-builds-pr%C3%BCfen)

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

## Lizenz

[Offizielle FrameGuard-Lizenz auf CurseForge einsehen](https://www.curseforge.com/minecraft/mc-mods/frameguard/license)

- [FrameGuard auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard)
- [FrameGuard Aeronautics Bridge](https://www.curseforge.com/minecraft/mc-mods/frameguard-aeronautics-bridge)
- [FrameGuard GitHub-Wiki](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki)
- [FrameGuard Discord](https://discord.gg/hH7mPYR9vG)
