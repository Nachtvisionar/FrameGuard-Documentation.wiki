<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>FrameGuard Wiki</span></h1><h2><span>1. Übersicht</span></h2><p><strong><span>FrameGuard</span></strong><span> ist eine konfigurierbare Performance-, Schutz-, Überwachungs- und Diagnose-Mod für Minecraft.</span></p><p><span>Die Mod verbindet Optimierungen für typische Lastquellen mit einem Performance-HUD und Werkzeugen zur Fehleranalyse. Sie eignet sich insbesondere für größere Modpacks, technische Welten, Lager, Farmen sowie Survival- und Citybuild-Server.</span></p><p><span>FrameGuard kann ausgewählte unnötige Berechnungen und Darstellungsarbeit reduzieren. Sie kann jedoch nicht jede Lag-Ursache beseitigen und garantiert kein dauerhaft ruckelfreies Minecraft. Der erreichbare Nutzen hängt unter anderem von Hardware, Welt, Einstellungen und anderen Mods ab.</span></p><p><span>Die einzelnen Systeme lassen sich getrennt konfigurieren. Dadurch können Spieler und Serverbetreiber die benötigten Funktionen auswählen und mögliche Konfliktbereiche gezielt deaktivieren.</span></p><h2><span>2. Unterstützte Editionen</span></h2><p><span>FrameGuard wird als getrennte Forge- und NeoForge-Datei angeboten.</span></p><p><strong><span>Dokumentationsstand: 9. Oktober 2026.</span></strong></p>
Edition | Dokumentierter Modstand | Minecraft | Mindestversion des Modloaders | Java
-- | -- | -- | -- | --
Forge | 0.3.1 | 1.20.1 | Forge 47.4.20 oder neuer, passend zu Minecraft 1.20.1 | 17
NeoForge | 0.2.0 | 1.21.1 | NeoForge 21.1.230 oder neuer, passend zu Minecraft 1.21.1 | 21

<p><span>Eine gemeinsame Registrierung auf beiden Seiten ist möglich, ersetzt aber keine Datenübertragung zwischen getrennten Installationen.</span></p><h3><span>Früher Dateischutz</span></h3><p><span>API-Ausnahmen gelten erst nach dem Registrierungsaufruf.</span></p><p><span>Soll eine Quelle bereits während früher Startphasen oder bei einem unmittelbar nachgeholten Crash-Export geschützt sein, muss die Regel vorher in der manuellen Blacklist stehen.</span></p><p><span>Die API ersetzt deshalb keine dauerhaft konfigurierte Datenschutzregel.</span></p><h3><span>Integration testen</span></h3><p><span>Mindestens prüfen:</span></p><ol start="1"><li><p><span>Eigene Mod ohne FrameGuard.</span></p></li><li><p><span>Eigene Mod mit einer API-fähigen Forge-Ausgabe.</span></p></li><li><p><span>API vollständig deaktiviert.</span></p></li><li><p><span>Eigene Mod-ID gesperrt oder nicht zugelassen.</span></p></li><li><p><span>Richtige Registry-IDs und Pfadmuster.</span></p></li><li><p><span>Wirkung auf der zuständigen Client- beziehungsweise Serverseite.</span></p></li><li><p><span>Erneute Registrierung nach einem Neustart.</span></p></li><li><p><span>Behandlung aller Registrierungsresultate.</span></p></li></ol><p><span>Die registrierende Mod-ID ist kein kryptografischer Herkunftsnachweis. Mods laufen im selben Java-Prozess. Diese API ist eine kooperative Kompatibilitätsschnittstelle, keine Sicherheits-Sandbox.</span></p><h2><span>17. Offizielle Builds prüfen</span></h2><p><span>Signierte offizielle Forge-Dateien enthalten eine digitale Herkunftssignatur.</span></p><p><span>Das interne Ergebnis erscheint im Log und kann serverseitig abgefragt werden:</span></p><pre><code><span>/frameguard authenticity</span></code></pre><p><span>Für eine unabhängige Prüfung dient der separate Verifier. Er benötigt Java 17 oder neuer und keine laufende Minecraft-Installation.</span></p><p><span>Beispiel für die aktuelle Datei:</span></p><pre><code><span>java -jar frameguard-release-verifier.jar frameguard-0.3.1.jar 28781f5ea4ad9067545cc25ddf42540b0f13ab7617c8c65e48a981f6396b4e95</span></code></pre><p><span>Erwartetes erfolgreiches Ergebnis:</span></p><pre><code><span>VERIFIED: Official FrameGuard 0.3.1 Forge build by Nachtvisionar.</span></code></pre><p><span>Der Verifier gehört </span><strong><span>nicht</span></strong><span> in den </span><code><span>mods</span></code><span>-Ordner.</span></p><p><span>Prüfprogramm und erwarteter Fingerabdruck müssen aus einem vertrauenswürdigen offiziellen Kanal stammen.</span></p><p><span>Eine gültige Signatur bestätigt Herkunft und Unverändertheit. Sie garantiert keine Fehlerfreiheit und verhindert weder das Kopieren noch das Dekompilieren einer JAR.</span></p><h2><span>18. Kompatibilität</span></h2><p><span>Mehrere Mods können dieselben Spielbereiche verändern. Besonders relevant sind:</span></p><ul><li><p><span>Explosionen und TNT-Kollisionen.</span></p></li><li><p><span>Item- und XP-Zusammenführung.</span></p></li><li><p><span>Cleanup und Entity-Limits.</span></p></li><li><p><span>Kisten- und Itemrahmendarstellung.</span></p></li><li><p><span>Trichterverarbeitung.</span></p></li><li><p><span>Chunk-Übertragung und Rendering.</span></p></li><li><p><span>Dauerhaft geladene Chunks.</span></p></li></ul><p><span>Bei erkannten Mod-IDs </span><code><span>lithium</span></code><span>, </span><code><span>canary</span></code><span> oder </span><code><span>radium</span></code><span> deaktiviert Forge vorsorglich die überlappenden neuen Explosions- und TNT-Kollisionseingriffe.</span></p><p><span>Damit entfällt auch die über den Explosions-Eingriff eingebundene zusätzliche Drop-Bündelung. Der TNT-Rauchfilter bleibt verfügbar.</span></p><p><span>Diese Erkennung ist keine vollständige Kompatibilitätsgarantie.</span></p><p><span>Bei einem vermuteten Konflikt:</span></p><ol start="1"><li><p><span>Den betroffenen FrameGuard-Bereich deaktivieren.</span></p></li><li><p><span>Verhalten erneut prüfen.</span></p></li><li><p><span>Gegebenenfalls eine gezielte Blacklist-Ausnahme setzen.</span></p></li><li><p><span>Änderungen einzeln testen.</span></p></li></ol><p><span>Eine eigene Shader-Renderunterstützung ist nicht Bestandteil der hier dokumentierten Funktionen oder API.</span></p><h2><span>19. Einrichtung und Updates</span></h2><h3><span>Neue Server einrichten</span></h3><p><span>Nach dem ersten Start besonders sorgfältig prüfen:</span></p><ul><li><p><span>Boden-Item-Cleanup.</span></p></li><li><p><span>Entity Cramming Guard.</span></p></li><li><p><span>Item-Bans.</span></p></li><li><p><span>Optionalen älteren TNT Guard.</span></p></li><li><p><span>Pause oder Entladen dauerhaft geladener Chunks.</span></p></li><li><p><span>Blacklist und API-Freigaben.</span></p></li></ul><p><span>Grenzwerte zuerst in einer Testwelt prüfen. Anschließend TPS, Tickzeiten und Client-Framezeiten unter typischer Last beobachten.</span></p><p><span>Nicht mehrere aggressive Einstellungen gleichzeitig ändern.</span></p><h3><span>Aktualisieren</span></h3><ol start="1"><li><p><span>Changelog der passenden Edition lesen.</span></p></li><li><p><span>Minecraft beziehungsweise Server vollständig beenden.</span></p></li><li><p><span>Welt und Configs sichern.</span></p></li><li><p><span>Alte JAR aus dem aktiven </span><code><span>mods</span></code><span>-Ordner nehmen.</span></p></li><li><p><span>Neue passende JAR einsetzen.</span></p></li><li><p><span>Prüfen, dass nur eine FrameGuard-Version aktiv ist.</span></p></li><li><p><span>Starten und Config sowie Log prüfen.</span></p></li><li><p><span>Wichtige Farmen, Lager und Schutzregeln kontrollieren.</span></p></li></ol><p><span>Bestehende Configs müssen nicht grundsätzlich gelöscht werden.</span></p><p><span>Bei Problemen die Dateien sichern und außerhalb des aktiven Config-Ordners aufbewahren, bevor neue Standarddateien erzeugt werden. Eigene Werte anschließend gezielt übertragen.</span></p><p><span>Forge und NeoForge müssen getrennt aktualisiert werden.</span></p><h2><span>20. Fehlerbehebung</span></h2><h3><span>Minecraft startet nicht</span></h3><p><span>Minecraft-Version, Modloader, Java und Moddatei prüfen. Auch doppelte Dateien und die erste relevante Fehlermeldung im Log kontrollieren.</span></p><h3><span>Das HUD fehlt</span></h3><p><span>Clientinstallation, F9-Belegung, </span><code><span>hud_state.hud_enabled</span></code><span>, Position und mögliche Überschneidungen mit anderen HUDs prüfen.</span></p><h3><span>TPS zeigt N/A</span></h3><p><span>Serverinstallation, TPS-Synchronisierung und empfangenen Serverstatus prüfen.</span></p><h3><span>Ressourcenwerte zeigen N/A</span></h3><p><span>Ressourcenüberwachung, Sichtbarkeitsschalter und verfügbare Messverfahren prüfen. Nicht jede Umgebung stellt jeden Wert bereit.</span></p><h3><span>Items verschwinden</span></h3><p><span>Item-Bans, Cleanup, abgelaufenen Spieler-Drop-Schutz, Entity Cramming und andere Cleanup-Mods prüfen. In Forge zusätzlich die zentralen Ausnahmen kontrollieren.</span></p><h3><span>TNT verhält sich unerwartet</span></h3><p><span>Zunächst prüfen, ob der ältere TNT Guard ausdrücklich freigeschaltet wurde. Danach Profil, TPS-Schwelle, Mengenlimit und Fallback kontrollieren.</span></p><p><span>Bei veränderten Drop-Positionen die Explosions-Drop-Bündelung berücksichtigen.</span></p><h3><span>Chunks erscheinen verzögert</span></h3><p><span>Serverlast, Weltgenerierung, Sichtweite, Übertragungsbudget und Client-Upload-Budget prüfen. Ein sehr kleines Budget kann Lastspitzen glätten, aber den sichtbaren Aufbau verlängern.</span></p><h3><span>Eine Farm oder Maschine pausiert</span></h3><p><code><span>better_worldgen.forced_chunk_relief</span></code><span>, Serverlast, Spielerschutzradius und Ausnahmen prüfen.</span></p><h3><span>Eine Config-Änderung wirkt nicht</span></h3><p><span>Client oder Server vollständig neu starten. Auf richtige Datei, gültige TOML-Struktur und zusätzliche Hauptschalter achten.</span></p><h3><span>Eine API-Ausnahme wirkt nicht</span></h3><p><span>Edition, API-Verfügbarkeit, Registrierungsresultat, Nutzerfreigabe, richtige IDs und zuständige Seite prüfen.</span></p><h3><span>Ein Diagnosepaket enthält weniger Daten als erwartet</span></h3><p><span>Zusammenfassung, Blacklist, Rohdateischalter und Arbeitsgrenzen prüfen. Ein begrenzter Export ist nicht automatisch fehlgeschlagen.</span></p><h3><span>Im Log stehen weiterhin Warnungen</span></h3><p><span>Zwischen FrameGuard-Diagnosen, Warnungen anderer Mods und Meldungen von Minecraft beziehungsweise dem Modloader unterscheiden.</span></p><p><span>Echte Leistungswarnungen werden nicht pauschal unterdrückt. Eine Warnung ist nicht automatisch ein Fehler, sollte bei wiederholten Problemen aber untersucht werden.</span></p><h2><span>21. Modpacks, Lizenz und Support</span></h2><p><span>FrameGuard wird unter </span><strong><span>All Rights Reserved</span></strong><span> veröffentlicht.</span></p><p><span>Unter den Lizenzbedingungen erlaubt sind:</span></p><ul><li><p><span>Nutzung auf privaten und öffentlichen Servern.</span></p></li><li><p><span>Einbindung der unveränderten JAR in kostenlose Modpacks.</span></p></li><li><p><span>Anpassung und Weitergabe von FrameGuard-Konfigurationen.</span></p></li><li><p><span>Freiwillige Spenden, sofern sie keine Voraussetzung für den Zugang sind.</span></p></li></ul><p><span>Nicht erlaubt sind insbesondere:</span></p><ul><li><p><span>Verkauf von FrameGuard oder veränderten Versionen.</span></p></li><li><p><span>Weitergabe veränderter FrameGuard-JARs.</span></p></li><li><p><span>Unberechtigte Veröffentlichung oder Weitergabe des Quellcodes beziehungsweise seiner Assets.</span></p></li><li><p><span>Ausgabe von FrameGuard als eigenes Werk.</span></p></li></ul><p><span>Die Mod soll aus der offiziellen Quelle bezogen werden. Maßgeblich ist die mit der jeweiligen Veröffentlichung gelieferte Lizenz.</span></p><p><span>Die dokumentierte API kann verwendet werden, ohne den FrameGuard-Quellcode zu veröffentlichen oder die FrameGuard-JAR zu verändern.</span></p><p><span>Vor dem Teilen von Diagnosepaketen auch gefilterte Berichte auf persönliche und serverspezifische Informationen prüfen.</span></p><h3><span>Offizielle Links</span></h3><ul><li><p><a href="https://www.curseforge.com/minecraft/mc-mods/frameguard"><span>FrameGuard auf CurseForge</span></a></p></li><li><p><a href="https://discord.gg/hH7mPYR9vG"><span>FrameGuard-Discord-Server</span></a></p></li></ul><p><span>Hilfreich für Fehlermeldungen sind:</span></p><ul><li><p><span>Genaue FrameGuard-Ausgabe.</span></p></li><li><p><span>Minecraft- und Modloader-Version.</span></p></li><li><p><span>Betroffene Funktion.</span></p></li><li><p><span>Kurze Anleitung zum Nachstellen.</span></p></li><li><p><span>Relevante Einstellungen.</span></p></li><li><p><span>Ein vor dem Teilen geprüftes Diagnosepaket.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html># FrameGuard Wiki

## 1. Übersicht

**FrameGuard** ist eine konfigurierbare Performance-, Schutz-, Überwachungs- und Diagnose-Mod für Minecraft.

Die Mod verbindet Optimierungen für typische Lastquellen mit einem Performance-HUD und Werkzeugen zur Fehleranalyse. Sie eignet sich insbesondere für größere Modpacks, technische Welten, Lager, Farmen sowie Survival- und Citybuild-Server.

FrameGuard kann ausgewählte unnötige Berechnungen und Darstellungsarbeit reduzieren. Sie kann jedoch nicht jede Lag-Ursache beseitigen und garantiert kein dauerhaft ruckelfreies Minecraft. Der erreichbare Nutzen hängt unter anderem von Hardware, Welt, Einstellungen und anderen Mods ab.

Die einzelnen Systeme lassen sich getrennt konfigurieren. Dadurch können Spieler und Serverbetreiber die benötigten Funktionen auswählen und mögliche Konfliktbereiche gezielt deaktivieren.

## 2. Unterstützte Editionen

FrameGuard wird als getrennte Forge- und NeoForge-Datei angeboten.

**Dokumentationsstand: 9. Oktober 2026.**

| Edition | Dokumentierter Modstand | Minecraft | Mindestversion des Modloaders | Java |
| --- | --- | --- | --- | --- |
| Forge | 0.3.1 | 1.20.1 | Forge 47.4.20 oder neuer, passend zu Minecraft 1.20.1 | 17 |
| NeoForge | 0.2.0 | 1.21.1 | NeoForge 21.1.230 oder neuer, passend zu Minecraft 1.21.1 | 21 |

Verwende immer die Datei für deine Minecraft-Version und deinen Modloader. Installiere pro Minecraft-Instanz nur eine passende FrameGuard-Datei.

### Unterschiede zwischen den Editionen

Der NeoForge-Port besitzt derzeit noch nicht sämtliche zusätzlichen Funktionen der Forge-Ausgabe.

| Bereich | Forge | NeoForge |
| --- | --- | --- |
| Performance-HUD und Ressourcenanzeigen | Vorhanden | Vorhanden |
| Entity Render Guard | Vorhanden | Vorhanden |
| XP- und Boden-Item-Zusammenführung | Vorhanden | Vorhanden |
| Boden-Item-Cleanup, Entity Cramming Guard und Item-Bans | Vorhanden | Vorhanden |
| TPS-Synchronisierung und grundlegende Lastdiagnosen | Vorhanden | Vorhanden |
| Manueller Diagnoseexport und automatischer Crash-Export | Vorhanden | Vorhanden, mit älterer Verarbeitung |
| Zentrale Blacklist und öffentliche Blacklist-API | Vorhanden | Noch nicht vorhanden |
| Erweiterte TNT- und Explosionsoptimierungen | Vorhanden | Noch nicht vorhanden |
| Einstellbare TNT-Rauchreduzierung | Vorhanden | Noch nicht vorhanden |
| Statische Kistendarstellung und Itemrahmen-Bündelung | Vorhanden | Noch nicht vorhanden |
| Trichter-Ruhemodus | Vorhanden | Noch nicht vorhanden |
| Adaptive Chunk-Laststeuerung und priorisierte Übertragung | Vorhanden | Noch nicht vorhanden |
| Client-Budget für Chunk-Geometrie-Uploads | Vorhanden | Noch nicht vorhanden |
| Entlastung dauerhaft geladener Chunks | Vorhanden | Noch nicht vorhanden |
| Detaillierte Generierungsdiagnose | Vorhanden | Noch nicht vorhanden |
| Gefilterter Standardexport mit zusätzlichen Datenschutz- und Arbeitsgrenzen | Vorhanden | Noch nicht vorhanden |
| Signierte offizielle Builds und unabhängige Herkunftsprüfung | Für signierte Forge-Dateien vorhanden | Hier nicht als verfügbar dokumentiert |

Abschnitte mit dem Hinweis **„Nur Forge“** dürfen nicht für den derzeitigen NeoForge-Port vorausgesetzt werden.

## 3. Installation und Einsatz

### Nur auf dem Client

Eine reine Clientinstallation stellt die lokalen Funktionen bereit:

- Performance-HUD und Ressourcenanzeigen.
- Entity Render Guard.
- Client-Konfigurationsoberfläche.
- Diagnoseexport.
- In Forge zusätzlich TNT-Rauchfilter, optimierte Lagerdarstellung und Chunk-Upload-Budget.

Serverseitige Optimierungen funktionieren nur, wenn FrameGuard auch auf dem Server installiert ist.

### Nur auf dem Server

Eine Serverinstallation ermöglicht die serverseitigen Optimierungs- und Schutzsysteme der jeweiligen Edition.

Spieler benötigen FrameGuard nicht allein deshalb auf ihrem Client, weil die Mod auf dem Server installiert ist. FrameGuard ist über die Netzwerkverbindung optional.

### Auf Client und Server

Sind beide Seiten ausgestattet, stehen die jeweiligen Funktionen zur Verfügung. Zusätzlich kann der Server seinen FrameGuard-Status und seine TPS-Werte an den Client übertragen.

Client und Server müssen zur gleichen Minecraft- und Modloader-Umgebung passen.

### Einzelspieler

Im Einzelspieler laufen Client und integrierter Server im selben Spielprozess. Deshalb können sowohl Clientfunktionen als auch serverseitige Systeme wirksam sein.

### Installationsschritte

1. Passende Minecraft-, Modloader- und Java-Version bereitstellen.
2. Minecraft beziehungsweise den Server vollständig beenden.
3. Die passende FrameGuard-JAR in den Ordner `mods` legen.
4. Prüfen, dass nur eine FrameGuard-Version aktiv ist.
5. Minecraft beziehungsweise den Server starten.
6. Erzeugte Konfigurationsdateien und Log prüfen.

## 4. Konfigurationsdateien

Die Einstellungen befinden sich im Spiel- beziehungsweise Serverordner unter:

```text
config/frameguard/frameguard-client.toml
config/frameguard/frameguard-server.toml
```

Forge verwendet zusätzlich:

```text
config/frameguard/frameguard-blacklist.toml
```

| Datei | Zuständigkeit |
| --- | --- |
| `frameguard-client.toml` | HUD, lokale Darstellung und Clientdiagnose |
| `frameguard-server.toml` | Serverseitige Optimierungen, Schutzsysteme, Befehle und Laststeuerung |
| `frameguard-blacklist.toml` | Ausnahmen und Freigaben für die Blacklist-API; nur Forge |

Die Serverdatei liegt im allgemeinen Config-Ordner der Installation. Sie ist nicht ausschließlich an einen einzelnen Weltordner gebunden.

Client und Server besitzen eigene lokale Einstellungen. Die Blacklist eines dedizierten Servers wird nicht automatisch auf Clients übertragen.

### Manuelle Änderungen

Für eine verlässliche manuelle Änderung:

1. Minecraft oder den Server vollständig beenden.
2. Die vorhandene Config sichern.
3. Gewünschte Werte bearbeiten.
4. Datei speichern.
5. Minecraft oder den Server neu starten.
6. Im Log auf ungültige Werte oder Ladefehler achten.

Ein automatisches Neuladen extern bearbeiteter oder ersetzter Config-Dateien während des Spiels wird nicht zugesichert.

### Änderungen über das Modmenü

Die Konfigurationsoberfläche bietet ausgewählte Einstellungen. Weitere Optionen stehen in den TOML-Dateien.

In der aktuellen Forge-Ausgabe:

- Werden nur tatsächlich bearbeitete Werte gespeichert.
- Bleiben zwischenzeitliche Änderungen anderer Werte erhalten.
- Wird ein Konflikt gemeldet, wenn dasselbe Feld außerhalb des Menüs verändert wurde.
- Werden ungültige Eingaben nicht übernommen.
- Werden erfolgreich gespeicherte Menüänderungen direkt angewendet.

Bei einer Konfliktmeldung das Menü erneut öffnen und die aktuellen Werte prüfen.

### Hauptschalter und Profile

Clientseitige Performancefunktionen verwenden:

```toml
[performance.client]
enabled = true
```

Serverseitige Performancefunktionen verwenden:

```toml
[performance]
enabled = true
profile = "balanced"
```

Verfügbare Profile:

- `off`
- `safe`
- `balanced`
- `aggressive`

In der aktuellen Forge-Ausgabe deaktivieren der Server-Hauptschalter beziehungsweise das Profil `off` auch die angebundenen Worldgen-Optimierungen, beispielsweise die zusätzliche Chunk-Sendeplanung und Forced-Chunk-Entlastung.

Vorhandene Chunk-Pausen werden beim Abschalten der zuständigen Steuerung aufgehoben.

**Das Profil `off` schaltet nicht die gesamte Mod aus.** Item-Bans, TPS-Synchronisierung, HUD und Diagnosefunktionen besitzen eigene Einstellungen.

Profile ersetzen außerdem nicht die Prüfung der einzelnen Grenzwerte.

## 5. Performance-HUD

### Anzeigemodi

| Modus | Informationen |
| --- | --- |
| Normal | FPS, aktuelle Framezeit, Ping und FrameGuard-Serverstatus |
| Advanced | Zusätzlich TPS, durchschnittliche Framezeit, P99, maximale Framezeit und 1% Low FPS |
| Debug | Zusätzlich verfügbare RAM-, CPU- und GPU-Informationen |

Konfigurierbar sind unter anderem:

- Sichtbare Werte.
- Position und Zeilenabstände.
- Textschatten.
- Aktualisierungsintervalle.
- Warnschwellen und Farben.
- Anzeige nicht verfügbarer Werte.

### Standardtasten

| Taste | Funktion |
| --- | --- |
| F9 | HUD ein- oder ausschalten |
| F10 | Zwischen Normal, Advanced und Debug wechseln |
| Alt + F9 | Gesammelte Framezeitmessungen zurücksetzen |

Die Tasten lassen sich über die Minecraft-Steuerung ändern.

Sitzungseinstellungen können Messungen beim Betreten oder Verlassen einer Welt automatisch zurücksetzen.

### Bedeutung der Messwerte

**FPS:** Dargestellte Bilder pro Sekunde. Hohe FPS allein schließen kurze Ruckler nicht aus.

**Framezeit:** Zeit zwischen aufeinanderfolgenden erfassten Bildern. Einzelne hohe Werte können sichtbare Ruckler erklären.

**Avg:** Durchschnittliche Framezeit im aktuellen Messfenster.

**P99:** Das 99. Perzentil der Framezeiten. Es beschreibt den langsamen Rand der erfassten Bilder.

**Max:** Höchste Framezeit im aktuellen Messfenster, nicht ein unbegrenzt gespeicherter Höchstwert seit Spielstart.

**1% Low:** In der aktuellen Forge-Implementierung wird dieser Wert aus der P99-Framezeit berechnet:

```text
1% Low FPS = 1000 / P99-Framezeit in Millisekunden
```

Das ist eine aus dem Perzentil abgeleitete Anzeige, kein gesonderter Durchschnitt sämtlicher langsamster ein Prozent der Bilder.

Die Forge-Framezeitstatistik verwendet ein gleitendes Fenster von bis zu 600 Messungen. Seine zeitliche Länge hängt von der Bildrate ab.

**Ping:** Verzögerung der Verbindung zum Server. Ein hoher Ping und niedrige Server-TPS sind unterschiedliche Probleme.

**TPS:** Server-Tickrate. Minecraft strebt normalerweise 20 TPS an. Für den FrameGuard-Wert benötigt der Server FrameGuard und eine aktivierte TPS-Synchronisierung.

**N/A:** Es liegt kein verwendbarer Messwert vor. Ressourcenwerte hängen von Betriebssystem, Java, Hardware und den erlaubten Messverfahren ab.

### Keine zusätzliche aktive FPS-Begrenzung dokumentiert

Ältere Config-Schlüssel oder vorhandene Klassen für Menü- und Hintergrund-FPS sind kein Nachweis einer aktiven Funktion.

In den hier geprüften Editionen ist der entsprechende FPS-Limit-Eingriff nicht angebunden. Diese Wiki bewirbt deshalb keine eigene wirksame Menü-, Hintergrund- oder Unlimited-FPS-Steuerung.

Die normalen Minecraft-FPS-Einstellungen bleiben maßgeblich.

## 6. Entity Render Guard

Der Entity Render Guard kann weiter entfernte lebende Entities ausblenden, wenn die erfasste Entitymenge den eingestellten Schwellenwert überschreitet.

Er verändert ausschließlich die Darstellung auf dem eigenen Client:

- Keine Löschung von Entities.
- Keine Änderung ihrer KI.
- Keine Änderung von Lebenspunkten.
- Keine Veränderung der serverseitigen Speicherung.

Konfigurierbar sind unter anderem:

- Aktivierung und Schwellenwert.
- Entfernung, innerhalb derer Entities geschützt bleiben.
- Ausnahmen für Spieler.
- Ausnahmen für benannte und gezähmte Entities.
- Ausnahmen für Enderdrachen und Wither.

Forge unterstützt zusätzliche Typ- und Namespace-Ausnahmen über die zentrale Blacklist und API.

**„Immer darstellen“ bedeutet:** FrameGuard blendet diesen Typ nicht durch seinen Render Guard aus. Minecraft muss die Entity weiterhin geladen haben und grundsätzlich darstellen. Die Ausnahme lädt keine entfernten Entities und übergeht keine anderen Rendering-Mods.

## 7. Kisten, Itemrahmen und Trichter

**Nur Forge.**

### Statische Kistendarstellung

Geschlossene unterstützte Vanilla-Kisten werden als statische Geometrie in der Chunk-Darstellung verarbeitet.

Beim Öffnen und Schließen verwendet die betroffene Kiste wieder die animierte Darstellung. Unterstützt werden normale Truhen, Redstone-Truhen und Endertruhen.

Die Block-Entities und Inventare bleiben erhalten. FrameGuard ersetzt die Kiste nicht durch einen anderen Block und entfernt keine Inhalte.

```toml
[performance.client.static_storage_rendering]
static_chests = true
animate_active_chests = true
```

Mit `animate_active_chests = false` bleibt die Darstellung auch während eines geöffneten Inventars statisch.

### Itemrahmen-Bündelung

Geeignete normale und leuchtende Vanilla-Itemrahmen können in gemeinsamen Darstellungsgruppen verarbeitet werden.

Die eigentlichen Entities bleiben für Interaktionen, Rotation, Redstone und Speicherung bestehen.

```toml
[performance.client.static_storage_rendering]
static_item_frames = true
item_frame_refresh_interval_ticks = 10
vanilla_renderer_for_maps = true
vanilla_renderer_for_modded_items = true
```

Änderungen an Inhalt, Rotation oder Beleuchtung werden regelmäßig überprüft.

Karten und Mod-Items verwenden standardmäßig den normalen Renderer. Weitere nicht geeignete Inhalte können ebenfalls auf die normale Darstellung zurückfallen.

Blacklist und API können bestimmte Inhalte ausdrücklich vom gebündelten Renderer ausnehmen.

### Trichter-Ruhemodus

Trichter, die wiederholt keine erfolgreiche Übertragung durchführen, können zwischen Prüfungen schlafen.

Inventaränderungen, Itemkontakt und Redstone-Änderungen können sie wecken. Zusätzlich gibt es regelmäßige Sicherheitsprüfungen.

```toml
[performance.server.hopper_optimizer]
enabled = true
idle_checks_before_sleep = 8
safety_poll_interval_ticks = 20
vanilla_inventories_only = true
```

Die Beschränkung auf angrenzende Vanilla-Inventare ist eine Kompatibilitätsmaßnahme. Beim Einsatz mit technischen Mods sollten Transferverhalten und Ausnahmen geprüft werden.

## 8. TNT und Explosionen

### Berechnungsoptimierungen

**Nur Forge.**

FrameGuard kann bei geeignetem Vanilla-TNT unter anderem:

- Chunk-Zugriffe innerhalb einer Explosion wiederverwenden.
- Temporäre Objektzuweisungen reduzieren.
- Die Verarbeitung von Explosions-Sichtschutztests optimieren.
- Chunk-Zugriffe innerhalb eines TNT-Kollisionsdurchlaufs wiederverwenden.

Die Optimierungen überspringen nicht absichtlich Bewegung, Zündschnur- oder Wasserupdates und verschieben Explosionen nicht auf spätere Ticks.

Wichtige Einstellungen stehen unter:

```text
performance.server.tnt_optimization
```

Die neuen TNT-Bewegungs- und Explosionsstrahl-Eingriffe setzen geeignetes Vanilla-TNT voraus. Modifizierte TNT-Unterklassen werden nicht pauschal wie Vanilla-TNT behandelt.

### Explosions-Drops vor dem Spawnen bündeln

**Nur Forge.**

Kompatible normale Block-Drops können innerhalb einer Explosion gesammelt und zusammengeführt werden, bevor Item-Entities entstehen.

Loot-Tabellen, Explosionsverfall und Block-Rückrufe bleiben Bestandteil der Verarbeitung. Inhalte von Kisten und eigene, durch Blöcke erzeugte Entities behalten ihre separate Verarbeitung.

```toml
[performance.server.explosion_drops]
enabled = true
tnt_only = false
max_stack_size = 64
```

Die maximale Stapelgröße wird zusätzlich durch das normale Stacklimit des jeweiligen Items begrenzt.

Die Bündelung kann die Zahl gespawnter Item-Entities reduzieren. Größere Sammelstapel können zugleich verändern, an welcher Stelle innerhalb der Explosion einzelne Drops liegen.

Jede Explosion sammelt getrennt. Blacklist-Ausnahmen können Items von dieser Bündelung ausnehmen.

### TNT-Rauch reduzieren

**Nur Forge, clientseitig.**

```toml
[performance.client.tnt_smoke]
enabled = true
density_cell_size = 2.0
max_per_cell_per_tick = 2
max_per_tick = 512
distant_distance = 32.0
distant_interval_ticks = 4
far_distance = 64.0
far_interval_ticks = 8
```

- Das Dichtebudget reduziert stark überlappenden Rauch.
- Das Gesamtbudget begrenzt neue TNT-Rauchpartikel pro Client-Tick.
- Entfernungsintervalle reduzieren weiter entfernte Emissionen.
- `0` deaktiviert das jeweilige Mengenlimit.
- Ein Entfernungsintervall von `1` deaktiviert die entsprechende zeitliche Ausdünnung.

Der Filter betrifft Rauch von gezündetem TNT, nicht sämtliche Partikel anderer Mods.

### Optionaler älterer TNT Guard

Der ältere TNT Guard kann abhängig von Profil, TPS und Mengenlimits zusätzliche TNT-Aktivität blockieren oder über ein Fallback entfernen.

In Forge muss er zunächst ausdrücklich freigeschaltet werden:

```toml
[performance.server.tnt_optimization]
allow_legacy_ignition_limits = true
```

Zusätzlich muss der Guard unter `performance.server.tnt_guard` aktiviert sein.

Seine Profile sind:

- `minimal`
- `standard`
- `aggressive`

Dieser Guard kann TNT-Ketten und technische Konstruktionen beeinflussen. Er ist getrennt von den neuen Berechnungsoptimierungen zu betrachten.

Der NeoForge-Port besitzt den älteren TNT-Schutz, aber noch nicht die neuen Optimierungen und deren zusätzlichen Freigabeschalter.

## 9. XP-Orbs und Boden-Items

### XP-Orb-Zusammenführung

FrameGuard kann nahe Erfahrungskugeln zusammenführen, um die Zahl aktiver Orb-Entities zu reduzieren und ihre vorhandene XP-Menge zu erhalten.

Konfigurierbar sind:

- Suchradius.
- Scan-Intervall.
- Maximaler XP-Wert eines zusammengeführten Orbs.
- Zahl bearbeiteter Orbs und Zusammenführungen.
- In Forge zusätzliche Arbeitsbudgets für die Suche.

Die Verarbeitung erfolgt getrennt in den jeweiligen Dimensionen. Erfahrung wird nicht zwischen Dimensionen verschoben.

### Boden-Item-Zusammenführung

Kompatible Item-Entities können über einen einstellbaren Radius zusammengeführt werden. Itemtyp und zusätzliche Daten müssen zusammenpassen.

Boden-Stacklimits verändern nicht die regulären Stackgrößen in Spielerinventaren, Kisten oder Maschinen.

Forge begrenzt zusätzlich die Sucharbeit pro Scan. Noch nicht bearbeitete Items bleiben für spätere Durchläufe bestehen.

### Schutz kürzlich gedroppter Spieler-Items

Von Spielern weggeworfene Items können vorübergehend vor der FrameGuard-Zusammenführung und dem Cleanup geschützt werden.

```text
performance.server.ground_item_merge.player_dropped_protection_ticks
```

Standard: `200` Ticks, entsprechend ungefähr zehn Sekunden bei 20 TPS.

Dieser Schutz ersetzt keine dauerhafte Ausnahme. Er schützt insbesondere nicht automatisch vor anderen Mods oder einem administrativen Item-Bann.

### Boden-Item-Cleanup

Überschreitet die Anzahl ungeschützter Item-Entities den Grenzwert, kann ein Warn-Countdown beginnen.

Sinkt die Anzahl rechtzeitig wieder unter die Schwelle, wird der Cleanup abgebrochen. Andernfalls entfernt er geeignete ungeschützte Item-Entities.

Wichtige Einstellungen unter `performance.server.ground_item_cleanup`:

| Einstellung | Bedeutung |
| --- | --- |
| `enabled` | Cleanup aktivieren |
| `max_unprotected_items` | Auslöseschwelle |
| `scan_interval_ticks` | Prüfintervall |
| `warning_seconds` | Countdown; `0` bedeutet sofortige Bereinigung |
| `broadcast_warnings` | Warnungen im Chat |
| `warning_points_seconds` | Zeitpunkte der Warnungen |
| `max_removed_per_cleanup` | Entfernungsmaximum; `0` bedeutet kein zusätzliches Maximum |

**Gezählt werden Item-Entities, nicht einzelne Items innerhalb ihrer Stapel.** Wird eine Item-Entity entfernt, verschwindet ihr gesamter Stapel.

Forge bietet dauerhafte Ausnahmen über `[ground_items]` in der Blacklist.

## 10. Entity Cramming Guard

Dieser Guard überwacht geeignete nicht lebende Entities und optional Rüstungsständer, die sich auf derselben Blockposition sammeln.

Spieler, gewöhnliche lebende Kreaturen und Erfahrungskugeln werden durch diesen zusätzlichen Guard nicht entfernt.

Konfigurierbar sind unter anderem:

- Prüfintervall.
- Grenzwert pro Blockposition.
- Behandlung von Rüstungsständern.
- Ausnahmen für Boden-Items und TNT.
- Ausgeschlossene Entitytypen.
- Entfernung überschüssiger Entities.

Bei `max_entity_cramming = 0` verwendet FrameGuard die Vanilla-Regel `maxEntityCramming`. Ist auch diese auf `0` gesetzt, erfolgt keine Begrenzung durch diesen Guard.

**Dieser Bereich kann Entities tatsächlich löschen.** Für Fahrzeuge, Dekorationen und technische Mod-Entities sollten passende Ausnahmen eingerichtet werden.

Forge berücksichtigt zusätzlich die zentrale Blacklist.

## 11. Item-Ban-System

Administratoren können konkrete Item-IDs verbieten:

```text
minecraft:bedrock
minecraft:command_block
examplemod:problem_item
```

Je nach Einstellung berücksichtigt FrameGuard unter anderem:

- Inventare online befindlicher Spieler.
- Enderkisten.
- Geöffnete Container-Menüs.
- Den am Mauszeiger getragenen Stapel.
- Gedroppte Item-Entities.
- Aufheben, Benutzung und Interaktionen mit gebannten Items.

Das System durchsucht nicht automatisch sämtliche geschlossenen, gespeicherten Inventare der gesamten Welt.

Ein Bann kann vorhandene Exemplare entfernen. **Entbannen stellt gelöschte Items nicht wieder her.**

In Forge haben passende zentrale Item-Ausnahmen Vorrang vor der normalen Bannliste. Eine zugelassene API-Registrierung kann ebenfalls eine Bann-Ausnahme erzeugen.

Serverbetreiber sollten deshalb die API-Freigaben passend zu ihrer Bannpolitik konfigurieren.

## 12. Chunks, Weltgenerierung und Serverlast

### Grundlegende Diagnose

Beide Editionen können auffällige Chunk-Aktivität und erhöhte Serverlast melden.

Mögliche Ursachen sind:

- Erkundung und schnelle Reisen.
- Weltstart und Dimensionswechsel.
- Chunkloader und Pregeneration.
- Strukturen, Features und neue Dimensionen.
- Maschinen, Farmen und große Entitymengen.
- Langsame Datenträger oder Garbage-Collection.

Eine Warnung weist auf Aktivität oder Last hin, beweist aber für sich allein keine konkrete Ursache.

### Genauere Lastmessung in Forge

Die aktuelle Forge-Ausgabe verwendet für Lastwarnungen die tatsächliche Rechenzeit abgeschlossener Ticks.

Wartezeiten zwischen Ticks und längere Spielpausen werden nicht als Server-Rechenarbeit gewertet. Tatsächlich langsame Ticks bleiben Bestandteil der Messung.

Zusätzliche Einstellungen:

```toml
[better_worldgen.diagnostics]
startup_grace_ticks = 100
minimum_sample_ticks = 20
load_warning_mspt = 100.0
```

- `startup_grace_ticks`: Schonzeit vor dieser Lastdiagnose.
- `minimum_sample_ticks`: Mindestzahl gemessener Ticks.
- `load_warning_mspt`: Grenzwert für die allgemeine Lastwarnung.

Diese Werte sind nicht mit den früher reagierenden Schwellen der adaptiven Laststeuerung gleichzusetzen.

Echte Warnungen über langsame Generierungsschritte bleiben aktiv.

### Adaptive Laststeuerung

**Nur Forge.**

FrameGuard unterscheidet zwischen normaler, erhöhter und kritischer Last.

Wichtige Standardwerte unter `[better_worldgen.scheduler]`:

| Einstellung | Standard |
| --- | --- |
| `enabled` | `true` |
| `prioritize_player_chunks` | `true` |
| `critical_player_radius_chunks` | `2` |
| `throttle_mspt` | `40.0` |
| `critical_mspt` | `47.0` |
| `recovery_mspt` | `35.0` |
| `recovery_ticks` | `200` |

Bei 20 TPS stehen rechnerisch 50 Millisekunden pro Tick zur Verfügung.

Die Steuerung kann bei anhaltender Last die serverseitige Sichtweite vorübergehend reduzieren und nach der Erholung wieder erhöhen. Sie verändert dabei nicht das erzeugte Terrain.

### Priorisierte Chunk-Übertragung

**Nur Forge.**

Fertig verfügbare Chunks werden mit einem einstellbaren Budget an Spieler übertragen.

Standardmäßig pro Spieler und Tick:

- Normal: bis zu 8 Chunks.
- Erhöhte Last: bis zu 4 Chunks.
- Kritische Last: bis zu 2 Chunks.

Die Warteschlangen besitzen Grenzen. Ältere Einträge erhalten zusätzliche Priorität. Gültige Übertragungen werden nicht allein wegen ihres Alters stillschweigend verworfen.

Diese Funktion steuert die Übertragung bereits verfügbarer Chunks. Sie erzeugt nicht eigenständig das Terrain anderer Mods.

### Client-Budget für Chunk-Geometrie

**Nur Forge.**

Unter `[performance.client.chunk_render_scheduler]` lassen sich fertige Chunk-Geometrie-Uploads über mehrere Bilder verteilen.

Standardmäßig:

- Zeitbudget: 2 Millisekunden pro Bild.
- Maximal 8 Upload-Aufträge pro Bild.
- Mindestens 1 Auftrag pro Bild.
- Unter 45 FPS wird das Zeitbudget mit `0.5` multipliziert.

Ein niedrigeres Budget kann Bildzeitspitzen glätten, zugleich aber die sichtbare Fertigstellung neuer Chunk-Geometrie verlängern.

### Dauerhaft geladene Chunks entlasten

**Nur Forge.**

FrameGuard kann unterstützte dauerhaft geladene Chunks bei kritischer Last entlasten. Spielerbereiche sowie passende Dimensions- und Mod-Ausnahmen werden berücksichtigt.

Es gibt zwei Stufen:

**Safe Pause:** Geeignete Block-, Block-Entity- und Nichtspieler-Entity-Ticks werden zeitweise pausiert. Gespeicherte Chunkloader-Registrierungen bleiben erhalten.

**Temporäres Entladen:** Optional werden laufende Ladetickets vorübergehend gelöst. Die gespeicherten Registrierungen bleiben bestehen und die Tickets können wiederhergestellt werden.

```toml
[better_worldgen.forced_chunk_relief]
enabled = true
safe_pause = true
player_protection_radius_chunks = 3
pause_after_critical_ticks = 40
temporary_unload = false
temporary_unload_after_critical_ticks = 200
```

Die Funktion betrifft unterstützte persistente Vanilla- und Forge-Tickets. Sie ist kein universeller Ausschalter für alle Chunkloader anderer Mods.

Die aktuelle Forge-Ausgabe berücksichtigt bei der Wiederherstellung unter anderem Spielernähe, Ausnahmen und das Abschalten der Entlastung. Fehlgeschlagene Wiederherstellungen bleiben für weitere Versuche vorgemerkt. Nicht mehr registrierte Chunkloader werden nicht wieder aktiviert.

Auch eine sichere Pause verändert den zeitlichen Ablauf von Farmen und Maschinen. Die stärkere Entladestufe ist deshalb standardmäßig deaktiviert.

### Detaillierte Generierungsdiagnose

**Nur Forge.**

FrameGuard kann langsame Vorgänge zuordnen:

- Chunk-Generierungsstufen.
- Erzeugung von Strukturstarts.
- Platzierte Features.

Aufgezeichnete Ergebnisse können mit folgendem Befehl angezeigt werden:

```text
/frameguard betterworldgen top
```

FrameGuard ersetzt keinen Weltgenerator und verändert durch diese Diagnose keine Seeds, Biome oder Strukturpositionen.

Ältere Config-Bereiche für einen „Chunk Save Optimizer“ oder „Structure Spacing Guard“ stellen keine angebundene aktive Optimierung dar.

## 13. Zentrale Blacklist

**Nur Forge.**

```text
config/frameguard/frameguard-blacklist.toml
```

Die Blacklist legt fest, welche Inhalte FrameGuard in den unterstützten Systemen ausnehmen soll.

„Blacklist“ bedeutet hier überwiegend **Schutz vor FrameGuard-Eingriffen**. Sie ist nicht mit der Bannliste unerlaubter Items zu verwechseln.

### Bereiche

| Abschnitt | Zweck |
| --- | --- |
| `[global]` | Übergreifende Namespace-, Dimensions- und Item-Ausnahmen |
| `[entity_render_guard]` | Entities vor FrameGuard-Ausblendung schützen |
| `[entity_cramming_guard]` | Entitytypen vor Entfernung durch diesen Guard schützen |
| `[ground_items]` | Items von Zusammenführung, Cleanup und zusätzlicher Explosions-Drop-Bündelung ausnehmen |
| `[item_ban]` | Ausnahmen vom Item-Ban-System |
| `[tnt]` | Quellen von den neuen TNT-Systemen ausnehmen |
| `[storage_optimizations]` | Block-Entities und Itemrahmen-Inhalte von Lageroptimierungen ausnehmen |
| `[log_processing]` | Regeln für Dateianalyse und Export |
| `[api]` | Automatische Registrierungen anderer Mods steuern |

### Beispiel

Die folgenden Ausschnitte werden in die entsprechenden bestehenden Abschnitte eingetragen. Einen TOML-Abschnitt nicht versehentlich doppelt anlegen.

```toml
[global]
ignored_mod_namespaces = []
ignored_dimensions = ["examplemod:technical_dimension"]
protected_item_types = ["examplemod:unique_tool"]

[entity_render_guard]
always_render_namespaces = []
always_render_entity_types = ["examplemod:important_npc"]

[ground_items]
protected_namespaces = []
protected_item_types = ["examplemod:stateful_item"]

[tnt]
protected_namespaces = []
protected_entity_types = ["examplemod:special_tnt"]

[storage_optimizations]
protected_block_entity_namespaces = []
protected_block_entity_types = ["examplemod:machine"]
vanilla_item_frame_renderer_for_items = ["examplemod:live_display"]
```

`examplemod` und die Beispiel-IDs müssen durch echte Registry-IDs ersetzt werden.

Eine Block-Entity-Typ-ID muss nicht mit der ID ihres Blocks übereinstimmen.

### Grenzen der Ausnahmen

- Ausnahmen gelten für die FrameGuard-Pfade, die den jeweiligen Bereich auswerten.
- Sie schalten weder Vanilla-Verhalten noch Eingriffe anderer Mods aus.
- Eine globale Namespace-Ausnahme kann weitreichend sein.
- Für einzelne problematische Inhalte sind gezielte Ausnahmen meist genauer.
- Eine Ground-Item-Ausnahme hebt einen Item-Bann nicht automatisch auf.

## 14. Diagnoseexport und Datenschutz

### Manueller Export

Clientbefehl:

```text
/frameguard exportlogs
```

Der Export läuft im Hintergrund. Die ZIP wird unter `frameguard-exports` gespeichert.

Je nach Einstellung wird nach erfolgreichem Export `FrameGuard_logs_latest.zip` ersetzt oder eine neue Datei mit Zeitangabe erzeugt.

### Forge-Standardexport

Forge exportiert standardmäßig gefilterte Diagnoseinformationen und eine Zusammenfassung, keine ungefilterten Originaldateien:

```toml
[log_export]
include_raw_files = false
```

Die Zusammenfassung beschreibt verarbeitete, übersprungene und durch Grenzen gekürzte Daten.

Bekannte sensible Inhalte werden in gefilterten Ausgaben bereinigt. Trotzdem muss ein Diagnosepaket vor dem Teilen geprüft werden.

### Standardmäßig zugelassene Analysequellen

```text
logs/latest.log
logs/debug.log
crash-reports/*.txt
```

Das sind Pfadfreigaben, keine Filter nach dem Urheber einer Meldung. Auch Standard-Logs können Meldungen anderer Mods enthalten.

FrameGuard durchsucht deshalb nicht automatisch beliebige Mod-Ordner. Eine zusätzliche Pfadfreigabe fügt dem Exporter außerdem nicht automatisch eine neue Datenquelle hinzu.

### Analyse und Export getrennt steuern

In `[log_processing]`:

| Einstellung | Wirkung |
| --- | --- |
| `scan_vanilla_files_only` | Analyse auf die freigegebenen Standardpfade beschränken |
| `allowed_vanilla_scan_paths` | Zulässige Analysepfade |
| `never_scan_paths` | Passende Quellen nicht inhaltlich analysieren |
| `never_export_paths` | Passende Quellen vom Diagnosepaket ausschließen |

Ein Scan-Verbot verhindert nicht automatisch das Kopieren einer Datei bei ausdrücklich aktiviertem Rohdateiexport.

Soll eine Quelle weder analysiert noch kopiert werden, muss sie in **beide** Sperrlisten eingetragen werden.

Ein Exportverbot verhindert in Forge außerdem die Aufnahme einer gefilterten Analyse dieser Quelle in die ZIP.

Beispiel für zusätzliche Sperrmuster:

```text
examplemod-data/**
config/examplemod/**
logs/private-*.log
```

Die Muster sind relativ zum Spielordner und verwenden `/`:

- `*`: Zeichen innerhalb eines Pfadsegments.
- `**`: Auch mehrere Verzeichnisebenen.
- `?`: Ein Zeichen innerhalb eines Pfadsegments.

Registry-ID-Listen für Items und Entities verwenden dagegen konkrete IDs, keine solchen Pfadwildcards.

Bestehende Standard-Sperrlisten beim Ergänzen nicht unbeabsichtigt ersetzen.

### Rohdateiexport

```toml
[log_export]
include_raw_files = true
```

Damit können ausgewählte Original-Logs, Crash-Reports und FrameGuard-Konfigurationen aufgenommen werden, soweit Regeln und Budgets dies erlauben.

**Rohdateien werden nicht durch die Bereinigung gefilterter Analysen automatisch anonymisiert.**

### Arbeitsgrenzen

Forge begrenzt unter anderem:

- Gelesene Bytes pro Datei und insgesamt.
- Archivgröße.
- Dateianzahl und Zugriffe.
- Zeilenlänge und gelesene Zeilen.
- Verarbeitungszeit.
- Treffer und Kontextausgabe.

Ein Zeitbudget garantiert nicht, dass eine blockierende Betriebssystemoperation exakt zu diesem Zeitpunkt abgebrochen wird.

Zusätzliche Ignore-Muster verwenden eine begrenzte Syntax. Sie sind keine uneingeschränkte Java-Regex-Schnittstelle.

### Automatischer Crash-Export

```toml
[crash_export]
auto_export_on_crash = true
```

Bei erkannten Absturzsituationen versucht FrameGuard einen Export. Kann dieser nicht abgeschlossen werden, kann ein ausstehender Export für einen späteren Start vermerkt werden.

In Forge wartet die Verarbeitung eines ausstehenden Exports auf geladene Client- und Blacklist-Einstellungen.

Ein sehr früher Startfehler, harter Prozessabbruch oder Systemabsturz kann trotzdem verhindern, dass ein Bericht entsteht.

Der ältere NeoForge-Export kann bereits standardmäßig Originaldateien enthalten. Die zusätzlichen Forge-Blacklist-Regeln und Arbeitsgrenzen dürfen dort nicht vorausgesetzt werden.

**FrameGuard lädt Diagnosepakete nicht automatisch zu einem externen Dienst hoch.**

## 15. Befehle

### Client

| Befehl | Funktion |
| --- | --- |
| `/frameguard exportlogs` | Lokales Diagnosepaket erstellen |

### Server

| Befehl | Funktion | Verfügbarkeit |
| --- | --- | --- |
| `/frameguard item ban` | Item in der Hand bannen | Beide Editionen |
| `/frameguard item banlist` | Bannliste anzeigen | Beide |
| `/frameguard item list` | Alternative für die Bannliste | Beide |
| `/frameguard item unban <item_id>` | Item entbannen | Beide |
| `/frameguard betterworldgen status` | Konfigurationsstatus; Forge zusätzlich erweiterter Laufzeitstatus | Beide, unterschiedlicher Umfang |
| `/frameguard betterworldgen top` | Aufgezeichnete Generierungsvorgänge anzeigen | Forge |
| `/frameguard authenticity` | Interne Herkunftsprüfung anzeigen | Forge |

Beispiel:

```text
/frameguard item unban minecraft:bedrock
```

Serverbefehle verwenden die eingestellte Berechtigungsstufe:

```toml
[commands]
permission_level = 3
```

Zulässig sind Werte von `0` bis `4`. Item-Ban-Unterbefehle setzen zusätzlich ein aktiviertes Item-Ban-System voraus.

## 16. Entwickler: Blacklist-API verwenden

### Zweck und Verfügbarkeit

Die öffentliche Integrationsschnittstelle ist die **FrameGuard Blacklist API** der Forge-Ausgabe.

Klassenname:

```text
de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi
```

Andere Mods können damit Inhalte von bestimmten FrameGuard-Eingriffen ausnehmen.

Dafür benötigen sie keinen Zugriff auf den FrameGuard-Quellcode und müssen die FrameGuard-JAR nicht verändern.

Die API ist keine allgemeine Shader-, Rendering-, Task-Scheduler- oder Performance-Plugin-Schnittstelle. Der derzeitige NeoForge-Port enthält diese API-Klasse nicht.

### Grundregeln

- Registrierungen gelten nur für den aktuellen Spielprozess.
- Die API schreibt keine Einträge in die Nutzer-TOML.
- Die eigene Mod registriert ihre Ausnahmen bei jedem Start erneut.
- Der Nutzer entscheidet, welche Registrierungen wirksam sein dürfen.
- Serverregistrierungen werden nicht automatisch auf Clients übertragen.
- Die eigene Mod muss auch ohne FrameGuard beziehungsweise bei abgelehnter Registrierung funktionieren.
- Registrierung während der Initialisierung durchführen, nicht in jedem Tick.

### Freigaben durch den Nutzer

In `frameguard-blacklist.toml`:

```toml
[api]
allow_mod_registrations = true
log_registrations = true
allowed_mod_ids = []
blocked_mod_ids = []
```

| Einstellung | Bedeutung |
| --- | --- |
| `allow_mod_registrations` | Hauptschalter für automatische Registrierungen |
| `log_registrations` | Neue akzeptierte Einträge einmalig als INFO protokollieren |
| `allowed_mod_ids` | Optionale Erlaubnisliste; leer erlaubt alle nicht gesperrten Mod-IDs |
| `blocked_mod_ids` | Sperrliste; hat Vorrang |

Die Regeln werden beim Registrieren und beim Verwenden geprüft. Wird eine geänderte Konfiguration geladen, können bestehende Laufzeitregistrierungen dadurch unwirksam werden.

Manuelle Blacklist-Einträge bleiben unabhängig davon bestehen.

Abgelehnte Registrierungen werden nicht vorgemerkt. Nach einer späteren Freigabe muss die Mod erneut registrieren oder Minecraft neu gestartet werden.

### Registrierungsmethoden

Die String-Varianten besitzen folgende Form:

```java
RegistrationResult methode(String registeringModId, String value);
```

Der erste Parameter ist die ID der registrierenden Mod.

| Methode | Zweiter Parameter | Wirkung |
| --- | --- | --- |
| `registerIgnoredNamespace` | Namespace | Übergreifende Ausnahme in angebundenen ID-basierten Systemen |
| `registerIgnoredDimension` | Dimensions-ID | Ausnahme in angebundenen dimensionsbezogenen Performance- und Diagnosepfaden |
| `registerGloballyProtectedItem` | Item-ID | Übergreifender Schutz in angebundenen itembezogenen Systemen |
| `registerAlwaysRenderedEntity` | Entitytyp-ID | Schutz vor Ausblendung durch den Entity Render Guard |
| `registerCrammingProtectedEntity` | Entitytyp-ID | Schutz vor Entfernung durch den Entity Cramming Guard |
| `registerProtectedGroundItem` | Item-ID | Ausnahme von Bodenitem-Zusammenführung, Cleanup und zusätzlicher Explosions-Drop-Bündelung |
| `registerProtectedTntEntity` | Entitytyp-ID | Ausnahme von den neuen TNT-Systemen und zugehöriger Rauchfilterung |
| `registerItemBanExemption` | Item-ID | Ausnahme vom Item-Ban-System |
| `registerStorageProtectedBlockEntity` | Block-Entity-Typ-ID | Ausnahme von statischer Kistendarstellung und Trichter-Ruhemodus |
| `registerStaticFrameProtectedItem` | Item-ID | Itemrahmen mit diesem Inhalt verwenden den normalen dynamischen Renderer |
| `registerNeverScannedPath` | Relatives Pfadmuster | Quelle nicht durch die Loganalyse lesen lassen |
| `registerNeverExportedPath` | Relatives Pfadmuster | Quelle vom Diagnoseexport ausschließen |

Die Registry-ID-Methoden besitzen außerdem Überladungen mit `ResourceLocation`.

Wichtige Abgrenzungen:

- `registerProtectedGroundItem` hebt keinen Item-Bann auf.
- Globale Item-Ausnahmen und `registerItemBanExemption` können einem Bann vorgehen.
- `registerProtectedTntEntity` deaktiviert nicht den separat freigeschalteten älteren TNT Guard.
- Eine Render-Ausnahme lädt keine Entity.
- Eine Storage-Ausnahme erstellt keinen eigenen Renderer.
- Es gibt keine öffentliche Methode zum Entfernen einzelner Registrierungen oder zum dauerhaften Speichern in der Nutzer-Config.

### Rückgabewerte

| Ergebnis | Bedeutung |
| --- | --- |
| `ADDED` | Eintrag hinzugefügt |
| `ALREADY_REGISTERED` | Derselbe Eintrag bereits für diese Mod registriert |
| `API_DISABLED` | Automatische Registrierungen deaktiviert |
| `MOD_NOT_ALLOWED` | Mod-ID nach Nutzerkonfiguration nicht zugelassen |
| `INVALID_MOD_ID` | Registrierende Mod-ID ungültig |
| `INVALID_VALUE` | ID oder Pfadmuster ungültig |

Eine syntaktisch gültige Registry-ID beweist nicht, dass der Inhalt tatsächlich existiert.

Zusätzliche Abfragen:

```java
boolean isRegistrationAllowed(String registeringModId);

int getActiveRegistrationCount(String registeringModId);
```

Die Zählung enthält aktuell wirksame API-Einträge dieser Mod, nicht manuelle TOML-Einträge.

### Optionales Beispiel ohne FrameGuard-Build-Abhängigkeit

Das folgende Forge-Beispiel verwendet Reflection. Es benötigt keine FrameGuard-Imports und keine FrameGuard-JAR zum Kompilieren.

Ersetze `examplemod`, das Package und die Beispiel-IDs durch die Angaben deiner Mod.

```java
package examplemod.compat;

import net.minecraftforge.eventbus.api.SubscribeEvent;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent;

@Mod.EventBusSubscriber(
        modid = "examplemod",
        bus = Mod.EventBusSubscriber.Bus.MOD
)
public final class FrameGuardCompat {

    private static final String MOD_ID = "examplemod";

    private static final String API_CLASS =
            "de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi";

    private static final System.Logger LOGGER =
            System.getLogger(FrameGuardCompat.class.getName());

    private FrameGuardCompat() {
    }

    @SubscribeEvent
    public static void onCommonSetup(FMLCommonSetupEvent event) {
        event.enqueueWork(FrameGuardCompat::register);
    }

    private static void register() {
        try {
            Class<?> api = Class.forName(
                    API_CLASS,
                    false,
                    FrameGuardCompat.class.getClassLoader()
            );

            Object allowed = api
                    .getMethod("isRegistrationAllowed", String.class)
                    .invoke(null, MOD_ID);

            if (!Boolean.TRUE.equals(allowed)) {
                LOGGER.log(
                        System.Logger.Level.INFO,
                        "FrameGuard-Registrierungen sind nicht freigegeben."
                );
                return;
            }

            add(api, "registerAlwaysRenderedEntity",
                    "examplemod:important_npc");

            add(api, "registerProtectedGroundItem",
                    "examplemod:stateful_item");

            add(api, "registerStaticFrameProtectedItem",
                    "examplemod:live_display");

            add(api, "registerNeverScannedPath",
                    "examplemod-data/**");

            add(api, "registerNeverExportedPath",
                    "examplemod-data/**");

        } catch (ClassNotFoundException missingApi) {
            // FrameGuard oder die API ist nicht vorhanden.
            // Die eigene Mod arbeitet ohne Integration weiter.
        } catch (ReflectiveOperationException | LinkageError error) {
            LOGGER.log(
                    System.Logger.Level.WARNING,
                    "Optionale FrameGuard-Integration fehlgeschlagen.",
                    error
            );
        }
    }

    private static void add(
            Class<?> api,
            String methodName,
            String value
    ) throws ReflectiveOperationException {

        Object result = api
                .getMethod(methodName, String.class, String.class)
                .invoke(null, MOD_ID, value);

        String status = String.valueOf(result);

        switch (status) {
            case "ADDED", "ALREADY_REGISTERED" -> {
                // Gewünschte Ausnahme ist registriert.
            }
            case "API_DISABLED", "MOD_NOT_ALLOWED" ->
                    LOGGER.log(
                            System.Logger.Level.INFO,
                            "FrameGuard-Ausnahme nicht freigegeben: "
                                    + methodName + " / " + value
                    );
            default ->
                    LOGGER.log(
                            System.Logger.Level.WARNING,
                            "FrameGuard-Registrierung prüfen: "
                                    + methodName + " / " + value
                                    + " / " + status
                    );
        }
    }
}
```

Die Klasse wird auf der jeweiligen physischen Seite registriert, auf der die eigene Mod geladen wird. Sie sollte nicht zusätzlich über einen zweiten Setup-Listener aufgerufen werden.

Das Beispiel behandelt eine Nutzerablehnung als normale Entscheidung, nicht als Fehler.

### Direkte API-Aufrufe

Mit einer passenden Compile-Abhängigkeit sind direkte Imports möglich:

```java
import de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi;

var result = FrameGuardBlacklistApi.registerProtectedGroundItem(
        "examplemod",
        "examplemod:stateful_item"
);
```

Eine Compile-Abhängigkeit darf nicht automatisch zur Einbettung von FrameGuard-Klassen in die eigene JAR führen.

Direkte API-Verweise sollten in einer getrennten Integrationsklasse liegen und erst nach einer passenden Verfügbarkeitsprüfung geladen werden. Ein Test allein auf die Mod-ID genügt nicht, wenn ältere FrameGuard-Ausgaben ohne API unterstützt werden sollen.

Für eine Integration ohne zusätzliche FrameGuard-Build-Abhängigkeit ist das Reflection-Beispiel geeignet.

### Client und Server richtig behandeln

| Ausnahme | Zuständige Seite |
| --- | --- |
| Entity nicht durch FrameGuard ausblenden | Client |
| Itemrahmen-Inhalt dynamisch darstellen | Client |
| TNT-Rauch ausnehmen | Client |
| Item vor Cleanup schützen | Server |
| Item-Ban-Ausnahme | Server |
| TNT-Berechnung ausnehmen | Server |
| Trichter-Ruhemodus ausnehmen | Server |
| Statische Kistendarstellung ausnehmen | Client |
| Diagnosequelle sperren | Installation, die den Export ausführt |

Eine gemeinsame Registrierung auf beiden Seiten ist möglich, ersetzt aber keine Datenübertragung zwischen getrennten Installationen.

### Früher Dateischutz

API-Ausnahmen gelten erst nach dem Registrierungsaufruf.

Soll eine Quelle bereits während früher Startphasen oder bei einem unmittelbar nachgeholten Crash-Export geschützt sein, muss die Regel vorher in der manuellen Blacklist stehen.

Die API ersetzt deshalb keine dauerhaft konfigurierte Datenschutzregel.

### Integration testen

Mindestens prüfen:

1. Eigene Mod ohne FrameGuard.
2. Eigene Mod mit einer API-fähigen Forge-Ausgabe.
3. API vollständig deaktiviert.
4. Eigene Mod-ID gesperrt oder nicht zugelassen.
5. Richtige Registry-IDs und Pfadmuster.
6. Wirkung auf der zuständigen Client- beziehungsweise Serverseite.
7. Erneute Registrierung nach einem Neustart.
8. Behandlung aller Registrierungsresultate.

Die registrierende Mod-ID ist kein kryptografischer Herkunftsnachweis. Mods laufen im selben Java-Prozess. Diese API ist eine kooperative Kompatibilitätsschnittstelle, keine Sicherheits-Sandbox.

## 17. Offizielle Builds prüfen

Signierte offizielle Forge-Dateien enthalten eine digitale Herkunftssignatur.

Das interne Ergebnis erscheint im Log und kann serverseitig abgefragt werden:

```text
/frameguard authenticity
```

Für eine unabhängige Prüfung dient der separate Verifier. Er benötigt Java 17 oder neuer und keine laufende Minecraft-Installation.

Beispiel für die aktuelle Datei:

```text
java -jar frameguard-release-verifier.jar frameguard-0.3.1.jar 28781f5ea4ad9067545cc25ddf42540b0f13ab7617c8c65e48a981f6396b4e95
```

Erwartetes erfolgreiches Ergebnis:

```text
VERIFIED: Official FrameGuard 0.3.1 Forge build by Nachtvisionar.
```

Der Verifier gehört **nicht** in den `mods`-Ordner.

Prüfprogramm und erwarteter Fingerabdruck müssen aus einem vertrauenswürdigen offiziellen Kanal stammen.

Eine gültige Signatur bestätigt Herkunft und Unverändertheit. Sie garantiert keine Fehlerfreiheit und verhindert weder das Kopieren noch das Dekompilieren einer JAR.

## 18. Kompatibilität

Mehrere Mods können dieselben Spielbereiche verändern. Besonders relevant sind:

- Explosionen und TNT-Kollisionen.
- Item- und XP-Zusammenführung.
- Cleanup und Entity-Limits.
- Kisten- und Itemrahmendarstellung.
- Trichterverarbeitung.
- Chunk-Übertragung und Rendering.
- Dauerhaft geladene Chunks.

Bei erkannten Mod-IDs `lithium`, `canary` oder `radium` deaktiviert Forge vorsorglich die überlappenden neuen Explosions- und TNT-Kollisionseingriffe.

Damit entfällt auch die über den Explosions-Eingriff eingebundene zusätzliche Drop-Bündelung. Der TNT-Rauchfilter bleibt verfügbar.

Diese Erkennung ist keine vollständige Kompatibilitätsgarantie.

Bei einem vermuteten Konflikt:

1. Den betroffenen FrameGuard-Bereich deaktivieren.
2. Verhalten erneut prüfen.
3. Gegebenenfalls eine gezielte Blacklist-Ausnahme setzen.
4. Änderungen einzeln testen.

Eine eigene Shader-Renderunterstützung ist nicht Bestandteil der hier dokumentierten Funktionen oder API.

## 19. Einrichtung und Updates

### Neue Server einrichten

Nach dem ersten Start besonders sorgfältig prüfen:

- Boden-Item-Cleanup.
- Entity Cramming Guard.
- Item-Bans.
- Optionalen älteren TNT Guard.
- Pause oder Entladen dauerhaft geladener Chunks.
- Blacklist und API-Freigaben.

Grenzwerte zuerst in einer Testwelt prüfen. Anschließend TPS, Tickzeiten und Client-Framezeiten unter typischer Last beobachten.

Nicht mehrere aggressive Einstellungen gleichzeitig ändern.

### Aktualisieren

1. Changelog der passenden Edition lesen.
2. Minecraft beziehungsweise Server vollständig beenden.
3. Welt und Configs sichern.
4. Alte JAR aus dem aktiven `mods`-Ordner nehmen.
5. Neue passende JAR einsetzen.
6. Prüfen, dass nur eine FrameGuard-Version aktiv ist.
7. Starten und Config sowie Log prüfen.
8. Wichtige Farmen, Lager und Schutzregeln kontrollieren.

Bestehende Configs müssen nicht grundsätzlich gelöscht werden.

Bei Problemen die Dateien sichern und außerhalb des aktiven Config-Ordners aufbewahren, bevor neue Standarddateien erzeugt werden. Eigene Werte anschließend gezielt übertragen.

Forge und NeoForge müssen getrennt aktualisiert werden.

## 20. Fehlerbehebung

### Minecraft startet nicht

Minecraft-Version, Modloader, Java und Moddatei prüfen. Auch doppelte Dateien und die erste relevante Fehlermeldung im Log kontrollieren.

### Das HUD fehlt

Clientinstallation, F9-Belegung, `hud_state.hud_enabled`, Position und mögliche Überschneidungen mit anderen HUDs prüfen.

### TPS zeigt N/A

Serverinstallation, TPS-Synchronisierung und empfangenen Serverstatus prüfen.

### Ressourcenwerte zeigen N/A

Ressourcenüberwachung, Sichtbarkeitsschalter und verfügbare Messverfahren prüfen. Nicht jede Umgebung stellt jeden Wert bereit.

### Items verschwinden

Item-Bans, Cleanup, abgelaufenen Spieler-Drop-Schutz, Entity Cramming und andere Cleanup-Mods prüfen. In Forge zusätzlich die zentralen Ausnahmen kontrollieren.

### TNT verhält sich unerwartet

Zunächst prüfen, ob der ältere TNT Guard ausdrücklich freigeschaltet wurde. Danach Profil, TPS-Schwelle, Mengenlimit und Fallback kontrollieren.

Bei veränderten Drop-Positionen die Explosions-Drop-Bündelung berücksichtigen.

### Chunks erscheinen verzögert

Serverlast, Weltgenerierung, Sichtweite, Übertragungsbudget und Client-Upload-Budget prüfen. Ein sehr kleines Budget kann Lastspitzen glätten, aber den sichtbaren Aufbau verlängern.

### Eine Farm oder Maschine pausiert

`better_worldgen.forced_chunk_relief`, Serverlast, Spielerschutzradius und Ausnahmen prüfen.

### Eine Config-Änderung wirkt nicht

Client oder Server vollständig neu starten. Auf richtige Datei, gültige TOML-Struktur und zusätzliche Hauptschalter achten.

### Eine API-Ausnahme wirkt nicht

Edition, API-Verfügbarkeit, Registrierungsresultat, Nutzerfreigabe, richtige IDs und zuständige Seite prüfen.

### Ein Diagnosepaket enthält weniger Daten als erwartet

Zusammenfassung, Blacklist, Rohdateischalter und Arbeitsgrenzen prüfen. Ein begrenzter Export ist nicht automatisch fehlgeschlagen.

### Im Log stehen weiterhin Warnungen

Zwischen FrameGuard-Diagnosen, Warnungen anderer Mods und Meldungen von Minecraft beziehungsweise dem Modloader unterscheiden.

Echte Leistungswarnungen werden nicht pauschal unterdrückt. Eine Warnung ist nicht automatisch ein Fehler, sollte bei wiederholten Problemen aber untersucht werden.

## 21. Modpacks, Lizenz und Support

FrameGuard wird unter **All Rights Reserved** veröffentlicht.

Unter den Lizenzbedingungen erlaubt sind:

- Nutzung auf privaten und öffentlichen Servern.
- Einbindung der unveränderten JAR in kostenlose Modpacks.
- Anpassung und Weitergabe von FrameGuard-Konfigurationen.
- Freiwillige Spenden, sofern sie keine Voraussetzung für den Zugang sind.

Nicht erlaubt sind insbesondere:

- Verkauf von FrameGuard oder veränderten Versionen.
- Weitergabe veränderter FrameGuard-JARs.
- Unberechtigte Veröffentlichung oder Weitergabe des Quellcodes beziehungsweise seiner Assets.
- Ausgabe von FrameGuard als eigenes Werk.

Die Mod soll aus der offiziellen Quelle bezogen werden. Maßgeblich ist die mit der jeweiligen Veröffentlichung gelieferte Lizenz.

Die dokumentierte API kann verwendet werden, ohne den FrameGuard-Quellcode zu veröffentlichen oder die FrameGuard-JAR zu verändern.

Vor dem Teilen von Diagnosepaketen auch gefilterte Berichte auf persönliche und serverspezifische Informationen prüfen.

### Offizielle Links

- [[FrameGuard auf CurseForge](https://www.curseforge.com/minecraft/mc-mods/frameguard)](https://www.curseforge.com/minecraft/mc-mods/frameguard)
- [[FrameGuard-Discord-Server](https://discord.gg/hH7mPYR9vG)](https://discord.gg/hH7mPYR9vG)

Hilfreich für Fehlermeldungen sind:

- Genaue FrameGuard-Ausgabe.
- Minecraft- und Modloader-Version.
- Betroffene Funktion.
- Kurze Anleitung zum Nachstellen.
- Relevante Einstellungen.
- Ein vor dem Teilen geprüftes Diagnosepaket.