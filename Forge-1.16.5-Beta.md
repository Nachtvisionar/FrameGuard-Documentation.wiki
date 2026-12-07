# FrameGuard 0.6.4-beta.1 für Forge 1.16.5

Diese Seite gilt für die Beta zu **Minecraft 1.16.5** mit **Forge ab 36.2.42** und **Java 8**. FrameGuard läuft eigenständig und bietet getrennte Client- und Serverfunktionen. Client und Server können FrameGuard unabhängig voneinander verwenden. Server-TPS im HUD setzen einen kompatiblen FrameGuard-Server voraus. [Offizielle Dateien auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard/files)

## Installation und Konfiguration

Lege `frameguard-0.6.4-beta.1-forge-1.16.5.jar` in den `mods`-Ordner des 1.16.5-Profils oder deines dedizierten Servers. FrameGuard erzeugt unter `config/frameguard/` die zur Installation passenden Dateien. Sichere ein vorhandenes Profil und die Welt vor einem Wechsel auf die Beta.

| Datei | Einstellungen |
| --- | --- |
| `frameguard-client.toml` | HUD, Verdeckungsprüfung, Sichtweite, Chatfilter, Fenstermodus und lokaler Diagnoseexport |
| `frameguard-server.toml` | Serverdiagnosen, Mob- und Item-Systeme, TNT, Item-Banns und Befehlsrechte |
| `frameguard-blacklist.toml` | Ausnahmen für Entity- und Itemtypen, Dimensionen und Diagnosepfade sowie Freigaben für API-Einträge |

Öffne **Mods → FrameGuard → Konfigurieren**, um die lokale Datei auszuwählen. Servereinstellungen in diesem Menü gelten für die eigene Installation. Der Betreiber eines entfernten dedizierten Servers verwaltet dessen Dateien.

## Für Spieler

- **F9** schaltet das HUD um. **F10** wechselt zwischen Normal, Advanced und Debug. **Alt+F9** setzt die laufende Messung zurück. Das HUD zeigt FPS, Framezeiten, Ping und verfügbare Server-TPS. In den erweiterten Modi sind zusätzliche Framezeit- sowie RAM- und CPU-Werte verfügbar.
- `performance.client.adaptive_view_distance.enabled` steuert die adaptive Sichtweite. Standardmäßig sinkt sie unter **45 FPS** und steigt ab **55 FPS**. Die Schwelle muss 40 aktive Ticks lang erfüllt sein, und zwischen Änderungen liegen mindestens **2.000 aktive Ticks**.
- `performance.client.occlusion_culling.enabled` ist standardmäßig aus. Der davon getrennte Entity Render Guard ist aktiv und kann die Darstellung in dichten Ansammlungen begrenzen.
- `display.borderless_window` aktiviert das rahmenlose Fenster. Schalte dafür den Minecraft-Vollbildmodus aus. `session.quiet_join_chat` filtert System-Chatmeldungen in der ersten Sekunde nach dem Beitritt. Spielerchat bleibt sichtbar.
- `/frameguard exportlogs` erzeugt ein lokales Diagnosepaket im Spielordner unter `frameguard-exports/`. Prüfe den Inhalt vor dem Weitergeben.

## Für Server und Modpacks

Die Beta führt passende XP-Orbs und Boden-Items zusammen. Spieler-Drops können vorübergehend geschützt werden. Bei erkanntem Create pausiert FrameGuards Boden-Item-Zusammenführung. Dazu kommen Cleanup, Item-Banns, die TNT-Bremse bei Überlast und der optionale Cramming-Schutz für leere Rüstungsständer.

Mob-Stapel unterstützen ausgewählte Vanilla-Monster an derselben Blockposition, darunter Witherskelette, normale Skelette und Spinnen. Ein wirksamer Spielerangriff entfernt ein Exemplar. Chunk-Aktivität und Tickzeit erscheinen in der WorldGen-Diagnose. Die Beta bündelt deren Meldungen für OPs.

| Befehl | Wirkung |
| --- | --- |
| `/frameguard build` | Laufende FrameGuard-Ausgabe anzeigen. |
| `/frameguard status` | Status der Serverfunktionen anzeigen. |
| `/frameguard betterworldgen status` | Status der Chunk- und Tickdiagnose anzeigen. |
| `/frameguard item ban` | Item in der Hand bannen. |
| `/frameguard item list` oder `/frameguard item banlist` | Gebannte Item-IDs anzeigen. |
| `/frameguard item unban <item_id>` | Eine Item-ID künftig wieder zulassen. |
| `/frameguard warnings enable` und `/frameguard warnings disable` | OP-Chat-Hinweise einschalten oder ausblenden. |
| `/frameguard warnings set <Typ> <true\|false>` | Einzelnen Typ regeln. Verfügbare Typen sind `worldgen_chunk_activity` und `worldgen_server_load`. |

Für die Adminbefehle gilt standardmäßig OP-Stufe 3. Ändere sie über `commands.permission_level`. `build` dient der Versionsanzeige. Die moderne Schiffs- und Maschinen-API, der Shader-Renderer, Live-Chunk-Reset, Lagerhistorie, regionale Lastmessung, erweiterte WorldGen-Entlastung sowie Hopper- und Truhenoptimierungen stehen in der Beta noch aus.

## Blacklist-API für Java 8

Binde die für 1.16.5 bestimmte FrameGuard-JAR beim Kompilieren ein. Registriere eine Regel beim Mod-Setup mit deiner eigenen Mod-ID. Bei einer optionalen Integration prüfe zuerst über `ModList.get().isLoaded("frameguard")`, ob FrameGuard vorhanden ist, und referenziere seine API erst im optionalen Integrationscode. Die String-Überladung akzeptiert eine registrierte ID mit Namensraum. Ersetze die Platzhalter durch die IDs deiner Mod.

```java
import de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi;

FrameGuardBlacklistApi.RegistrationResult result =
        FrameGuardBlacklistApi.registerAlwaysRenderedEntity("examplemod", "examplemod:vehicle");
```

Dasselbe Muster gilt etwa für `registerProtectedGroundItem`, `registerMobStackingProtectedEntity`, `registerNeverScannedPath` und `registerNeverExportedPath`. Prüfe das Ergebnis der Registrierung. Die Freigabe für Laufzeiteinträge steht unter `[api]` in der Blacklist. Der Betreiber kann Registrierungen ablehnen. [Blacklist und Entwicklerhinweise](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki/Blacklist)

## Herkunft der Datei

Die Mod verwendet Java 8 und kann auch außerhalb eines CurseForge-Profils starten. Das Veröffentlichungspaket enthält eine separate Möglichkeit zur Offline-Signaturprüfung des unveränderten Archivs. Der dazugehörige Verifier verwendet Java 17 und läuft außerhalb des Spiels. [Zurück zur FrameGuard-Wiki](https://github.com/Nachtvisionar/FrameGuard-Documentation/wiki)
