# FrameGuard für Spieler

## Installieren oder aktualisieren

1. Öffne das Profil deiner Welt oder deines Modpacks im Launcher und prüfe Minecraft-Version und Modloader.
2. Verwende für Forge die Ausgabe für Minecraft **1.20.1** mit Java **17** oder für NeoForge die Ausgabe für **1.21.1** mit Java **21**. Die Mindestversionen der Loader stehen auf der [Startseite](Home).
3. Schließe Minecraft, öffne den Spielordner dieses Profils und lege die passende FrameGuard-JAR in `mods`.
4. Beim Update auf 0.6.0 sichere vorher `config/frameguard/`. Ersetze die bisherige FrameGuard-JAR durch die neue und starte das Profil einmal. Trage eigene Einstellungen danach in die neu erzeugten Dateien ein.
5. Öffne die Welt oder verbinde dich mit dem Server. Auf einem Server ohne FrameGuard bleiben HUD, lokale Darstellung und Diagnoseexport verfügbar. Für Server-TPS benötigt der Server eine kompatible FrameGuard-Installation mit aktivierter TPS-Synchronisierung.

## HUD bedienen

| Standardtaste | Funktion |
| --- | --- |
| **F9** | HUD ein- oder ausblenden |
| **F10** | Zwischen Normal, Advanced und Debug wechseln |
| **Alt + F9** | FrameGuard-Messwerte der Sitzung zurücksetzen |

Die Belegung findest du in der Minecraft-Steuerung unter **FrameGuard**. Position, Abstände, Sichtbarkeit einzelner Werte und Warnfarben kannst du im FrameGuard-Menü oder über die [Client-Config](Konfiguration) ändern. Sitzungsoptionen bestimmen, ob Messwerte beim Beitritt oder Verlassen zurückgesetzt werden.

| Modus | Werte |
| --- | --- |
| Normal | FPS, aktuelle Framezeit, Ping und FrameGuard-Serverstatus, abhängig von der Auswahl |
| Advanced | Zusätzlich Server-TPS, Durchschnitt, P99, maximale Framezeit, 1% Low FPS und auf Wunsch der Status der Clientoptimierungen |
| Debug | Zusätzlich verfügbare CPU-, RAM- und GPU-Werte sowie optionale Zähler zur Sichtbarkeitsprüfung |

### Messwerte einordnen

- **FPS** sind die dargestellten Bilder pro Sekunde. **Framezeit** misst die Dauer pro Bild in Millisekunden. 60 gleichmäßige FPS entsprechen etwa 16,7 ms pro Bild. Eine einzelne hohe Framezeit kann als Ruckler sichtbar werden, obwohl die durchschnittlichen FPS gut sind.
- **P99** ist die Framezeit, bei der ungefähr 99 Prozent der gemessenen Frames gleich schnell oder schneller waren. **1% Low FPS** beschreibt den langsamen Rand der Messung. Niedrige 1% Lows bei guten Durchschnitts-FPS helfen, ungleichmäßige Darstellung zu erkennen.
- **TPS** misst Server-Ticks pro Sekunde. Minecraft zielt auf 20 TPS. Schlechte TPS fallen etwa durch verzögerten Blockabbau oder träge Maschinen auf.
- **Ping** misst die Verzögerung zur Gegenstelle. Hoher Ping kann Bewegung und Interaktionen verzögern, während die lokale Darstellung flüssig bleibt.
- **N/A** bedeutet, dass für diesen Wert gerade keine geeignete Messung vorliegt. Das ist bei GPU-Daten auf manchen Systemen und bei TPS auf Servern ohne FrameGuard möglich.

## Persönliche Sichtweite einstellen

Die Automatik verwendet deine Minecraft-Sichtweite als Obergrenze. Unter 45 FPS kann sie die effektive Sichtweite senken. Von 45 bis unter 55 FPS hält sie die aktuelle Stufe. Ab 55 FPS kann sie die Reichweite schrittweise bis zu deiner eingestellten Obergrenze anheben. Die Standards sehen einen Schritt von einem Chunk, eine Untergrenze von vier Chunks innerhalb der vom Spieler gewählten Reichweite und mindestens 40 aufeinanderfolgende aktive Ticks im gleichen FPS-Bereich vor. Zusätzlich prüft FrameGuard den gleitenden FPS-Durchschnitt und wartet das gewählte Zeitprofil ab.

Aktiv zählen Ticks in einer laufenden Welt mit fokussiertem Spielfenster und ohne geöffnetes Menü oder Ladeanzeige. Beim Standardprofil müssen zwischen automatischen Chunk-Aktionen mindestens 2.000 aktive Ticks **und** 100 Sekunden Echtzeit vergehen. Auch die erste automatische Anpassung nach dem Beitritt wartet auf dieses Intervall. Ein FPS-Limit oder VSync unter 55 FPS kann die Rückkehr zur eingestellten Sichtweite verhindern. Wenn du eine feste Reichweite möchtest, schalte die Automatik aus.

**Feste Sichtweite wählen**

- Öffne **Mods → FrameGuard → Konfigurieren → frameguard-client.toml**. Suche nach `adaptive_view_distance`, schalte `performance.client.adaptive_view_distance.enabled` aus und klicke auf **Speichern**.
- Alternativ stoppe Minecraft und setze in `config/frameguard/frameguard-client.toml` unter `[performance.client.adaptive_view_distance]` den vorhandenen Wert `enabled = false`. Starte das Profil neu.
- Wenn du die Automatik im laufenden Spiel abschaltest, beachtet die automatische Rückkehr zur gewählten Sichtweite noch das Zeitprofil. Den Minecraft-Regler kannst du direkt verwenden.

Forge begrenzt lokal die Darstellung, während der 1.20.1-Server seine Chunk-Zustellung serverweit verwaltet. NeoForge 1.21.1 kann zusätzlich die persönliche Distanzanforderung des Clients bei der Chunk-Zustellung berücksichtigen. Die Server-Sichtweite bleibt in beiden Editionen Sache des Servers.

## Fenstermodus und Shaderpacks

Öffne in Minecraft **Optionen → Grafikeinstellungen**. Unter **Fenstermodus** stehen **Fenster**, **Rahmenloses Fenster** und **Vollbild** zur Auswahl. Das rahmenlose Fenster füllt den aktuellen Monitor in Desktopauflösung.

1. Öffne im Grafikmenü **FrameGuard-Shaderpacks** und klicke auf **Shaderordner öffnen**. Das öffnet den `shaderpacks`-Ordner dieses Minecraft-Profils.
2. Lege das Shaderpack als ZIP in diesen Ordner. Klicke auf **Liste aktualisieren** und wähle die ZIP unter **Shaderpack** aus.
3. Klicke auf **Übernehmen** und kehre ins Spiel zurück. FrameGuard lädt das Pack beim Rendern der Welt. Der Status **Shaderpack aktiv** zeigt an, dass die ausgewählte ZIP gerendert wird. Zum Ausschalten wähle **Aus** und klicke erneut auf **Übernehmen**.

Der experimentelle Renderer ist standardmäßig ausgeschaltet. Complementary Unbound r5.9.3 wurde ohne Iris und Sodium getestet. Beim Aktivieren kann die Darstellung kurz stocken. Bei Wasser und Transparenz sind Darstellungsfehler möglich. **Adaptive Wasserreflexionen** reduziert in unterstützten Packs den Aufwand für entfernte Reflexionen und lässt sich im selben Menü abschalten. [Shaderprobleme eingrenzen](Fehlerbehebung#shaderpack-fehlt-oder-die-grafik-bleibt-gleich)

## An Bord eines FrameGuard-Schiffs

Wenn dein Modpack eine Integration für FrameGuard-Schiffe enthält, findest du die Anleitung zum Bauen und Steuern bei dieser Mod. Auf einem freigegebenen Deck kannst du dich bewegen, beim Drehen mitfahren und abspringen. Richte das Fadenkreuz in der Egoperspektive aus deiner normalen Blockreichweite auf einen Schiffsblock. Bei aktivierter Markierung siehst du, welchen Block du triffst.

- **Benutzen:** Öffne eine unterstützte Truhe, ein Fass, eine Werkbank oder einen Ofen mit der normalen Benutzen-Taste. Zwei Spieler können dieselbe Truhe öffnen und sehen denselben Inhalt.
- **Bauen und Abbauen:** Ob du an Bord Blöcke setzen oder entfernen darfst, entscheidet die Integrationsmod. Die Erlaubnis, ein Inventar zu öffnen, kann davon abweichen.
- **Darstellung prüfen:** Öffne **Mods → FrameGuard → Konfigurieren → frameguard-client.toml**. Unter `[structure_rendering]` steuert `enabled` die Blockmodelle und `special` die besonderen Darstellungen, etwa den Truhendeckel. Unter `[structure_targeting]` steuert `enabled` die Markierung am Fadenkreuz. Diese Einstellungen gelten für deine eigene Ansicht.

Wenn du ein Schiff vermisst, kann ein Operator seine UUID in der passenden Schiffsliste nachsehen. [Schiffsverwaltung und Befehlsrechte](Serverbetrieb)

## Wenn Objekte oder Effekte fehlen

**Entity Render Guard** begrenzt die Darstellung weiter entfernter lebender Entities bei großen Ansammlungen. Schutzregeln berücksichtigen unter anderem Spieler, benannte oder gezähmte Kreaturen, Bosse und nahe Entities. **Wandverdeckung** prüft unabhängig davon, ob das komplette Objekt hinter einer massiven Wand liegt. Fensteröffnungen, unklare Abdeckung und geschützte Objekte bleiben sichtbar. Die Welt und die Server-Simulation laufen bei beiden Funktionen weiter.

Für ein wichtiges Mod-Fahrzeug wie ein Schiff verwende die tatsächliche **Entity-Typ-ID**. Ein sichtbarer Teil kann alternativ eine Block-Entity oder ein eigener Mod-Renderer sein. Dann ist eine andere Ausnahme nötig. [Blacklist mit Beispielen](Blacklist)

Wenn eine Kiste, eine Karte oder ein Itemrahmen falsch dargestellt wird, teste den passenden Schalter unter `[performance.client.static_storage_rendering]`. Für Rauch oder Partikel einer Maschine kommen `particle_budget`, `tnt_smoke` und eine gezielte Partikel-Ausnahme infrage. Die [Fehlerbehebung](Fehlerbehebung) hilft dabei, die betroffene Funktion einzugrenzen.

## Lokales Diagnosepaket erzeugen

Gib im Minecraft-Chat `/frameguard exportlogs` ein. Warte auf die Rückmeldung und öffne im Profilordner `frameguard-exports/`. Die ZIP enthält standardmäßig die gefilterte Analyse. Öffne zuerst `analysis/summary.txt` und prüfe das Archiv, bevor du es an den Support weitergibst. [Diagnose und Datenschutz](Fehlerbehebung)

[Zur Startseite](Home)
