<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>FrameGuard Wiki</span></h1><h2><span>Übersicht</span></h2><p><strong><span>FrameGuard</span></strong><span> ist eine konfigurierbare Performance-, Schutz-, Überwachungs- und Diagnose-Mod für Minecraft.</span></p><p><span>Die Mod ist für </span><strong><span>Forge</span></strong><span> und </span><strong><span>NeoForge</span></strong><span> erhältlich und kann auf Clients, dedizierten Servern sowie in Einzelspielerwelten verwendet werden. Sie kombiniert serverseitige Schutzsysteme mit clientseitigen Diagnose- und Anzeigehilfen.</span></p><p><span>FrameGuard richtet sich besonders an:</span></p><ul><li><p><span>Öffentliche und private Minecraft-Server</span></p></li><li><p><span>Survival-, Citybuild-, OneBlock- und Farmserver</span></p></li><li><p><span>Technische Server mit vielen Entities oder Farmen</span></p></li><li><p><span>Große Modpacks</span></p></li><li><p><span>Server mit hoher Item-, XP- oder TNT-Last</span></p></li><li><p><span>Administratoren, die Performance-Probleme leichter erkennen möchten</span></p></li><li><p><span>Spieler, die ausführlichere FPS-, Framezeit-, Ping-, TPS- und Systeminformationen benötigen</span></p></li></ul><p><span>Alle wichtigen Bereiche können getrennt konfiguriert werden. Dadurch können Serverbetreiber nur die Funktionen aktivieren, die für ihren Server benötigt werden.</span></p><h2><span>Unterstützte Editionen</span></h2><p><span>FrameGuard wird als getrennte Forge- und NeoForge-Datei veröffentlicht.</span></p>
Edition | Minecraft | Mindestversion des Modloaders | Java
-- | -- | -- | --
Forge | 1.20.1 | Forge 47.4.20 oder neuer | Java 17
NeoForge | 1.21.1 | NeoForge 21.1.230 oder neuer | Java 21

<p><span>Die Tasten können über die Minecraft-Steuerung geändert werden.</span></p><p><span>Beim Zurücksetzen werden die bisher gesammelten Statistiken der aktuellen Sitzung verworfen. Danach beginnt FrameGuard mit einer neuen Messung.</span></p><h2><span>Sitzungsverhalten</span></h2><p><span>FrameGuard kann die Performancewerte bei bestimmten Ereignissen automatisch zurücksetzen:</span></p><ul><li><p><span>beim Betreten eines Servers oder einer Welt</span></p></li><li><p><span>beim Verlassen eines Servers oder einer Welt</span></p></li><li><p><span>beim Beginn einer neuen Sitzung</span></p></li><li><p><span>beim Wechsel auf den normalen HUD-Modus nach einem Beitritt</span></p></li></ul><p><span>Diese Einstellungen verhindern, dass alte Messwerte aus einer vorherigen Welt oder Serververbindung die neue Messung verfälschen.</span></p><h2><span>Entity Render Guard</span></h2><p><span>Der Entity Render Guard schützt den Client vor starken FPS-Einbrüchen in Gebieten mit sehr vielen darstellbaren Entities.</span></p><p><span>Wenn die konfigurierte Gesamtgrenze überschritten wird, kann FrameGuard weiter entfernte lebende Entities von der Darstellung ausschließen.</span></p><p><span>Die Entities werden dabei nicht vom Server oder aus der Welt gelöscht. Es wird ausschließlich ihre clientseitige Darstellung begrenzt.</span></p><h3><span>Schutzregeln</span></h3><p><span>Folgende Entities können von der Begrenzung ausgenommen werden:</span></p><ul><li><p><span>Spieler</span></p></li><li><p><span>benannte Entities</span></p></li><li><p><span>gezähmte Entities</span></p></li><li><p><span>Enderdrachen</span></p></li><li><p><span>Wither</span></p></li><li><p><span>Entities innerhalb einer festgelegten Entfernung</span></p></li></ul><p><span>Die Entfernung wird in Chunks eingestellt. Entities innerhalb dieses Bereichs bleiben sichtbar, selbst wenn die allgemeine Entity-Grenze überschritten wurde.</span></p><h3><span>Wichtige Hinweise</span></h3><p><span>Der Entity Render Guard:</span></p><ul><li><p><span>löscht keine Entities</span></p></li><li><p><span>verändert keine KI</span></p></li><li><p><span>verändert keine Lebenspunkte</span></p></li><li><p><span>verändert keine Serverdaten</span></p></li><li><p><span>beeinflusst keine Entity auf anderen Clients</span></p></li><li><p><span>betrifft ausschließlich die Darstellung auf dem eigenen Client</span></p></li></ul><p><span>Er hilft vor allem in überfüllten Farmen, Spawngebieten, Mobansammlungen oder Modpacks mit sehr vielen dargestellten Kreaturen.</span></p><h2><span>Diagnose- und Log-Export</span></h2><p><span>FrameGuard besitzt einen clientseitigen Befehl zum Erstellen eines Diagnosepakets:</span></p><pre><code><span>/frameguard exportlogs</span></code></pre><p><span>Der Export wird im Hintergrund ausgeführt, damit der Client während der Erstellung nicht unnötig blockiert wird.</span></p><p><span>Die ZIP-Datei wird im Minecraft-Spielordner unter folgendem Pfad gespeichert:</span></p><pre><code><span>frameguard-exports</span></code></pre><p><span>Abhängig von der Einstellung wird entweder nur die aktuellste ZIP behalten oder für jeden Export eine Datei mit Zeitstempel erzeugt.</span></p><p><span>Ein Diagnosepaket kann unter anderem enthalten:</span></p><ul><li><p><code><span>latest.log</span></code></p></li><li><p><code><span>debug.log</span></code><span>, falls vorhanden</span></p></li><li><p><span>vorhandene komprimierte Logs</span></p></li><li><p><span>aktuelle Crash-Reports</span></p></li><li><p><span>FrameGuard-Client-Config</span></p></li><li><p><span>FrameGuard-Server-Config</span></p></li><li><p><span>Configs einer integrierten Einzelspielerwelt</span></p></li><li><p><span>gefilterte wichtige Logzeilen</span></p></li><li><p><span>Kontextzeilen vor und nach Treffern</span></p></li><li><p><span>eine Zusammenfassung des Exports</span></p></li></ul><h3><span>Filterung</span></h3><p><span>FrameGuard sucht in den Logs nach wichtigen Hinweisen und kann bekannte, wenig hilfreiche Meldungen ignorieren.</span></p><p><span>Konfigurierbar sind:</span></p><ul><li><p><span>Anzahl der Kontextzeilen</span></p></li><li><p><span>maximale Anzahl gefundener Stellen</span></p></li><li><p><span>maximale Anzahl ausgegebener Zeilen</span></p></li><li><p><span>zusätzliche Ignore-Muster</span></p></li><li><p><span>ob nur die neueste ZIP behalten wird</span></p></li></ul><p><span>Der Export verändert die ursprünglichen Log- und Config-Dateien nicht.</span></p><h3><span>Automatischer Export nach einem Absturz</span></h3><p><span>Der automatische Diagnoseexport kann in der Client-Config ein- oder ausgeschaltet werden.</span></p><p><span>Bei einer unbehandelten Ausnahme versucht FrameGuard, einen Diagnoseexport zu erstellen. Falls ein unmittelbarer Export nicht abgeschlossen werden kann, kann ein Marker für den nächsten Start hinterlegt werden. Nach dem nächsten erfolgreichen Start versucht FrameGuard, den ausstehenden Export nachzuholen.</span></p><p><span>Ein automatischer Export kann nicht garantieren, jeden möglichen Absturz zu erfassen. Sehr frühe Startfehler, ein harter Prozessabbruch oder ein vollständiger Systemabsturz können verhindern, dass der Export noch ausgeführt wird.</span></p><h2><span>Server-Funktionen</span></h2><h2><span>Globales Performance-System</span></h2><p><span>Die serverseitigen Performancefunktionen besitzen einen globalen Hauptschalter.</span></p><p><span>Ist das Performance-System deaktiviert, werden die dazugehörigen Optimierer und Schutzsysteme nicht ausgeführt.</span></p><p><span>Zusätzlich sind Profile verfügbar:</span></p><ul><li><p><code><span>off</span></code></p></li><li><p><code><span>safe</span></code></p></li><li><p><code><span>balanced</span></code></p></li><li><p><code><span>aggressive</span></code></p></li></ul><p><span>Die Profile dienen als übergeordnete Abstimmung. Einzelne Bereiche besitzen weiterhin eigene Schalter, Intervalle und Grenzwerte.</span></p><p><span>Nicht jedes Profil verändert automatisch jede einzelne Einstellung. Für eine genaue Serverkonfiguration sind deshalb die Werte der einzelnen Systeme entscheidend.</span></p><h2><span>XP-Orb-Zusammenführung</span></h2><p><span>FrameGuard kann nahe beieinanderliegende XP-Orbs zusammenführen.</span></p><p><span>Dabei wird die vorhandene Gesamtmenge an Erfahrung erhalten. Es werden keine zusätzlichen Erfahrungspunkte erzeugt und keine Erfahrungspunkte absichtlich entfernt.</span></p><p><span>Das Ziel ist, die Anzahl gleichzeitig aktiver XP-Orb-Entities zu reduzieren.</span></p><p><span>Konfigurierbar sind:</span></p><ul><li><p><span>Aktivierung</span></p></li><li><p><span>Suchradius</span></p></li><li><p><span>Scan-Intervall</span></p></li><li><p><span>maximaler XP-Wert pro zusammengeführtem Orb</span></p></li><li><p><span>maximale Anzahl bearbeiteter Orbs pro Scan</span></p></li><li><p><span>maximale Anzahl Zusammenführungen pro Scan</span></p></li></ul><p><span>FrameGuard verarbeitet nur gültige, aktive XP-Orbs. Das Zusammenführen findet serverseitig und dimensionsübergreifend statt.</span></p><h3><span>Auswirkungen auf Farmen</span></h3><p><span>Die XP-Ausbeute einer Farm soll durch die Zusammenführung nicht verringert werden. FrameGuard verändert die vorhandene Erfahrung nicht, sondern fasst mehrere Orb-Entities zu weniger Entities zusammen.</span></p><p><span>Das kann besonders bei großen Mobfarmen helfen, bei denen sehr viele kleine XP-Orbs entstehen.</span></p><h2><span>Boden-Item-Zusammenführung</span></h2><p><span>FrameGuard kann kompatible Item-Entities auf dem Boden über eine größere Entfernung zusammenführen.</span></p><p><span>Zusammengeführt werden nur Items, deren Itemtyp und zusätzliche Daten zusammenpassen. Unterschiedliche Items oder Items mit unterschiedlichen Daten werden nicht vermischt.</span></p><p><span>Konfigurierbar sind:</span></p><ul><li><p><span>Aktivierung</span></p></li><li><p><span>Suchradius</span></p></li><li><p><span>Scan-Intervall</span></p></li><li><p><span>Multiplikator für Boden-Stacks</span></p></li><li><p><span>absolute maximale Boden-Stackgröße</span></p></li><li><p><span>maximale Zusammenführungen pro Scan</span></p></li><li><p><span>maximale Item-Entities pro Scan</span></p></li><li><p><span>Schutzzeit für von Spielern gedroppte Items</span></p></li></ul><h3><span>Was wird nicht verändert?</span></h3><p><span>Die Optimierung verändert nicht:</span></p><ul><li><p><span>die normale Inventar-Stackgröße</span></p></li><li><p><span>die Stackgröße in Kisten</span></p></li><li><p><span>die Stackgröße in Maschinen</span></p></li><li><p><span>Rezepte</span></p></li><li><p><span>Itemtypen</span></p></li><li><p><span>zusätzliche Itemdaten</span></p></li></ul><p><span>Die größere Stackmenge gilt nur für die zusammengeführte Item-Entity auf dem Boden.</span></p><h2><span>Schutz für von Spielern gedroppte Items</span></h2><p><span>Wenn ein Spieler ein Item selbst aus dem Inventar wirft, kann FrameGuard dieses Item vorübergehend markieren.</span></p><p><span>Während der Schutzzeit wird es nicht von der FrameGuard-Boden-Item-Zusammenführung oder dem Cleanup verarbeitet.</span></p><p><span>Die Schutzzeit wird in Ticks eingestellt:</span></p><pre><code><span>20 Ticks = ungefähr 1 Sekunde</span></code></pre><p><span>Der Schutz verhindert, dass gerade abgelegte oder versehentlich weggeworfene Gegenstände sofort durch einen automatischen Cleanup entfernt werden.</span></p><h2><span>Boden-Item-Cleanup</span></h2><p><span>Der Cleanup überwacht die Anzahl nicht geschützter Item-Entities auf dem Server.</span></p><p><span>Wird das konfigurierte Limit überschritten, kann ein Countdown gestartet werden. Während des Countdowns prüft FrameGuard regelmäßig erneut, ob die Itemanzahl weiterhin über dem Limit liegt.</span></p><p><span>Fällt die Anzahl rechtzeitig wieder unter das Limit, wird der Cleanup abgebrochen.</span></p><h3><span>Konfigurierbare Bereiche</span></h3><ul><li><p><span>Aktivierung</span></p></li><li><p><span>maximales Limit ungeschützter Item-Entities</span></p></li><li><p><span>Prüfintervall</span></p></li><li><p><span>Dauer des Warn-Countdowns</span></p></li><li><p><span>Aktivierung globaler Warnmeldungen</span></p></li><li><p><span>Zeitpunkte einzelner Warnmeldungen</span></p></li><li><p><span>maximale Anzahl entfernter Items pro Cleanup</span></p></li></ul><p><span>Ein Entfernungsmaximum von </span><code><span>0</span></code><span> bedeutet, dass kein zusätzliches Entfernungslimit angewendet wird.</span></p><h3><span>Warnmeldungen</span></h3><p><span>Administratoren können festlegen, zu welchen Zeitpunkten Warnungen erscheinen, beispielsweise:</span></p><pre><code><span>30, 15, 10, 5, 3, 2, 1</span></code></pre><p><span>Dadurch haben Spieler Zeit, wichtige ungeschützte Items aufzuheben.</span></p><h2><span>Entity Cramming Guard</span></h2><p><span>Der FrameGuard Entity Cramming Guard überwacht ausgewählte nicht lebende Entities, die sich auf derselben Blockposition sammeln.</span></p><p><span>Spieler und normale lebende Kreaturen werden von diesem zusätzlichen FrameGuard-Guard nicht gelöscht. Erfahrungskugeln werden ebenfalls nicht durch diesen Bereich verarbeitet.</span></p><p><span>Je nach Konfiguration können unter anderem berücksichtigt oder ignoriert werden:</span></p><ul><li><p><span>Rüstungsständer</span></p></li><li><p><span>Boden-Items</span></p></li><li><p><span>gezündetes TNT</span></p></li><li><p><span>ausdrücklich ausgeschlossene Entity-IDs</span></p></li><li><p><span>andere nicht lebende Entities</span></p></li></ul><h3><span>Grenzwert</span></h3><p><span>Der Grenzwert kann direkt in FrameGuard eingestellt werden.</span></p><p><span>Ein Wert von </span><code><span>0</span></code><span> bedeutet, dass FrameGuard versucht, die Vanilla-Regel</span></p><pre><code><span>maxEntityCramming</span></code></pre><p><span>zu verwenden.</span></p><p><span>Ist auch die Vanilla-Regel auf </span><code><span>0</span></code><span> gestellt, findet durch diesen Guard keine Begrenzung statt.</span></p><h3><span>Vorsicht</span></h3><p><span>Wenn das Löschen überschüssiger Entities aktiviert ist, werden Entities oberhalb des Limits tatsächlich aus der Welt entfernt.</span></p><p><span>Für technische Konstruktionen, Mod-Entities, Fahrzeuge oder andere wichtige nicht lebende Entities sollten zuerst sichere Grenzwerte und gegebenenfalls Ausnahmen eingerichtet werden.</span></p><h2><span>TNT Guard</span></h2><p><span>Der TNT Guard soll starke Lag-Spitzen durch zu viel gleichzeitig aktives TNT begrenzen.</span></p><p><span>Er kann abhängig von Profil, Server-TPS und Konfiguration verhindern, dass weiteres TNT aktiviert bleibt, wenn der Server bereits stark belastet ist.</span></p><p><span>Mögliche Schutzentscheidungen basieren auf:</span></p><ul><li><p><span>Aktivierung des TNT Guards</span></p></li><li><p><span>ausgewähltem TNT-Profil</span></p></li><li><p><span>aktueller Server-TPS</span></p></li><li><p><span>konfiguriertem TPS-Grenzwert</span></p></li><li><p><span>maximal erlaubter aktiver TNT-Menge</span></p></li><li><p><span>Verhalten für blockiertes TNT</span></p></li><li><p><span>Fallback-Verhalten bei bereits erzeugtem gezündetem TNT</span></p></li></ul><h3><span>TNT-Profile</span></h3><p><span>Für den TNT Guard können Profile wie diese verwendet werden:</span></p><ul><li><p><code><span>minimal</span></code></p></li><li><p><code><span>standard</span></code></p></li><li><p><code><span>aggressive</span></code></p></li></ul><p><span>Das Profil bestimmt, wie stark der Guard eingreift. Die konkrete interne Verarbeitung ist an die jeweilige Forge- beziehungsweise NeoForge-Umgebung angepasst.</span></p><h3><span>Verhalten bei blockiertem TNT</span></h3><p><span>Abhängig von Edition und Konfiguration kann FrameGuard versuchen, eine problematische TNT-Aktivierung zu verhindern oder den TNT-Block zu erhalten.</span></p><p><span>Falls ein bereits erzeugtes Primed-TNT nicht sicher erhalten werden kann, steht ein konfigurierbares Fallback-Verhalten zur Verfügung.</span></p><h3><span>Wichtige Abgrenzung</span></h3><p><span>Der TNT Guard ist kein vollständiges TNT-Verbot.</span></p><p><span>Er soll kontrollieren, wann neue oder zusätzliche TNT-Aktivität für den Server zu belastend wird. Dadurch kann sich das Verhalten sehr großer TNT-Ketten gegenüber Vanilla verändern.</span></p><p><span>Vor dem Einsatz auf einem öffentlichen Server sollten TNT-Farmen, Redstone-Konstruktionen und größere Kettenreaktionen in einer Testwelt geprüft werden.</span></p><h2><span>Item-Ban-System</span></h2><p><span>Das Item-Ban-System ermöglicht es Administratoren, bestimmte Item-IDs serverweit zu verbieten.</span></p><p><span>Beispiele für Item-IDs:</span></p><pre><code><span>minecraft:bedrock
minecraft:command_block
beispielmod:problematisches_item</span></code></pre><p><span>Je nach Konfiguration kann FrameGuard gebannte Items entfernen aus:</span></p><ul><li><p><span>Spielerinventaren</span></p></li><li><p><span>Ausrüstungsslots, soweit sie Teil des Spielerinventars sind</span></p></li><li><p><span>Enderkisten</span></p></li><li><p><span>aktuell geöffneten Container-Menüs</span></p></li><li><p><span>dem vom Mauszeiger getragenen Menü-Stack</span></p></li><li><p><span>gedroppten Item-Entities</span></p></li></ul><p><span>Zusätzlich kann FrameGuard:</span></p><ul><li><p><span>das Aufheben gebannter Items verhindern</span></p></li><li><p><span>die Benutzung gebannter Items verhindern</span></p></li><li><p><span>Interaktionen mit gebannten Items abbrechen</span></p></li><li><p><span>Spieler über entfernte Items informieren</span></p></li><li><p><span>online vorhandene gebannte Items direkt nach dem Bann bereinigen</span></p></li></ul><p><span>Benachrichtigungen besitzen eine kurze Abklingzeit, damit Spieler nicht mit identischen Meldungen überflutet werden.</span></p><h3><span>Anwendungsfälle</span></h3><p><span>Das Item-Ban-System eignet sich beispielsweise für:</span></p><ul><li><p><span>fehlerhafte Mod-Items</span></p></li><li><p><span>Items mit bekannten Exploits</span></p></li><li><p><span>unerwünschte Creative- oder Admin-Items</span></p></li><li><p><span>Items, die nicht zum Serverkonzept passen</span></p></li><li><p><span>Items, die in einer bestimmten Modpack-Konfiguration Probleme verursachen</span></p></li></ul><p><span>Das System ersetzt keine Berechtigungs-Mod und keine allgemeine Block- oder Rezeptverwaltung. Es arbeitet anhand konkreter Item-IDs.</span></p><h2><span>Better-WorldGen-Diagnosen</span></h2><p><span>Die Better-WorldGen-Diagnosen helfen Serveradministratoren dabei, auffällige Chunk-Aktivität und hohe Server- beziehungsweise Weltlast zu erkennen.</span></p><p><span>Die aktive Diagnose kann unter anderem überwachen:</span></p><ul><li><p><span>Chunk-Ladevorgänge pro Sekunde</span></p></li><li><p><span>Chunk-Entladevorgänge pro Sekunde</span></p></li><li><p><span>kombinierte Chunk-Aktivität pro Sekunde</span></p></li><li><p><span>besonders betroffene Dimensionen</span></p></li><li><p><span>durchschnittliche Tickdauer innerhalb eines Messfensters</span></p></li><li><p><span>hohe Server- oder Weltlast</span></p></li></ul><p><span>Wird ein konfigurierter Grenzwert überschritten, schreibt FrameGuard eine Warnung in das Server-Log.</span></p><p><span>Optional können Warnungen zusätzlich an online befindliche Serveroperatoren gesendet werden.</span></p><h3><span>Was die Diagnose nicht macht</span></h3><p><span>Die aktive Better-WorldGen-Diagnose:</span></p><ul><li><p><span>löscht keine Chunks</span></p></li><li><p><span>regeneriert keine Chunks</span></p></li><li><p><span>verändert kein Terrain</span></p></li><li><p><span>ersetzt keine Dimension</span></p></li><li><p><span>verschiebt keine Strukturen</span></p></li><li><p><span>blockiert keine Strukturentstehung</span></p></li><li><p><span>verändert keine Biome</span></p></li><li><p><span>verändert keine Seeds</span></p></li></ul><p><span>Sie dient der Überwachung und Ursachenanalyse.</span></p><h3><span>Hohe Chunk-Aktivität</span></h3><p><span>Eine Warnung wegen hoher Chunk-Aktivität bedeutet nicht automatisch, dass FrameGuard oder der Server fehlerhaft arbeitet.</span></p><p><span>Mögliche Ursachen sind:</span></p><ul><li><p><span>Spieler erkunden neue Weltbereiche</span></p></li><li><p><span>schnelle Reisen mit Elytren</span></p></li><li><p><span>Teleports</span></p></li><li><p><span>Chunkloader</span></p></li><li><p><span>Karten- oder Pregeneration-Tools</span></p></li><li><p><span>neue Dimensionen</span></p></li><li><p><span>Mod-Strukturen</span></p></li><li><p><span>Maschinen, die Chunks aktiv halten</span></p></li><li><p><span>Serverstart oder Weltladephase</span></p></li></ul><p><span>Die Warnung zeigt, dass in kurzer Zeit ungewöhnlich viele Chunk-Lade- und Entladevorgänge gemessen wurden.</span></p><h3><span>Hohe Server- oder Weltlast</span></h3><p><span>FrameGuard kann die durchschnittliche Tickdauer in einem Messfenster beobachten.</span></p><p><span>Eine hohe durchschnittliche Tickdauer kann viele Ursachen haben:</span></p><ul><li><p><span>große Entitymengen</span></p></li><li><p><span>aufwendige Weltgenerierung</span></p></li><li><p><span>Chunkloader</span></p></li><li><p><span>Maschinen oder Kabelnetzwerke</span></p></li><li><p><span>große Farmen</span></p></li><li><p><span>andere Mods</span></p></li><li><p><span>langsame Datenträger</span></p></li><li><p><span>zu wenig CPU-Leistung</span></p></li><li><p><span>Garbage-Collection</span></p></li><li><p><span>zu hohe Sicht- oder Simulationsweite</span></p></li></ul><p><span>Die Meldung ist ein Diagnosehinweis und kein eindeutiger Beweis für eine einzelne Ursache.</span></p><h2><span>TPS-Synchronisierung</span></h2><p><span>Wenn FrameGuard auf dem Server installiert ist, kann der Server regelmäßig seinen berechneten TPS-Wert an Clients mit FrameGuard senden.</span></p><p><span>Konfigurierbar sind:</span></p><ul><li><p><span>Aktivierung der TPS-Synchronisierung</span></p></li><li><p><span>Übertragungsintervall in Ticks</span></p></li></ul><p><span>Ist FrameGuard nicht auf dem Server vorhanden oder die Synchronisierung deaktiviert, kann der Client keinen FrameGuard-TPS-Wert empfangen. Das HUD kann in diesem Fall </span><code><span>N/A</span></code><span> anzeigen.</span></p><h2><span>Befehle</span></h2><h2><span>Clientbefehl</span></h2><h3><span>Logs exportieren</span></h3><pre><code><span>/frameguard exportlogs</span></code></pre><p><span>Erstellt ein Diagnosepaket im Ordner:</span></p><pre><code><span>frameguard-exports</span></code></pre><p><span>Dieser Befehl wird clientseitig ausgeführt.</span></p><h2><span>Serverbefehle</span></h2><h3><span>Item in der Hand bannen</span></h3><pre><code><span>/frameguard item ban</span></code></pre><p><span>Der ausführende Administrator muss das gewünschte Item in der Hand halten.</span></p><p><span>Nach einem erfolgreichen Bann wird die Item-ID gespeichert. Bereits vorhandene Exemplare können unmittelbar aus Online-Spielerinventaren und der Welt entfernt werden.</span></p><h3><span>Bannliste anzeigen</span></h3><pre><code><span>/frameguard item banlist</span></code></pre><p><span>Alternativ:</span></p><pre><code><span>/frameguard item list</span></code></pre><p><span>Beide Befehle zeigen die aktuelle Liste gebannter Item-IDs an.</span></p><h3><span>Item entbannen</span></h3><pre><code><span>/frameguard item unban &lt;item_id&gt;</span></code></pre><p><span>Beispiel:</span></p><pre><code><span>/frameguard item unban minecraft:bedrock</span></code></pre><p><span>Das Entfernen aus der Bannliste gibt bereits gelöschte Items nicht zurück. Es erlaubt lediglich, dass das Item zukünftig wieder vorhanden sein kann.</span></p><h3><span>Better-WorldGen-Status anzeigen</span></h3><pre><code><span>/frameguard betterworldgen status</span></code></pre><p><span>Der Befehl zeigt den aktuellen Konfigurationsstatus des Better-WorldGen-Bereichs und seiner Diagnoseeinstellungen an.</span></p><h2><span>Befehlsberechtigungen</span></h2><p><span>Die benötigte Berechtigungsstufe kann in der Server-Config eingestellt werden.</span></p><p><span>Der zulässige Bereich entspricht den Minecraft-Berechtigungsstufen von </span><code><span>0</span></code><span> bis </span><code><span>4</span></code><span>. Der Standardwert ist </span><code><span>3</span></code><span>.</span></p><p><span>Für öffentliche Server sollte diese Einstellung nicht unnötig niedrig gesetzt werden, da Item-Ban-Befehle vorhandene Items serverweit entfernen können.</span></p><h2><span>Wichtige Config-Bereiche</span></h2><h3><span>Client</span></h3><p><span>Aktiv verwendete Client-Bereiche umfassen unter anderem:</span></p><pre><code><span><span>[hud_thresholds]</span>
<span>[hud_state]</span>
<span>[hud]</span>
<span>[performance.client]</span>
<span>[performance.client.entity_render_guard]</span>
<span>[debug_hud]</span>
<span>[hud_visible]</span>
<span>[network_thresholds]</span>
<span>[session]</span>
<span>[network]</span>
<span>[crash_export]</span>
<span>[log_export]</span></span></code></pre><h3><span>Server</span></h3><p><span>Aktiv verwendete Server-Bereiche umfassen unter anderem:</span></p><pre><code><span><span>[tps_sync]</span>
<span>[commands]</span>
<span>[performance]</span>
<span>[performance.server.entity_cramming_guard]</span>
<span>[performance.server.xp_orb_merge]</span>
<span>[performance.server.ground_item_merge]</span>
<span>[performance.server.ground_item_cleanup]</span>
<span>[performance.server.tnt_guard]</span>
<span>[item_ban]</span>
<span>[better_worldgen]</span>
<span>[better_worldgen.diagnostics]</span></span></code></pre><p><span>Nicht jeder intern vorhandene Config-Schlüssel stellt automatisch eine eigenständige aktive Funktion dar. Diese Wiki dokumentiert nur Systeme, deren Verhalten im aktuellen Forge- und NeoForge-Projekt tatsächlich angebunden ist.</span></p><h2><span>Empfohlene Servereinrichtung</span></h2><p><span>Für einen neuen Server empfiehlt sich folgende Reihenfolge:</span></p><ol start="1"><li><p><span>FrameGuard installieren.</span></p></li><li><p><span>Server einmal vollständig starten.</span></p></li><li><p><span>Server wieder stoppen.</span></p></li><li><p><span>Erzeugte Config-Dateien sichern.</span></p></li><li><p><span>Server-Config prüfen.</span></p></li><li><p><span>Nicht benötigte Systeme deaktivieren.</span></p></li><li><p><span>Grenzwerte zunächst vorsichtig einstellen.</span></p></li><li><p><span>Server starten.</span></p></li><li><p><span>Log und TPS beobachten.</span></p></li><li><p><span>Werte schrittweise unter realer Last anpassen.</span></p></li></ol><p><span>Ändere nicht viele aggressive Einstellungen gleichzeitig. Andernfalls ist später schwer festzustellen, welche Änderung ein unerwartetes Verhalten verursacht.</span></p><h2><span>Empfohlene Tests</span></h2><p><span>Vor dem Einsatz auf einem öffentlichen Server sollten mindestens folgende Bereiche getestet werden:</span></p><ul><li><p><span>große XP-Farm</span></p></li><li><p><span>große Menge gedroppter Items</span></p></li><li><p><span>Spieler-Drop-Schutz</span></p></li><li><p><span>Cleanup-Countdown</span></p></li><li><p><span>TNT-Kettenreaktion</span></p></li><li><p><span>TNT bei niedriger TPS</span></p></li><li><p><span>technische Konstruktionen mit vielen nicht lebenden Entities</span></p></li><li><p><span>gebannte Items in Inventaren</span></p></li><li><p><span>gebannte Items in Enderkisten</span></p></li><li><p><span>gebannte Items in geöffneten Containern</span></p></li><li><p><span>gebannte Boden-Items</span></p></li><li><p><span>neue Chunks und Dimensionswechsel</span></p></li><li><p><span>Client-HUD in allen drei Modi</span></p></li><li><p><span>Entity Render Guard in einer großen Entityansammlung</span></p></li><li><p><span>manueller Log-Export</span></p></li></ul><p><span>Tests sollten in einer separaten Testwelt oder mit einem aktuellen Welt-Backup durchgeführt werden.</span></p><h2><span>Kompatibilität</span></h2><p><span>FrameGuard ist darauf ausgelegt, möglichst unabhängig von anderen Mods zu arbeiten. Konflikte sind trotzdem möglich, wenn mehrere Mods dieselben Spielbereiche beeinflussen.</span></p><p><span>Besonders relevant sind andere Mods mit Funktionen für:</span></p><ul><li><p><span>Item-Entity-Zusammenführung</span></p></li><li><p><span>Item-Cleanup</span></p></li><li><p><span>XP-Orb-Zusammenführung</span></p></li><li><p><span>Entity-Limits</span></p></li><li><p><span>Entity-Rendering</span></p></li><li><p><span>TNT-Verhalten</span></p></li><li><p><span>Inventar- oder Item-Bans</span></p></li><li><p><span>Netzwerk-HUDs</span></p></li><li><p><span>Server-TPS-Messung</span></p></li><li><p><span>Chunk-Diagnosen</span></p></li></ul><p><span>Wenn ein Konflikt vermutet wird, sollte zunächst nur der betroffene FrameGuard-Bereich deaktiviert werden. Danach kann geprüft werden, ob das Problem weiterhin auftritt.</span></p><h2><span>Fehlerbehebung</span></h2><h3><span>Minecraft startet nicht</span></h3><p><span>Prüfe:</span></p><ul><li><p><span>Ist die Minecraft-Version richtig?</span></p></li><li><p><span>Wird der richtige Modloader verwendet?</span></p></li><li><p><span>Ist die richtige FrameGuard-Datei installiert?</span></p></li><li><p><span>Wird die benötigte Java-Version verwendet?</span></p></li><li><p><span>Wurde versehentlich die Forge-Datei in NeoForge installiert?</span></p></li><li><p><span>Wurde versehentlich die NeoForge-Datei in Forge installiert?</span></p></li><li><p><span>Befinden sich mehrere FrameGuard-Versionen gleichzeitig im </span><code><span>mods</span></code><span>-Ordner?</span></p></li><li><p><span>Enthält das Log einen Hinweis auf eine fehlende Abhängigkeit?</span></p></li></ul><h3><span>Das HUD erscheint nicht</span></h3><p><span>Prüfe:</span></p><ul><li><p><span>Ist FrameGuard auf dem Client installiert?</span></p></li><li><p><span>Ist das HUD in der Client-Config aktiviert?</span></p></li><li><p><span>Wurde das HUD mit </span><code><span>F9</span></code><span> ausgeschaltet?</span></p></li><li><p><span>Ist eine andere Taste für FrameGuard eingestellt?</span></p></li><li><p><span>Verdeckt ein anderes HUD die FrameGuard-Anzeige?</span></p></li><li><p><span>Liegt die konfigurierte Position außerhalb des sichtbaren Bereichs?</span></p></li></ul><h3><span>TPS zeigt N/A</span></h3><p><span>Mögliche Ursachen:</span></p><ul><li><p><span>FrameGuard ist nicht auf dem Server installiert.</span></p></li><li><p><span>TPS-Synchronisierung ist serverseitig deaktiviert.</span></p></li><li><p><span>Der Client hat den FrameGuard-Serverstatus noch nicht empfangen.</span></p></li><li><p><span>Client und Server verwenden nicht zueinander passende Ausgaben.</span></p></li><li><p><span>Die Netzwerkverbindung wurde unterbrochen.</span></p></li></ul><h3><span>CPU, RAM oder GPU zeigen N/A</span></h3><p><span>Nicht jeder Wert kann auf jedem Betriebssystem, jeder Java-Umgebung oder jeder Hardware zuverlässig gelesen werden.</span></p><p><span>Prüfe:</span></p><ul><li><p><span>Ist Ressourcenüberwachung aktiviert?</span></p></li><li><p><span>Ist der einzelne Wert in der Config sichtbar geschaltet?</span></p></li><li><p><span>Ist </span><code><span>show_unavailable_as_na</span></code><span> aktiviert?</span></p></li><li><p><span>Ist der jeweilige System-Fallback erlaubt?</span></p></li></ul><p><code><span>N/A</span></code><span> bedeutet, dass FrameGuard keinen ausreichend zuverlässigen Wert erhalten hat.</span></p><h3><span>Config sieht falsch aus</span></h3><ol start="1"><li><p><span>Client oder Server stoppen.</span></p></li><li><p><span>Betroffene Config sichern.</span></p></li><li><p><span>Config aus dem aktiven Ordner entfernen.</span></p></li><li><p><span>FrameGuard erneut starten.</span></p></li><li><p><span>Neu erzeugte Datei prüfen.</span></p></li><li><p><span>Benötigte Werte vorsichtig übertragen.</span></p></li></ol><h3><span>Server laggt weiterhin</span></h3><p><span>FrameGuard kann bestimmte Lag-Quellen reduzieren und Diagnosehinweise liefern. Die Mod ersetzt keine vollständige Serveranalyse.</span></p><p><span>Prüfe zusätzlich:</span></p><ul><li><p><span>Entityanzahl</span></p></li><li><p><span>Hopper und Redstone</span></p></li><li><p><span>Maschinen und Kabelnetzwerke</span></p></li><li><p><span>Chunkloader</span></p></li><li><p><span>Sichtweite</span></p></li><li><p><span>Simulationsweite</span></p></li><li><p><span>Weltgenerierung</span></p></li><li><p><span>große Farmen</span></p></li><li><p><span>Datenträgergeschwindigkeit</span></p></li><li><p><span>verfügbare CPU-Leistung</span></p></li><li><p><span>verfügbare RAM-Menge</span></p></li><li><p><span>Java-Startparameter</span></p></li><li><p><span>andere Mods und Plugins</span></p></li></ul><h3><span>Items verschwinden unerwartet</span></h3><p><span>Prüfe:</span></p><ul><li><p><code><span>item_ban.banned_items</span></code></p></li><li><p><span>Item-Ban-Befehle</span></p></li><li><p><span>Boden-Item-Cleanup</span></p></li><li><p><span>Schutzzeit für Spieler-Drops</span></p></li><li><p><span>maximale Anzahl ungeschützter Boden-Items</span></p></li><li><p><span>Entity-Cramming-Ausnahmen</span></p></li><li><p><span>andere Cleanup- oder Anti-Lag-Mods</span></p></li></ul><h3><span>TNT verhält sich anders als in Vanilla</span></h3><p><span>Prüfe:</span></p><ul><li><p><span>ob der TNT Guard aktiviert ist</span></p></li><li><p><span>welches TNT-Profil verwendet wird</span></p></li><li><p><span>den TPS-Grenzwert</span></p></li><li><p><span>die maximale aktive TNT-Menge</span></p></li><li><p><span>das Verhalten für blockiertes TNT</span></p></li><li><p><span>das Fallback für bereits erzeugtes Primed-TNT</span></p></li><li><p><span>die aktuelle Server-TPS</span></p></li></ul><h2><span>Update-Anleitung</span></h2><p><span>Beim Aktualisieren von FrameGuard:</span></p><ol start="1"><li><p><span>Changelog der neuen Ausgabe lesen.</span></p></li><li><p><span>Server oder Client vollständig stoppen.</span></p></li><li><p><span>Welt und Config-Dateien sichern.</span></p></li><li><p><span>Alte FrameGuard-</span><code><span>.jar</span></code><span> aus dem aktiven </span><code><span>mods</span></code><span>-Ordner entfernen.</span></p></li><li><p><span>Neue passende </span><code><span>.jar</span></code><span> einfügen.</span></p></li><li><p><span>Prüfen, dass nur eine FrameGuard-Datei installiert ist.</span></p></li><li><p><span>Server oder Client starten.</span></p></li><li><p><span>Config und Log prüfen.</span></p></li><li><p><span>Alle wichtigen Schutzfunktionen testen.</span></p></li></ol><p><span>Forge und NeoForge müssen getrennt aktualisiert werden. Verwende niemals eine Datei für den falschen Modloader.</span></p><h2><span>Hinweise für Modpacks</span></h2><p><span>FrameGuard kann in kostenlosen Modpacks verwendet werden, wenn die unveränderte FrameGuard-</span><code><span>.jar</span></code><span> verwendet und die Lizenz eingehalten wird.</span></p><p><span>Modpack-Ersteller sollten:</span></p><ul><li><p><span>die richtige Edition verwenden</span></p></li><li><p><span>Client- und Server-Config getrennt prüfen</span></p></li><li><p><span>Cleanup-Werte nicht unnötig aggressiv setzen</span></p></li><li><p><span>Item-Bans dokumentieren</span></p></li><li><p><span>TNT-Schutz mit technischen Mods testen</span></p></li><li><p><span>Entity-Ausnahmen für wichtige Mod-Entities einrichten</span></p></li><li><p><span>Konfigurationen vor der Veröffentlichung testen</span></p></li><li><p><span>bei Updates das Changelog prüfen</span></p></li></ul><p><span>Eigene FrameGuard-Konfigurationsdateien dürfen für ein Modpack angepasst und verteilt werden.</span></p><h2><span>Datenschutz und lokale Diagnoseinformationen</span></h2><p><span>FrameGuard exportiert Diagnoseinformationen in lokale ZIP-Dateien im Minecraft-Spielordner.</span></p><p><span>Vor dem Weitergeben eines Diagnosepakets sollte geprüft werden, ob Logs persönliche oder serverspezifische Informationen enthalten, beispielsweise:</span></p><ul><li><p><span>Spielernamen</span></p></li><li><p><span>Serveradressen</span></p></li><li><p><span>lokale Dateipfade</span></p></li><li><p><span>installierte Mods</span></p></li><li><p><span>Mod- und Serverkonfigurationen</span></p></li><li><p><span>Chat- oder Konsolenausgaben</span></p></li><li><p><span>Systeminformationen</span></p></li></ul><p><span>FrameGuard lädt Diagnosepakete nicht automatisch zu einem externen Dienst hoch.</span></p><h2><span>Lizenz</span></h2><p><span>FrameGuard wird unter </span><strong><span>All Rights Reserved</span></strong><span> veröffentlicht.</span></p><p><span>Erlaubt sind:</span></p><ul><li><p><span>kostenlose Nutzung auf privaten Servern</span></p></li><li><p><span>kostenlose Nutzung auf öffentlichen Servern</span></p></li><li><p><span>Einbindung der unveränderten FrameGuard-</span><code><span>.jar</span></code><span> in kostenlose Modpacks</span></p></li><li><p><span>Weitergabe angepasster FrameGuard-Config-Dateien</span></p></li><li><p><span>freiwillige Spenden für Server oder Modpacks</span></p></li></ul><p><span>Nicht erlaubt sind:</span></p><ul><li><p><span>Verkauf von FrameGuard</span></p></li><li><p><span>Verkauf veränderter FrameGuard-Versionen</span></p></li><li><p><span>Weitergabe veränderter FrameGuard-</span><code><span>.jar</span></code><span>-Dateien</span></p></li><li><p><span>Veröffentlichung oder Weitergabe des Quellcodes</span></p></li><li><p><span>Veröffentlichung veränderten Quellcodes</span></p></li><li><p><span>Ausgabe von FrameGuard als eigenes Werk</span></p></li></ul><p><span>Ein Modpack darf nicht verkauft werden, wenn darin FrameGuard enthalten ist. Freiwillige Spenden sind erlaubt, solange sie nicht erforderlich sind, um das Modpack herunterzuladen oder auf FrameGuard zuzugreifen.</span></p><h2><span>Zusammenfassung</span></h2><p><span>FrameGuard kombiniert serverseitige Schutzsysteme mit clientseitigen Performance- und Diagnosewerkzeugen.</span></p><p><span>Zu den wichtigsten Funktionen gehören:</span></p><ul><li><p><span>XP-Orb-Zusammenführung</span></p></li><li><p><span>Boden-Item-Zusammenführung</span></p></li><li><p><span>Boden-Item-Cleanup mit Warnungen</span></p></li><li><p><span>Schutz kürzlich gedroppter Spieler-Items</span></p></li><li><p><span>Entity Cramming Guard</span></p></li><li><p><span>TPS-abhängiger TNT-Schutz</span></p></li><li><p><span>serverweites Item-Ban-System</span></p></li><li><p><span>Chunk-Aktivitäts- und Serverlastdiagnosen</span></p></li><li><p><span>TPS-Synchronisierung</span></p></li><li><p><span>Performance-HUD mit mehreren Modi</span></p></li><li><p><span>FPS-, Framezeit-, Ping- und TPS-Anzeige</span></p></li><li><p><span>RAM-, CPU- und GPU-Anzeige</span></p></li><li><p><span>clientseitiger Entity Render Guard</span></p></li><li><p><span>manueller Log-Export</span></p></li><li><p><span>optionaler automatischer Diagnoseexport</span></p></li></ul><p><span>FrameGuard kann dabei helfen, typische Performance-Probleme zu reduzieren und auffällige Server- oder Clientzustände sichtbar zu machen. Die Mod ersetzt jedoch keine vollständige Ursachenanalyse und sollte auf größeren Servern sorgfältig konfiguriert und getestet werden.</span></p><h2><span>Links</span></h2><h3><span>CurseForge</span></h3><p><a href="https://www.curseforge.com/minecraft/mc-mods/frameguard"><span>FrameGuard auf CurseForge</span></a></p><h3><span>Discord</span></h3><p><a href="https://discord.gg/hH7mPYR9vG"><span>FrameGuard Discord-Server</span></a></p></body></html><!--EndFragment-->
</body>
</html># FrameGuard Wiki

## Übersicht

**FrameGuard** ist eine konfigurierbare Performance-, Schutz-, Überwachungs- und Diagnose-Mod für Minecraft.

Die Mod ist für **Forge** und **NeoForge** erhältlich und kann auf Clients, dedizierten Servern sowie in Einzelspielerwelten verwendet werden. Sie kombiniert serverseitige Schutzsysteme mit clientseitigen Diagnose- und Anzeigehilfen.

FrameGuard richtet sich besonders an:

- Öffentliche und private Minecraft-Server
- Survival-, Citybuild-, OneBlock- und Farmserver
- Technische Server mit vielen Entities oder Farmen
- Große Modpacks
- Server mit hoher Item-, XP- oder TNT-Last
- Administratoren, die Performance-Probleme leichter erkennen möchten
- Spieler, die ausführlichere FPS-, Framezeit-, Ping-, TPS- und Systeminformationen benötigen

Alle wichtigen Bereiche können getrennt konfiguriert werden. Dadurch können Serverbetreiber nur die Funktionen aktivieren, die für ihren Server benötigt werden.

## Unterstützte Editionen

FrameGuard wird als getrennte Forge- und NeoForge-Datei veröffentlicht.

| Edition | Minecraft | Mindestversion des Modloaders | Java |
|---|---:|---:|---:|
| Forge | 1.20.1 | Forge 47.4.20 oder neuer | Java 17 |
| NeoForge | 1.21.1 | NeoForge 21.1.230 oder neuer | Java 21 |

Die Forge- und NeoForge-Dateien dürfen nicht miteinander verwechselt oder gleichzeitig installiert werden.

Achte beim Download auf:

- die richtige Minecraft-Version
- den richtigen Modloader
- die passende Java-Version
- die richtige FrameGuard-Datei

Eine Forge-Datei funktioniert nicht mit NeoForge. Eine NeoForge-Datei funktioniert nicht mit Forge.

Die interne Umsetzung kann sich wegen der unterschiedlichen Minecraft- und Modloader-APIs unterscheiden. Der in dieser Wiki beschriebene Funktionsumfang gilt grundsätzlich für beide Editionen.

## Installationsarten

FrameGuard kann abhängig vom gewünschten Funktionsumfang unterschiedlich installiert werden.

### Nur auf dem Server

Wird FrameGuard ausschließlich auf dem Server installiert, stehen die serverseitigen Funktionen zur Verfügung:

- Zusammenführen von XP-Orbs
- Zusammenführen von Boden-Items
- Boden-Item-Cleanup
- Entity-Cramming-Schutz
- TNT-Schutz
- Item-Ban-System
- Better-WorldGen-Diagnosen
- Serverseitige Performance-Profile
- TPS-Erfassung

Spieler benötigen FrameGuard nicht zwingend auf ihrem Client, um sich mit einem solchen Server zu verbinden.

### Nur auf dem Client

Wird FrameGuard ausschließlich auf dem Client installiert, stehen die clientseitigen Funktionen zur Verfügung:

- Performance-HUD
- FPS- und Framezeitmessung
- Ping-Anzeige
- Ressourcenüberwachung
- Entity Render Guard
- Konfigurationsoberfläche
- Manueller Log-Export
- Automatischer Diagnoseexport nach einem Absturz

Serverseitige Schutz- und Optimierungsfunktionen funktionieren nur, wenn FrameGuard auch auf dem Server installiert ist.

### Auf Client und Server

Wird FrameGuard auf beiden Seiten installiert, stehen alle Client- und Serverfunktionen zur Verfügung.

Zusätzlich kann das Client-HUD erkennen, ob FrameGuard auf dem verbundenen Server vorhanden ist. Der Server kann seine gemessenen TPS an den Client übertragen und im erweiterten HUD anzeigen.

Client und Server müssen jeweils die zu ihrer Minecraft-Version passende FrameGuard-Datei verwenden.

## Installation

### Clientinstallation

1. Installiere die passende Forge- oder NeoForge-Version.
2. Starte Minecraft mindestens einmal mit dem Modloader.
3. Öffne den Minecraft-Spielordner.
4. Lege die passende FrameGuard-`.jar` in den Ordner:

```text
mods
```

5. Starte Minecraft erneut.

### Serverinstallation

1. Stoppe den Server vollständig.
2. Prüfe die Minecraft-, Modloader- und Java-Version.
3. Lege die passende FrameGuard-`.jar` in den Ordner:

```text
mods
```

4. Starte den Server.
5. Prüfe anschließend die Konfigurationsdateien und das Server-Log.

## Konfigurationsdateien

FrameGuard legt seine Konfiguration in einem eigenen Unterordner ab:

```text
config/frameguard/frameguard-client.toml
config/frameguard/frameguard-server.toml
```

### Client-Konfiguration

Die Datei

```text
config/frameguard/frameguard-client.toml
```

enthält Einstellungen für:

- Performance-HUD
- HUD-Position und Darstellung
- Warnschwellen
- sichtbare HUD-Werte
- Ressourcenüberwachung
- Entity Render Guard
- Sitzungs-Resets
- Netzwerkanzeigen
- manuellen Log-Export
- automatischen Diagnoseexport

### Server-Konfiguration

Die Datei

```text
config/frameguard/frameguard-server.toml
```

enthält Einstellungen für:

- TPS-Synchronisierung
- Befehlsberechtigungen
- Performance-Profile
- Entity Cramming Guard
- XP-Orb-Zusammenführung
- Boden-Item-Zusammenführung
- Boden-Item-Cleanup
- TNT Guard
- Item-Ban-System
- Better-WorldGen-Diagnosen

Die Server-Konfiguration wird als allgemeine Server-Konfiguration geladen und befindet sich normalerweise nicht ausschließlich in einem einzelnen Weltordner.

### Konfigurationsänderungen

Bevor eine Konfigurationsdatei manuell bearbeitet wird:

1. Minecraft oder den Server vollständig stoppen.
2. Eine Sicherung der vorhandenen Config erstellen.
3. Nur die benötigten Werte verändern.
4. Datei speichern.
5. Minecraft oder den Server neu starten.
6. Das Log auf ungültige Werte oder Ladefehler prüfen.

Viele Einstellungen werden erst nach einem Neustart vollständig übernommen.

### Config nach einem Update

Alte Config-Dateien sollten nicht grundsätzlich gelöscht werden. Zuerst sollte geprüft werden, ob FrameGuard sie weiterhin korrekt lädt.

Falls die Config nach einem Update fehlerhaft, unvollständig oder falsch verschachtelt ist:

1. Client oder Server stoppen.
2. Vorhandene Config sichern.
3. Alte FrameGuard-Config aus dem aktiven Config-Ordner entfernen.
4. FrameGuard erneut starten.
5. Die neu erzeugte Config mit der Sicherung vergleichen.
6. Gewünschte Einstellungen manuell übertragen.

## Client-Funktionen

## Performance-HUD

Das FrameGuard-HUD zeigt Performance- und Verbindungsinformationen direkt im Spiel an.

Es besitzt drei Anzeigemodi:

- Normal
- Advanced
- Debug

Mit jedem Modus werden zusätzliche Informationen eingeblendet.

### Normal-Modus

Der Normal-Modus zeigt grundlegende Informationen wie:

- FrameGuard-Titel
- aktuelle FPS
- aktuelle Framezeit
- FrameGuard-Status des Servers
- Ping

Jeder Wert kann einzeln in der Client-Konfiguration ein- oder ausgeblendet werden.

### Advanced-Modus

Der Advanced-Modus ergänzt die normale Anzeige um ausführlichere Messwerte:

- Server-TPS
- durchschnittliche Framezeit
- 99. Perzentil der Framezeit
- höchste gemessene Framezeit
- 1% Low FPS

Diese Werte helfen dabei, kurze Ruckler zu erkennen, die an einer normalen FPS-Anzeige nicht immer sichtbar sind.

### Debug-Modus

Der Debug-Modus zeigt zusätzlich Ressourceninformationen an:

- RAM-Auslastung
- CPU-Auslastung
- GPU-Auslastung

Falls ein Wert nicht zuverlässig ermittelt werden kann, kann FrameGuard stattdessen `N/A` anzeigen. Dadurch sollen keine geschätzten oder irreführenden Werte als verlässliche Messung dargestellt werden.

### Bedeutung der HUD-Werte

#### FPS

FPS bedeutet „Frames per Second“ und zeigt, wie viele Bilder pro Sekunde dargestellt werden.

Eine hohe FPS-Zahl bedeutet nicht automatisch, dass das Spiel vollständig ruckelfrei läuft. Deshalb zeigt FrameGuard zusätzlich Framezeiten und statistische Werte an.

#### Framezeit

Die Framezeit zeigt, wie lange die Darstellung eines einzelnen Bildes benötigt.

Niedrigere Werte sind normalerweise besser. Einzelne hohe Framezeiten können als sichtbare Ruckler wahrgenommen werden.

#### Durchschnittliche Framezeit

Die durchschnittliche Framezeit zeigt den Mittelwert der aufgezeichneten Frames. Sie hilft dabei, die allgemeine Darstellungsleistung einzuschätzen.

#### P99

P99 zeigt einen hohen Perzentilwert der gemessenen Framezeiten. Dadurch werden seltene, aber störende langsame Frames sichtbarer als bei einem einfachen Durchschnitt.

#### Maximum

Der Maximalwert zeigt die höchste gemessene Framezeit der aktuellen Messsitzung.

#### 1% Low

Die 1% Low FPS geben einen Eindruck davon, wie flüssig die langsamsten Frames dargestellt werden. Ein großer Unterschied zwischen normalen FPS und 1% Low kann auf Mikroruckler hinweisen.

#### Ping

Der Ping zeigt die Verzögerung zwischen Client und Server in Millisekunden.

Ein hoher Ping weist auf eine langsame oder instabile Netzwerkverbindung hin und ist nicht automatisch ein Server-TPS-Problem.

#### TPS

TPS bedeutet „Ticks per Second“. Minecraft arbeitet normalerweise mit bis zu 20 TPS.

Die TPS-Anzeige benötigt FrameGuard auf dem Server und eine aktivierte TPS-Synchronisierung. Ist kein Wert verfügbar, kann das HUD `N/A` anzeigen.

## HUD-Warnfarben

FrameGuard kann Werte anhand konfigurierbarer Warnschwellen farblich darstellen.

Getrennte Schwellen sind vorhanden für:

- FPS
- Framezeit
- Ping
- TPS
- RAM-Auslastung
- CPU-Auslastung
- GPU-Auslastung
- Stutter-Werte

Dadurch kann jeder Spieler die Anzeige an sein System, seine Hardware und seine Erwartungen anpassen.

## HUD-Darstellung

Folgende Teile der Darstellung können konfiguriert werden:

- horizontale Position
- vertikale Position
- Zeilenabstand
- zusätzlicher Abstand für erweiterte Werte
- Textschatten
- Aktualisierungsintervall
- standardmäßig verwendeter HUD-Modus
- einzeln sichtbare Werte
- Verhalten bei nicht verfügbaren Werten

## HUD-Tasten

Die standardmäßigen Tasten sind:

| Taste | Funktion |
|---|---|
| `F9` | HUD ein- oder ausschalten |
| `F10` | Zwischen Normal, Advanced und Debug wechseln |
| `Alt + F9` | Gesammelte Performancewerte zurücksetzen |

Die Tasten können über die Minecraft-Steuerung geändert werden.

Beim Zurücksetzen werden die bisher gesammelten Statistiken der aktuellen Sitzung verworfen. Danach beginnt FrameGuard mit einer neuen Messung.

## Sitzungsverhalten

FrameGuard kann die Performancewerte bei bestimmten Ereignissen automatisch zurücksetzen:

- beim Betreten eines Servers oder einer Welt
- beim Verlassen eines Servers oder einer Welt
- beim Beginn einer neuen Sitzung
- beim Wechsel auf den normalen HUD-Modus nach einem Beitritt

Diese Einstellungen verhindern, dass alte Messwerte aus einer vorherigen Welt oder Serververbindung die neue Messung verfälschen.

## Entity Render Guard

Der Entity Render Guard schützt den Client vor starken FPS-Einbrüchen in Gebieten mit sehr vielen darstellbaren Entities.

Wenn die konfigurierte Gesamtgrenze überschritten wird, kann FrameGuard weiter entfernte lebende Entities von der Darstellung ausschließen.

Die Entities werden dabei nicht vom Server oder aus der Welt gelöscht. Es wird ausschließlich ihre clientseitige Darstellung begrenzt.

### Schutzregeln

Folgende Entities können von der Begrenzung ausgenommen werden:

- Spieler
- benannte Entities
- gezähmte Entities
- Enderdrachen
- Wither
- Entities innerhalb einer festgelegten Entfernung

Die Entfernung wird in Chunks eingestellt. Entities innerhalb dieses Bereichs bleiben sichtbar, selbst wenn die allgemeine Entity-Grenze überschritten wurde.

### Wichtige Hinweise

Der Entity Render Guard:

- löscht keine Entities
- verändert keine KI
- verändert keine Lebenspunkte
- verändert keine Serverdaten
- beeinflusst keine Entity auf anderen Clients
- betrifft ausschließlich die Darstellung auf dem eigenen Client

Er hilft vor allem in überfüllten Farmen, Spawngebieten, Mobansammlungen oder Modpacks mit sehr vielen dargestellten Kreaturen.

## Diagnose- und Log-Export

FrameGuard besitzt einen clientseitigen Befehl zum Erstellen eines Diagnosepakets:

```text
/frameguard exportlogs
```

Der Export wird im Hintergrund ausgeführt, damit der Client während der Erstellung nicht unnötig blockiert wird.

Die ZIP-Datei wird im Minecraft-Spielordner unter folgendem Pfad gespeichert:

```text
frameguard-exports
```

Abhängig von der Einstellung wird entweder nur die aktuellste ZIP behalten oder für jeden Export eine Datei mit Zeitstempel erzeugt.

Ein Diagnosepaket kann unter anderem enthalten:

- `latest.log`
- `debug.log`, falls vorhanden
- vorhandene komprimierte Logs
- aktuelle Crash-Reports
- FrameGuard-Client-Config
- FrameGuard-Server-Config
- Configs einer integrierten Einzelspielerwelt
- gefilterte wichtige Logzeilen
- Kontextzeilen vor und nach Treffern
- eine Zusammenfassung des Exports

### Filterung

FrameGuard sucht in den Logs nach wichtigen Hinweisen und kann bekannte, wenig hilfreiche Meldungen ignorieren.

Konfigurierbar sind:

- Anzahl der Kontextzeilen
- maximale Anzahl gefundener Stellen
- maximale Anzahl ausgegebener Zeilen
- zusätzliche Ignore-Muster
- ob nur die neueste ZIP behalten wird

Der Export verändert die ursprünglichen Log- und Config-Dateien nicht.

### Automatischer Export nach einem Absturz

Der automatische Diagnoseexport kann in der Client-Config ein- oder ausgeschaltet werden.

Bei einer unbehandelten Ausnahme versucht FrameGuard, einen Diagnoseexport zu erstellen. Falls ein unmittelbarer Export nicht abgeschlossen werden kann, kann ein Marker für den nächsten Start hinterlegt werden. Nach dem nächsten erfolgreichen Start versucht FrameGuard, den ausstehenden Export nachzuholen.

Ein automatischer Export kann nicht garantieren, jeden möglichen Absturz zu erfassen. Sehr frühe Startfehler, ein harter Prozessabbruch oder ein vollständiger Systemabsturz können verhindern, dass der Export noch ausgeführt wird.

## Server-Funktionen

## Globales Performance-System

Die serverseitigen Performancefunktionen besitzen einen globalen Hauptschalter.

Ist das Performance-System deaktiviert, werden die dazugehörigen Optimierer und Schutzsysteme nicht ausgeführt.

Zusätzlich sind Profile verfügbar:

- `off`
- `safe`
- `balanced`
- `aggressive`

Die Profile dienen als übergeordnete Abstimmung. Einzelne Bereiche besitzen weiterhin eigene Schalter, Intervalle und Grenzwerte.

Nicht jedes Profil verändert automatisch jede einzelne Einstellung. Für eine genaue Serverkonfiguration sind deshalb die Werte der einzelnen Systeme entscheidend.

## XP-Orb-Zusammenführung

FrameGuard kann nahe beieinanderliegende XP-Orbs zusammenführen.

Dabei wird die vorhandene Gesamtmenge an Erfahrung erhalten. Es werden keine zusätzlichen Erfahrungspunkte erzeugt und keine Erfahrungspunkte absichtlich entfernt.

Das Ziel ist, die Anzahl gleichzeitig aktiver XP-Orb-Entities zu reduzieren.

Konfigurierbar sind:

- Aktivierung
- Suchradius
- Scan-Intervall
- maximaler XP-Wert pro zusammengeführtem Orb
- maximale Anzahl bearbeiteter Orbs pro Scan
- maximale Anzahl Zusammenführungen pro Scan

FrameGuard verarbeitet nur gültige, aktive XP-Orbs. Das Zusammenführen findet serverseitig und dimensionsübergreifend statt.

### Auswirkungen auf Farmen

Die XP-Ausbeute einer Farm soll durch die Zusammenführung nicht verringert werden. FrameGuard verändert die vorhandene Erfahrung nicht, sondern fasst mehrere Orb-Entities zu weniger Entities zusammen.

Das kann besonders bei großen Mobfarmen helfen, bei denen sehr viele kleine XP-Orbs entstehen.

## Boden-Item-Zusammenführung

FrameGuard kann kompatible Item-Entities auf dem Boden über eine größere Entfernung zusammenführen.

Zusammengeführt werden nur Items, deren Itemtyp und zusätzliche Daten zusammenpassen. Unterschiedliche Items oder Items mit unterschiedlichen Daten werden nicht vermischt.

Konfigurierbar sind:

- Aktivierung
- Suchradius
- Scan-Intervall
- Multiplikator für Boden-Stacks
- absolute maximale Boden-Stackgröße
- maximale Zusammenführungen pro Scan
- maximale Item-Entities pro Scan
- Schutzzeit für von Spielern gedroppte Items

### Was wird nicht verändert?

Die Optimierung verändert nicht:

- die normale Inventar-Stackgröße
- die Stackgröße in Kisten
- die Stackgröße in Maschinen
- Rezepte
- Itemtypen
- zusätzliche Itemdaten

Die größere Stackmenge gilt nur für die zusammengeführte Item-Entity auf dem Boden.

## Schutz für von Spielern gedroppte Items

Wenn ein Spieler ein Item selbst aus dem Inventar wirft, kann FrameGuard dieses Item vorübergehend markieren.

Während der Schutzzeit wird es nicht von der FrameGuard-Boden-Item-Zusammenführung oder dem Cleanup verarbeitet.

Die Schutzzeit wird in Ticks eingestellt:

```text
20 Ticks = ungefähr 1 Sekunde
```

Der Schutz verhindert, dass gerade abgelegte oder versehentlich weggeworfene Gegenstände sofort durch einen automatischen Cleanup entfernt werden.

## Boden-Item-Cleanup

Der Cleanup überwacht die Anzahl nicht geschützter Item-Entities auf dem Server.

Wird das konfigurierte Limit überschritten, kann ein Countdown gestartet werden. Während des Countdowns prüft FrameGuard regelmäßig erneut, ob die Itemanzahl weiterhin über dem Limit liegt.

Fällt die Anzahl rechtzeitig wieder unter das Limit, wird der Cleanup abgebrochen.

### Konfigurierbare Bereiche

- Aktivierung
- maximales Limit ungeschützter Item-Entities
- Prüfintervall
- Dauer des Warn-Countdowns
- Aktivierung globaler Warnmeldungen
- Zeitpunkte einzelner Warnmeldungen
- maximale Anzahl entfernter Items pro Cleanup

Ein Entfernungsmaximum von `0` bedeutet, dass kein zusätzliches Entfernungslimit angewendet wird.

### Warnmeldungen

Administratoren können festlegen, zu welchen Zeitpunkten Warnungen erscheinen, beispielsweise:

```text
30, 15, 10, 5, 3, 2, 1
```

Dadurch haben Spieler Zeit, wichtige ungeschützte Items aufzuheben.

## Entity Cramming Guard

Der FrameGuard Entity Cramming Guard überwacht ausgewählte nicht lebende Entities, die sich auf derselben Blockposition sammeln.

Spieler und normale lebende Kreaturen werden von diesem zusätzlichen FrameGuard-Guard nicht gelöscht. Erfahrungskugeln werden ebenfalls nicht durch diesen Bereich verarbeitet.

Je nach Konfiguration können unter anderem berücksichtigt oder ignoriert werden:

- Rüstungsständer
- Boden-Items
- gezündetes TNT
- ausdrücklich ausgeschlossene Entity-IDs
- andere nicht lebende Entities

### Grenzwert

Der Grenzwert kann direkt in FrameGuard eingestellt werden.

Ein Wert von `0` bedeutet, dass FrameGuard versucht, die Vanilla-Regel

```text
maxEntityCramming
```

zu verwenden.

Ist auch die Vanilla-Regel auf `0` gestellt, findet durch diesen Guard keine Begrenzung statt.

### Vorsicht

Wenn das Löschen überschüssiger Entities aktiviert ist, werden Entities oberhalb des Limits tatsächlich aus der Welt entfernt.

Für technische Konstruktionen, Mod-Entities, Fahrzeuge oder andere wichtige nicht lebende Entities sollten zuerst sichere Grenzwerte und gegebenenfalls Ausnahmen eingerichtet werden.

## TNT Guard

Der TNT Guard soll starke Lag-Spitzen durch zu viel gleichzeitig aktives TNT begrenzen.

Er kann abhängig von Profil, Server-TPS und Konfiguration verhindern, dass weiteres TNT aktiviert bleibt, wenn der Server bereits stark belastet ist.

Mögliche Schutzentscheidungen basieren auf:

- Aktivierung des TNT Guards
- ausgewähltem TNT-Profil
- aktueller Server-TPS
- konfiguriertem TPS-Grenzwert
- maximal erlaubter aktiver TNT-Menge
- Verhalten für blockiertes TNT
- Fallback-Verhalten bei bereits erzeugtem gezündetem TNT

### TNT-Profile

Für den TNT Guard können Profile wie diese verwendet werden:

- `minimal`
- `standard`
- `aggressive`

Das Profil bestimmt, wie stark der Guard eingreift. Die konkrete interne Verarbeitung ist an die jeweilige Forge- beziehungsweise NeoForge-Umgebung angepasst.

### Verhalten bei blockiertem TNT

Abhängig von Edition und Konfiguration kann FrameGuard versuchen, eine problematische TNT-Aktivierung zu verhindern oder den TNT-Block zu erhalten.

Falls ein bereits erzeugtes Primed-TNT nicht sicher erhalten werden kann, steht ein konfigurierbares Fallback-Verhalten zur Verfügung.

### Wichtige Abgrenzung

Der TNT Guard ist kein vollständiges TNT-Verbot.

Er soll kontrollieren, wann neue oder zusätzliche TNT-Aktivität für den Server zu belastend wird. Dadurch kann sich das Verhalten sehr großer TNT-Ketten gegenüber Vanilla verändern.

Vor dem Einsatz auf einem öffentlichen Server sollten TNT-Farmen, Redstone-Konstruktionen und größere Kettenreaktionen in einer Testwelt geprüft werden.

## Item-Ban-System

Das Item-Ban-System ermöglicht es Administratoren, bestimmte Item-IDs serverweit zu verbieten.

Beispiele für Item-IDs:

```text
minecraft:bedrock
minecraft:command_block
beispielmod:problematisches_item
```

Je nach Konfiguration kann FrameGuard gebannte Items entfernen aus:

- Spielerinventaren
- Ausrüstungsslots, soweit sie Teil des Spielerinventars sind
- Enderkisten
- aktuell geöffneten Container-Menüs
- dem vom Mauszeiger getragenen Menü-Stack
- gedroppten Item-Entities

Zusätzlich kann FrameGuard:

- das Aufheben gebannter Items verhindern
- die Benutzung gebannter Items verhindern
- Interaktionen mit gebannten Items abbrechen
- Spieler über entfernte Items informieren
- online vorhandene gebannte Items direkt nach dem Bann bereinigen

Benachrichtigungen besitzen eine kurze Abklingzeit, damit Spieler nicht mit identischen Meldungen überflutet werden.

### Anwendungsfälle

Das Item-Ban-System eignet sich beispielsweise für:

- fehlerhafte Mod-Items
- Items mit bekannten Exploits
- unerwünschte Creative- oder Admin-Items
- Items, die nicht zum Serverkonzept passen
- Items, die in einer bestimmten Modpack-Konfiguration Probleme verursachen

Das System ersetzt keine Berechtigungs-Mod und keine allgemeine Block- oder Rezeptverwaltung. Es arbeitet anhand konkreter Item-IDs.

## Better-WorldGen-Diagnosen

Die Better-WorldGen-Diagnosen helfen Serveradministratoren dabei, auffällige Chunk-Aktivität und hohe Server- beziehungsweise Weltlast zu erkennen.

Die aktive Diagnose kann unter anderem überwachen:

- Chunk-Ladevorgänge pro Sekunde
- Chunk-Entladevorgänge pro Sekunde
- kombinierte Chunk-Aktivität pro Sekunde
- besonders betroffene Dimensionen
- durchschnittliche Tickdauer innerhalb eines Messfensters
- hohe Server- oder Weltlast

Wird ein konfigurierter Grenzwert überschritten, schreibt FrameGuard eine Warnung in das Server-Log.

Optional können Warnungen zusätzlich an online befindliche Serveroperatoren gesendet werden.

### Was die Diagnose nicht macht

Die aktive Better-WorldGen-Diagnose:

- löscht keine Chunks
- regeneriert keine Chunks
- verändert kein Terrain
- ersetzt keine Dimension
- verschiebt keine Strukturen
- blockiert keine Strukturentstehung
- verändert keine Biome
- verändert keine Seeds

Sie dient der Überwachung und Ursachenanalyse.

### Hohe Chunk-Aktivität

Eine Warnung wegen hoher Chunk-Aktivität bedeutet nicht automatisch, dass FrameGuard oder der Server fehlerhaft arbeitet.

Mögliche Ursachen sind:

- Spieler erkunden neue Weltbereiche
- schnelle Reisen mit Elytren
- Teleports
- Chunkloader
- Karten- oder Pregeneration-Tools
- neue Dimensionen
- Mod-Strukturen
- Maschinen, die Chunks aktiv halten
- Serverstart oder Weltladephase

Die Warnung zeigt, dass in kurzer Zeit ungewöhnlich viele Chunk-Lade- und Entladevorgänge gemessen wurden.

### Hohe Server- oder Weltlast

FrameGuard kann die durchschnittliche Tickdauer in einem Messfenster beobachten.

Eine hohe durchschnittliche Tickdauer kann viele Ursachen haben:

- große Entitymengen
- aufwendige Weltgenerierung
- Chunkloader
- Maschinen oder Kabelnetzwerke
- große Farmen
- andere Mods
- langsame Datenträger
- zu wenig CPU-Leistung
- Garbage-Collection
- zu hohe Sicht- oder Simulationsweite

Die Meldung ist ein Diagnosehinweis und kein eindeutiger Beweis für eine einzelne Ursache.

## TPS-Synchronisierung

Wenn FrameGuard auf dem Server installiert ist, kann der Server regelmäßig seinen berechneten TPS-Wert an Clients mit FrameGuard senden.

Konfigurierbar sind:

- Aktivierung der TPS-Synchronisierung
- Übertragungsintervall in Ticks

Ist FrameGuard nicht auf dem Server vorhanden oder die Synchronisierung deaktiviert, kann der Client keinen FrameGuard-TPS-Wert empfangen. Das HUD kann in diesem Fall `N/A` anzeigen.

## Befehle

## Clientbefehl

### Logs exportieren

```text
/frameguard exportlogs
```

Erstellt ein Diagnosepaket im Ordner:

```text
frameguard-exports
```

Dieser Befehl wird clientseitig ausgeführt.

## Serverbefehle

### Item in der Hand bannen

```text
/frameguard item ban
```

Der ausführende Administrator muss das gewünschte Item in der Hand halten.

Nach einem erfolgreichen Bann wird die Item-ID gespeichert. Bereits vorhandene Exemplare können unmittelbar aus Online-Spielerinventaren und der Welt entfernt werden.

### Bannliste anzeigen

```text
/frameguard item banlist
```

Alternativ:

```text
/frameguard item list
```

Beide Befehle zeigen die aktuelle Liste gebannter Item-IDs an.

### Item entbannen

```text
/frameguard item unban <item_id>
```

Beispiel:

```text
/frameguard item unban minecraft:bedrock
```

Das Entfernen aus der Bannliste gibt bereits gelöschte Items nicht zurück. Es erlaubt lediglich, dass das Item zukünftig wieder vorhanden sein kann.

### Better-WorldGen-Status anzeigen

```text
/frameguard betterworldgen status
```

Der Befehl zeigt den aktuellen Konfigurationsstatus des Better-WorldGen-Bereichs und seiner Diagnoseeinstellungen an.

## Befehlsberechtigungen

Die benötigte Berechtigungsstufe kann in der Server-Config eingestellt werden.

Der zulässige Bereich entspricht den Minecraft-Berechtigungsstufen von `0` bis `4`. Der Standardwert ist `3`.

Für öffentliche Server sollte diese Einstellung nicht unnötig niedrig gesetzt werden, da Item-Ban-Befehle vorhandene Items serverweit entfernen können.

## Wichtige Config-Bereiche

### Client

Aktiv verwendete Client-Bereiche umfassen unter anderem:

```toml
[hud_thresholds]
[hud_state]
[hud]
[performance.client]
[performance.client.entity_render_guard]
[debug_hud]
[hud_visible]
[network_thresholds]
[session]
[network]
[crash_export]
[log_export]
```

### Server

Aktiv verwendete Server-Bereiche umfassen unter anderem:

```toml
[tps_sync]
[commands]
[performance]
[performance.server.entity_cramming_guard]
[performance.server.xp_orb_merge]
[performance.server.ground_item_merge]
[performance.server.ground_item_cleanup]
[performance.server.tnt_guard]
[item_ban]
[better_worldgen]
[better_worldgen.diagnostics]
```

Nicht jeder intern vorhandene Config-Schlüssel stellt automatisch eine eigenständige aktive Funktion dar. Diese Wiki dokumentiert nur Systeme, deren Verhalten im aktuellen Forge- und NeoForge-Projekt tatsächlich angebunden ist.

## Empfohlene Servereinrichtung

Für einen neuen Server empfiehlt sich folgende Reihenfolge:

1. FrameGuard installieren.
2. Server einmal vollständig starten.
3. Server wieder stoppen.
4. Erzeugte Config-Dateien sichern.
5. Server-Config prüfen.
6. Nicht benötigte Systeme deaktivieren.
7. Grenzwerte zunächst vorsichtig einstellen.
8. Server starten.
9. Log und TPS beobachten.
10. Werte schrittweise unter realer Last anpassen.

Ändere nicht viele aggressive Einstellungen gleichzeitig. Andernfalls ist später schwer festzustellen, welche Änderung ein unerwartetes Verhalten verursacht.

## Empfohlene Tests

Vor dem Einsatz auf einem öffentlichen Server sollten mindestens folgende Bereiche getestet werden:

- große XP-Farm
- große Menge gedroppter Items
- Spieler-Drop-Schutz
- Cleanup-Countdown
- TNT-Kettenreaktion
- TNT bei niedriger TPS
- technische Konstruktionen mit vielen nicht lebenden Entities
- gebannte Items in Inventaren
- gebannte Items in Enderkisten
- gebannte Items in geöffneten Containern
- gebannte Boden-Items
- neue Chunks und Dimensionswechsel
- Client-HUD in allen drei Modi
- Entity Render Guard in einer großen Entityansammlung
- manueller Log-Export

Tests sollten in einer separaten Testwelt oder mit einem aktuellen Welt-Backup durchgeführt werden.

## Kompatibilität

FrameGuard ist darauf ausgelegt, möglichst unabhängig von anderen Mods zu arbeiten. Konflikte sind trotzdem möglich, wenn mehrere Mods dieselben Spielbereiche beeinflussen.

Besonders relevant sind andere Mods mit Funktionen für:

- Item-Entity-Zusammenführung
- Item-Cleanup
- XP-Orb-Zusammenführung
- Entity-Limits
- Entity-Rendering
- TNT-Verhalten
- Inventar- oder Item-Bans
- Netzwerk-HUDs
- Server-TPS-Messung
- Chunk-Diagnosen

Wenn ein Konflikt vermutet wird, sollte zunächst nur der betroffene FrameGuard-Bereich deaktiviert werden. Danach kann geprüft werden, ob das Problem weiterhin auftritt.

## Fehlerbehebung

### Minecraft startet nicht

Prüfe:

- Ist die Minecraft-Version richtig?
- Wird der richtige Modloader verwendet?
- Ist die richtige FrameGuard-Datei installiert?
- Wird die benötigte Java-Version verwendet?
- Wurde versehentlich die Forge-Datei in NeoForge installiert?
- Wurde versehentlich die NeoForge-Datei in Forge installiert?
- Befinden sich mehrere FrameGuard-Versionen gleichzeitig im `mods`-Ordner?
- Enthält das Log einen Hinweis auf eine fehlende Abhängigkeit?

### Das HUD erscheint nicht

Prüfe:

- Ist FrameGuard auf dem Client installiert?
- Ist das HUD in der Client-Config aktiviert?
- Wurde das HUD mit `F9` ausgeschaltet?
- Ist eine andere Taste für FrameGuard eingestellt?
- Verdeckt ein anderes HUD die FrameGuard-Anzeige?
- Liegt die konfigurierte Position außerhalb des sichtbaren Bereichs?

### TPS zeigt N/A

Mögliche Ursachen:

- FrameGuard ist nicht auf dem Server installiert.
- TPS-Synchronisierung ist serverseitig deaktiviert.
- Der Client hat den FrameGuard-Serverstatus noch nicht empfangen.
- Client und Server verwenden nicht zueinander passende Ausgaben.
- Die Netzwerkverbindung wurde unterbrochen.

### CPU, RAM oder GPU zeigen N/A

Nicht jeder Wert kann auf jedem Betriebssystem, jeder Java-Umgebung oder jeder Hardware zuverlässig gelesen werden.

Prüfe:

- Ist Ressourcenüberwachung aktiviert?
- Ist der einzelne Wert in der Config sichtbar geschaltet?
- Ist `show_unavailable_as_na` aktiviert?
- Ist der jeweilige System-Fallback erlaubt?

`N/A` bedeutet, dass FrameGuard keinen ausreichend zuverlässigen Wert erhalten hat.

### Config sieht falsch aus

1. Client oder Server stoppen.
2. Betroffene Config sichern.
3. Config aus dem aktiven Ordner entfernen.
4. FrameGuard erneut starten.
5. Neu erzeugte Datei prüfen.
6. Benötigte Werte vorsichtig übertragen.

### Server laggt weiterhin

FrameGuard kann bestimmte Lag-Quellen reduzieren und Diagnosehinweise liefern. Die Mod ersetzt keine vollständige Serveranalyse.

Prüfe zusätzlich:

- Entityanzahl
- Hopper und Redstone
- Maschinen und Kabelnetzwerke
- Chunkloader
- Sichtweite
- Simulationsweite
- Weltgenerierung
- große Farmen
- Datenträgergeschwindigkeit
- verfügbare CPU-Leistung
- verfügbare RAM-Menge
- Java-Startparameter
- andere Mods und Plugins

### Items verschwinden unerwartet

Prüfe:

- `item_ban.banned_items`
- Item-Ban-Befehle
- Boden-Item-Cleanup
- Schutzzeit für Spieler-Drops
- maximale Anzahl ungeschützter Boden-Items
- Entity-Cramming-Ausnahmen
- andere Cleanup- oder Anti-Lag-Mods

### TNT verhält sich anders als in Vanilla

Prüfe:

- ob der TNT Guard aktiviert ist
- welches TNT-Profil verwendet wird
- den TPS-Grenzwert
- die maximale aktive TNT-Menge
- das Verhalten für blockiertes TNT
- das Fallback für bereits erzeugtes Primed-TNT
- die aktuelle Server-TPS

## Update-Anleitung

Beim Aktualisieren von FrameGuard:

1. Changelog der neuen Ausgabe lesen.
2. Server oder Client vollständig stoppen.
3. Welt und Config-Dateien sichern.
4. Alte FrameGuard-`.jar` aus dem aktiven `mods`-Ordner entfernen.
5. Neue passende `.jar` einfügen.
6. Prüfen, dass nur eine FrameGuard-Datei installiert ist.
7. Server oder Client starten.
8. Config und Log prüfen.
9. Alle wichtigen Schutzfunktionen testen.

Forge und NeoForge müssen getrennt aktualisiert werden. Verwende niemals eine Datei für den falschen Modloader.

## Hinweise für Modpacks

FrameGuard kann in kostenlosen Modpacks verwendet werden, wenn die unveränderte FrameGuard-`.jar` verwendet und die Lizenz eingehalten wird.

Modpack-Ersteller sollten:

- die richtige Edition verwenden
- Client- und Server-Config getrennt prüfen
- Cleanup-Werte nicht unnötig aggressiv setzen
- Item-Bans dokumentieren
- TNT-Schutz mit technischen Mods testen
- Entity-Ausnahmen für wichtige Mod-Entities einrichten
- Konfigurationen vor der Veröffentlichung testen
- bei Updates das Changelog prüfen

Eigene FrameGuard-Konfigurationsdateien dürfen für ein Modpack angepasst und verteilt werden.

## Datenschutz und lokale Diagnoseinformationen

FrameGuard exportiert Diagnoseinformationen in lokale ZIP-Dateien im Minecraft-Spielordner.

Vor dem Weitergeben eines Diagnosepakets sollte geprüft werden, ob Logs persönliche oder serverspezifische Informationen enthalten, beispielsweise:

- Spielernamen
- Serveradressen
- lokale Dateipfade
- installierte Mods
- Mod- und Serverkonfigurationen
- Chat- oder Konsolenausgaben
- Systeminformationen

FrameGuard lädt Diagnosepakete nicht automatisch zu einem externen Dienst hoch.

## Lizenz

FrameGuard wird unter **All Rights Reserved** veröffentlicht.

Erlaubt sind:

- kostenlose Nutzung auf privaten Servern
- kostenlose Nutzung auf öffentlichen Servern
- Einbindung der unveränderten FrameGuard-`.jar` in kostenlose Modpacks
- Weitergabe angepasster FrameGuard-Config-Dateien
- freiwillige Spenden für Server oder Modpacks

Nicht erlaubt sind:

- Verkauf von FrameGuard
- Verkauf veränderter FrameGuard-Versionen
- Weitergabe veränderter FrameGuard-`.jar`-Dateien
- Veröffentlichung oder Weitergabe des Quellcodes
- Veröffentlichung veränderten Quellcodes
- Ausgabe von FrameGuard als eigenes Werk

Ein Modpack darf nicht verkauft werden, wenn darin FrameGuard enthalten ist. Freiwillige Spenden sind erlaubt, solange sie nicht erforderlich sind, um das Modpack herunterzuladen oder auf FrameGuard zuzugreifen.

## Zusammenfassung

FrameGuard kombiniert serverseitige Schutzsysteme mit clientseitigen Performance- und Diagnosewerkzeugen.

Zu den wichtigsten Funktionen gehören:

- XP-Orb-Zusammenführung
- Boden-Item-Zusammenführung
- Boden-Item-Cleanup mit Warnungen
- Schutz kürzlich gedroppter Spieler-Items
- Entity Cramming Guard
- TPS-abhängiger TNT-Schutz
- serverweites Item-Ban-System
- Chunk-Aktivitäts- und Serverlastdiagnosen
- TPS-Synchronisierung
- Performance-HUD mit mehreren Modi
- FPS-, Framezeit-, Ping- und TPS-Anzeige
- RAM-, CPU- und GPU-Anzeige
- clientseitiger Entity Render Guard
- manueller Log-Export
- optionaler automatischer Diagnoseexport

FrameGuard kann dabei helfen, typische Performance-Probleme zu reduzieren und auffällige Server- oder Clientzustände sichtbar zu machen. Die Mod ersetzt jedoch keine vollständige Ursachenanalyse und sollte auf größeren Servern sorgfältig konfiguriert und getestet werden.

Links

CurseForge Projektseite:

[https://www.curseforge.com/minecraft/mc-mods/frameguard](https://www.curseforge.com/minecraft/mc-mods/frameguard?utm_source=chatgpt.com)

Discord Server:

https://discord.gg/hH7mPYR9vG