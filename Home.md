<html>
<body>
<!--StartFragment--><div class="qMYqUG_convSearchResultHighlightRoot"><div class="" data-turn-id-container="54a4640a-86ef-4cf8-acb2-a93b73dbec7f" data-is-intersecting="true"><section class="text-token-text-primary w-full focus:outline-none has-data-writing-block:pointer-events-none [&amp;:has([data-writing-block])&gt;*]:pointer-events-auto R6Vx5W_threadScrollVars scroll-mb-[calc(var(--scroll-root-safe-area-inset-bottom,0px)+var(--thread-response-height))] scroll-mt-[calc(var(--header-height)+min(200px,max(70px,20svh)))]" dir="auto" data-turn-id="54a4640a-86ef-4cf8-acb2-a93b73dbec7f" data-turn-id-container="54a4640a-86ef-4cf8-acb2-a93b73dbec7f" data-testid="conversation-turn-172" data-scroll-anchor="false" data-turn="assistant"><div class="text-base my-auto mx-auto pb-10 [--thread-content-margin:var(--thread-content-margin-xs,calc(var(--spacing)*4))] @w-sm/main:[--thread-content-margin:var(--thread-content-margin-sm,calc(var(--spacing)*6))] @w-lg/main:[--thread-content-margin:var(--thread-content-margin-lg,calc(var(--spacing)*16))] px-(--thread-content-margin)"><div class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col agent-turn"><div class="flex max-w-full flex-col gap-4 grow"><div data-message-author-role="assistant" data-message-id="a44745c0-7890-496e-9bb4-449511c195c9" data-turn-start-message="true" dir="auto" tabindex="0" data-message-model-slug="gpt-5-5-thinking" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal outline-none keyboard-focused:focus-ring [.text-message+&amp;]:mt-1"><div class="flex w-full flex-col gap-1 empty:hidden"><div class="markdown prose dark:prose-invert wrap-break-word w-full dark markdown-new-styling"><h1 data-section-id="qjcewy" data-start="132" data-end="149">FrameGuard Wiki</h1>
<h2 data-section-id="s3h1wj" data-start="151" data-end="163">Überblick</h2>
<p data-start="165" data-end="246">FrameGuard ist eine Performance-, Diagnose- und Server-Utility-Mod für Minecraft.</p>
<p data-start="248" data-end="507">Die Mod bietet ein Ingame-Performance-HUD, Diagnosewerte, Log-Export-Funktionen, Crash-Export-Unterstützung und serverseitige Performance-Guards gegen typische Lag-Quellen wie TNT-Ketten, Entity-Spam, zu viele XP-Orbs und zu viele herumliegende Item-Entities.</p>
<p data-start="509" data-end="862">Ab Version <strong data-start="520" data-end="529">0.1.5</strong> wurde FrameGuard deutlich erweitert. Neben dem normalen HUD gibt es jetzt mehrere HUD-Modi, einen Debug-Modus mit Ressourcenwerten, verbessertes XP-Orb-Merging, erweitertes Item-Merging am Boden, Item-Cleanup mit Chat-Warnung und einen überarbeiteten FPS-Limiter, der die sichtbare Minecraft-FPS-Einstellung nicht mehr überschreibt.</p>
<p data-start="864" data-end="1048">FrameGuard ist aktuell für <strong data-start="891" data-end="907">Forge 1.20.1</strong> und <strong data-start="912" data-end="931">NeoForge 1.21.1</strong> verfügbar. Beide Versionen sind separate Builds und müssen passend zum verwendeten Modloader heruntergeladen werden.</p>
<p data-start="1050" data-end="1286">FrameGuard wird aktuell alleine entwickelt. Deshalb können Fehler, Bugs oder unerwartete Probleme in einzelnen Versionen auftreten. Wenn dir ein Fehler auffällt, melde ihn bitte als Kommentar auf CurseForge oder über den Discord-Server.</p>
<hr data-start="1288" data-end="1291">
<h1 data-section-id="6ruf0r" data-start="1293" data-end="1317">Unterstützte Versionen</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
FrameGuard-Version | Minecraft-Version | Modloader | Java-Version | Status
-- | -- | -- | -- | --
FrameGuard 0.1.5 (Forge) | 1.20.1 | Forge | Java 17 | Verfügbar
FrameGuard 0.1.5 (NeoForge) | 1.21.1 | NeoForge | Java 21 | Verfügbar

</div></div>
<hr data-start="10990" data-end="10993">
<h1 data-section-id="c4h50r" data-start="10995" data-end="11023">Client Entity Render Guard</h1>
<p data-start="11025" data-end="11122">Der Client Entity Render Guard reduziert Rendering-Last, wenn sehr viele Entities vorhanden sind.</p>
<p data-start="11124" data-end="11366">Wenn die Anzahl der Entities über dem eingestellten Limit liegt, kann FrameGuard entfernte Living-Entities ausblenden. Diese Entities werden dabei nicht gelöscht und auch nicht vom Server entfernt. Sie werden nur clientseitig nicht gerendert.</p>
<p data-start="11368" data-end="11416">Standardmäßig werden Spieler nicht ausgeblendet.</p>
<p data-start="11418" data-end="11453">Zusätzlich können geschützt werden:</p>
<ul data-start="11455" data-end="11510">
<li data-section-id="gfh8b0" data-start="11455" data-end="11474">
benannte Entities
</li>
<li data-section-id="77gpn9" data-start="11475" data-end="11490">
Boss-Entities
</li>
<li data-section-id="t58sgt" data-start="11491" data-end="11510">
gezähmte Entities
</li>
</ul>
<p data-start="11512" data-end="11595">Entities innerhalb der eingestellten Chunk-Distanz um den Spieler bleiben sichtbar.</p>
<p data-start="11597" data-end="11671">Diese Funktion ist clientseitig und wird über die Client-Config gesteuert.</p>
<hr data-start="11673" data-end="11676">
<h1 data-section-id="26mu7h" data-start="11678" data-end="11708">Server Entity Cramming Guard</h1>
<p data-start="11710" data-end="11808">Der Server Entity Cramming Guard erweitert den Schutz gegen Entity-Spam auf nichtlebende Entities.</p>
<p data-start="11810" data-end="11975">Vanilla Entity Cramming betrifft nicht alle problematischen Entity-Arten gleich stark. FrameGuard kann deshalb zusätzliche nichtlebende Entities pro Block begrenzen.</p>
<p data-start="11977" data-end="12022">Betroffene Entities können zum Beispiel sein:</p>
<ul data-start="12024" data-end="12085">
<li data-section-id="16xvymz" data-start="12024" data-end="12031">
Boote
</li>
<li data-section-id="16r6che" data-start="12032" data-end="12039">
Loren
</li>
<li data-section-id="1dyp0dw" data-start="12040" data-end="12054">
Armor Stands
</li>
<li data-section-id="16n9qd1" data-start="12055" data-end="12085">
andere nichtlebende Entities
</li>
</ul>
<p data-start="12087" data-end="12134">Gedroppte Items werden standardmäßig ignoriert.</p>
<p data-start="12136" data-end="12228">TNT wird vom Entity Cramming Guard ignoriert, weil TNT vom TNT Guard separat behandelt wird.</p>
<p data-start="12230" data-end="12246">Die Einstellung:</p>
<pre class="overflow-visible! px-0!" data-start="12248" data-end="12283"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>max_entity_cramming = 0</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="12285" data-end="12358">bedeutet, dass FrameGuard die Vanilla-Gamerule <code data-start="12332" data-end="12351">maxEntityCramming</code> nutzt.</p>
<p data-start="12360" data-end="12459">Wenn die Vanilla-Gamerule <code data-start="12386" data-end="12405">maxEntityCramming</code> ebenfalls <code data-start="12416" data-end="12419">0</code> ist, ist der Entity Cramming Guard aus.</p>
<p data-start="12461" data-end="12551">Über <code data-start="12466" data-end="12488">ignored_entity_types</code> können bestimmte Entity-Typen vom Guard ausgeschlossen werden.</p>
<hr data-start="12553" data-end="12556">
<h1 data-section-id="fswur0" data-start="12558" data-end="12574">XP-Orb-Merging</h1>
<p data-start="12576" data-end="12640">Ab Version 0.1.5 kann FrameGuard XP-Orbs stärker zusammenführen.</p>
<p data-start="12642" data-end="12650">Wichtig:</p>
<p data-start="12652" data-end="12739">FrameGuard verändert nicht, wie viel XP Mobs, Blöcke, Farmen oder andere Mods erzeugen.</p>
<p data-start="12741" data-end="12895">Stattdessen werden bereits vorhandene XP-Orbs in einem größeren Radius zusammengeführt. Dadurch kann die Anzahl der XP-Entities deutlich reduziert werden.</p>
<p data-start="12897" data-end="12929">Das ist besonders hilfreich bei:</p>
<ul data-start="12931" data-end="13015">
<li data-section-id="qgp48m" data-start="12931" data-end="12943">
Mob-Farmen
</li>
<li data-section-id="6ftqce" data-start="12944" data-end="12955">
XP-Farmen
</li>
<li data-section-id="zwj9tc" data-start="12956" data-end="12968">
Mod-Farmen
</li>
<li data-section-id="1li05g9" data-start="12969" data-end="12986">
großen XP-Drops
</li>
<li data-section-id="15yv8o7" data-start="12987" data-end="13015">
Servern mit vielen XP-Orbs
</li>
</ul>
<p data-start="13017" data-end="13046">Wichtige Server-Config-Werte:</p>
<pre class="overflow-visible! px-0!" data-start="13048" data-end="13224"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[performance.server.xp_orb_merge]</span><br><span>enabled = true</span><br><span>radius = 6.0</span><br><span>scan_interval_ticks = 20</span><br><span>max_value_per_orb = 32767</span><br><span>max_merges_per_scan = 1000</span><br><span>max_orbs_per_scan = 5000</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="13226" data-end="13404"><code data-start="13226" data-end="13245">max_value_per_orb</code> ist bewusst begrenzt. FrameGuard verwendet kein echtes unendliches XP-Limit, weil extrem hohe Werte zu Kompatibilitäts- oder Speicherproblemen führen könnten.</p>
<hr data-start="13406" data-end="13409">
<h1 data-section-id="149wy4r" data-start="13411" data-end="13432">Ground Item Merging</h1>
<p data-start="13434" data-end="13523">Ab Version 0.1.5 kann FrameGuard gedroppte Items in einem größeren Radius zusammenführen.</p>
<p data-start="13525" data-end="13588">Diese Funktion betrifft nur Item-Entities, die am Boden liegen.</p>
<p data-start="13590" data-end="13613">Nicht verändert werden:</p>
<ul data-start="13615" data-end="13686">
<li data-section-id="1wn6dft" data-start="13615" data-end="13634">
Spieler-Inventare
</li>
<li data-section-id="1pxkr1i" data-start="13635" data-end="13643">
Kisten
</li>
<li data-section-id="lm1fwv" data-start="13644" data-end="13655">
Container
</li>
<li data-section-id="13jbwue" data-start="13656" data-end="13686">
normale Inventar-Stacklimits
</li>
</ul>
<p data-start="13688" data-end="13805">Standardmäßig können Item-Stacks am Boden ungefähr bis zum Dreifachen der normalen Stackgröße zusammengeführt werden.</p>
<p data-start="13807" data-end="13816">Beispiel:</p>
<ul data-start="13818" data-end="13870">
<li data-section-id="dfyo4u" data-start="13818" data-end="13843">
normales Stacklimit: 64
</li>
<li data-section-id="uyc2x5" data-start="13844" data-end="13870">
Standard-Bodenlimit: 192
</li>
</ul>
<p data-start="13872" data-end="14007">Items, die kürzlich von Spielern gedroppt wurden, werden geschützt und für eine einstellbare Zeit nicht von FrameGuard zusammengeführt.</p>
<p data-start="14009" data-end="14038">Wichtige Server-Config-Werte:</p>
<pre class="overflow-visible! px-0!" data-start="14040" data-end="14276"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[performance.server.ground_item_merge]</span><br><span>enabled = true</span><br><span>radius = 5.0</span><br><span>scan_interval_ticks = 20</span><br><span>stack_multiplier = 3</span><br><span>max_stack_size = 192</span><br><span>max_merges_per_scan = 1000</span><br><span>max_items_per_scan = 5000</span><br><span>player_dropped_protection_ticks = 200</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="14278" data-end="14350"><code data-start="14278" data-end="14317">player_dropped_protection_ticks = 200</code> entspricht ungefähr 10 Sekunden.</p>
<hr data-start="14352" data-end="14355">
<h1 data-section-id="pbxabv" data-start="14357" data-end="14388">Item-Cleanup mit Chat-Warnung</h1>
<p data-start="14390" data-end="14480">Ab Version 0.1.5 enthält FrameGuard ein optionales Cleanup-System für herumliegende Items.</p>
<p data-start="14482" data-end="14657">Wenn zu viele nicht geschützte Item-Entities am Boden liegen, startet FrameGuard zuerst eine Warnphase im Chat. Danach werden die betroffenen nicht geschützten Items entfernt.</p>
<p data-start="14659" data-end="14739">Kürzlich von Spielern gedroppte Items bleiben während ihrer Schutzzeit erhalten.</p>
<p data-start="14741" data-end="14761">Standard-Warnpunkte:</p>
<ul data-start="14763" data-end="14855">
<li data-section-id="14gg7sy" data-start="14763" data-end="14776">
30 Sekunden
</li>
<li data-section-id="7vzv51" data-start="14777" data-end="14790">
15 Sekunden
</li>
<li data-section-id="xuqykg" data-start="14791" data-end="14804">
10 Sekunden
</li>
<li data-section-id="1pj11xw" data-start="14805" data-end="14817">
5 Sekunden
</li>
<li data-section-id="976n9u" data-start="14818" data-end="14830">
3 Sekunden
</li>
<li data-section-id="scyib" data-start="14831" data-end="14843">
2 Sekunden
</li>
<li data-section-id="2lhkji" data-start="14844" data-end="14855">
1 Sekunde
</li>
</ul>
<p data-start="14857" data-end="14886">Beispielhafte Chat-Meldungen:</p>
<pre class="overflow-visible! px-0!" data-start="14888" data-end="15368"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>FrameGuard: Zu viele herumliegende Items erkannt. Nicht geschützte Item-Entities werden in 30 Sekunden aufgeräumt.</span><br><span>FrameGuard: Item-Aufräumung in 15 Sekunden.</span><br><span>FrameGuard: Item-Aufräumung in 10 Sekunden.</span><br><span>FrameGuard: Item-Aufräumung in 5 Sekunden.</span><br><span>FrameGuard: Item-Aufräumung in 3 Sekunden.</span><br><span>FrameGuard: Item-Aufräumung in 2 Sekunden.</span><br><span>FrameGuard: Item-Aufräumung in 1 Sekunde.</span><br><span>FrameGuard: Item-Aufräumung abgeschlossen. Entfernte nicht geschützte Item-Entities: &lt;Anzahl&gt;.</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="15370" data-end="15502">Wenn die Anzahl der nicht geschützten Items vor Ablauf des Countdowns wieder unter das Limit fällt, wird die Aufräumung abgebrochen.</p>
<p data-start="15504" data-end="15533">Wichtige Server-Config-Werte:</p>
<pre class="overflow-visible! px-0!" data-start="15535" data-end="15782"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[performance.server.ground_item_cleanup]</span><br><span>enabled = true</span><br><span>max_unprotected_items = 1000</span><br><span>scan_interval_ticks = 100</span><br><span>warning_seconds = 30</span><br><span>broadcast_warnings = true</span><br><span>warning_points_seconds = [30, 15, 10, 5, 3, 2, 1]</span><br><span>max_removed_per_cleanup = 0</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="15784" data-end="15921"><code data-start="15784" data-end="15813">max_removed_per_cleanup = 0</code> bedeutet unbegrenzt. Standardmäßig werden nach der Warnphase alle nicht geschützten Item-Entities entfernt.</p>
<p data-start="15923" data-end="16005">Wenn ein Limit gesetzt werden soll, kann ein Wert größer als 0 eingetragen werden.</p>
<p data-start="16007" data-end="16016">Beispiel:</p>
<pre class="overflow-visible! px-0!" data-start="16018" data-end="16060"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>max_removed_per_cleanup = 5000</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="16062" data-end="16139">Dann werden pro Cleanup maximal 5000 nicht geschützte Item-Entities entfernt.</p>
<hr data-start="16141" data-end="16144">
<h1 data-section-id="182n9d9" data-start="16146" data-end="16157">TNT Guard</h1>
<p data-start="16159" data-end="16238">Der TNT Guard ist ein serverseitiges Performance-System gegen große TNT-Mengen.</p>
<p data-start="16240" data-end="16336">FrameGuard verhindert, dass extrem viele TNT-Entities gleichzeitig aktiv laufen und explodieren.</p>
<p data-start="16338" data-end="16409">Intern unterscheidet FrameGuard zwischen aktiver TNT und wartender TNT.</p>
<p data-start="16411" data-end="16463">Aktive TNT läuft normal weiter und kann explodieren.</p>
<p data-start="16465" data-end="16632">Wartende TNT bleibt als TNT-Entity vorhanden, wird aber eingefroren. Der Fuse-Timer wird pausiert. Wartende TNT kann unsichtbar, stumm und bewegungslos gemacht werden.</p>
<p data-start="16634" data-end="16723">Wenn wieder aktive Slots frei sind, werden wartende TNT-Entities nach und nach aktiviert.</p>
<hr data-start="16725" data-end="16728">
<h1 data-section-id="tdy8d" data-start="16730" data-end="16752">TNT Activation Queue</h1>
<p data-start="16754" data-end="16860">Große TNT-Ketten können extremen Lag erzeugen, weil Explosionen sehr viele TNT-Blöcke gleichzeitig zünden.</p>
<p data-start="16862" data-end="16993">FrameGuard kann diese TNT-Blöcke abfangen und in eine Warteschlange legen. Pro Tick werden nur begrenzt viele TNT-Blöcke aktiviert.</p>
<p data-start="16995" data-end="17089">Dadurch laufen große TNT-Ketten kontrollierter und verursachen weniger FPS- und TPS-Einbrüche.</p>
<p data-start="17091" data-end="17120">Wichtige Server-Config-Werte:</p>
<pre class="overflow-visible! px-0!" data-start="17122" data-end="17250"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>max_active_tnt</span><br><span>freeze_excess_tnt</span><br><span>queue_exploded_tnt_blocks</span><br><span>max_queued_tnt_activations_per_tick</span><br><span>max_queued_tnt_blocks</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="17252" data-end="17255">
<h1 data-section-id="1hvula3" data-start="17257" data-end="17274">Item-Ban-System</h1>
<p data-start="17276" data-end="17330">FrameGuard besitzt ein serverseitiges Item-Ban-System.</p>
<p data-start="17332" data-end="17405">Damit können Admins Items bannen, auch wenn sie von anderen Mods stammen.</p>
<p data-start="17407" data-end="17442">Alle Item-Ban-Befehle laufen unter:</p>
<pre class="overflow-visible! px-0!" data-start="17444" data-end="17467"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="tjoss8" data-start="17469" data-end="17488">Item-Ban-Befehle</h2>
<pre class="overflow-visible! px-0!" data-start="17490" data-end="17522"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard item ban</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="17524" data-end="17639">Bannt das Item, das der ausführende Spieler in der Hand hält. Wenn die Mainhand leer ist, wird die Offhand geprüft.</p>
<pre class="overflow-visible! px-0!" data-start="17641" data-end="17677"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard item banlist</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="17679" data-end="17709">Zeigt alle gebannten Items an.</p>
<pre class="overflow-visible! px-0!" data-start="17711" data-end="17744"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard item list</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="17746" data-end="17779">Alternative Anzeige der Banliste.</p>
<pre class="overflow-visible! px-0!" data-start="17781" data-end="17825"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard item unban &lt;item_id&gt;</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="17827" data-end="17869">Entfernt ein Item wieder von der Banliste.</p>
<p data-start="17871" data-end="17880">Beispiel:</p>
<pre class="overflow-visible! px-0!" data-start="17882" data-end="17934"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard item unban minecraft:bedrock</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="ai80g8" data-start="17936" data-end="17959">Item-Ban Permissions</h2>
<p data-start="17961" data-end="18029">Das benötigte Permission-Level ist in der Server-Config einstellbar.</p>
<p data-start="18031" data-end="18071">Standardmäßig ist OP-Level 3 vorgesehen.</p>
<p data-start="18073" data-end="18085">Config-Wert:</p>
<pre class="overflow-visible! px-0!" data-start="18087" data-end="18130"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[commands]</span><br><span>permission_level = 3</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="1dby8qo" data-start="18132" data-end="18168">Was entfernt das Item-Ban-System?</h2>
<p data-start="18170" data-end="18205">Gebannte Items werden entfernt aus:</p>
<ul data-start="18207" data-end="18316">
<li data-section-id="1twbait" data-start="18207" data-end="18234">
Online-Spieler-Inventaren
</li>
<li data-section-id="1d9mwlm" data-start="18235" data-end="18248">
Enderchests
</li>
<li data-section-id="18b237y" data-start="18249" data-end="18264">
offenen Menüs
</li>
<li data-section-id="1jk62my" data-start="18265" data-end="18289">
Cursor-/Carried-Stacks
</li>
<li data-section-id="n23tbd" data-start="18290" data-end="18316">
gedroppten Item-Entities
</li>
</ul>
<p data-start="18318" data-end="18404">Spieler können optional benachrichtigt werden, wenn ein gebanntes Item entfernt wurde.</p>
<p data-start="18406" data-end="18548">Offline-Spieler-Inventare werden nicht direkt bearbeitet. Sobald ein Spieler wieder joint, werden gebannte Items aus seinem Inventar entfernt.</p>
<p data-start="18550" data-end="18663">Geschlossene Kisten und Container in der Welt werden nicht global durchsucht. Das schützt die Server-Performance.</p>
<hr data-start="18665" data-end="18668">
<h1 data-section-id="1xgeyuj" data-start="18670" data-end="18682">Log-Export</h1>
<p data-start="18684" data-end="18743">FrameGuard kann Logs und Diagnoseinformationen exportieren.</p>
<p data-start="18745" data-end="18752">Befehl:</p>
<pre class="overflow-visible! px-0!" data-start="18754" data-end="18788"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard exportlogs</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="18790" data-end="18824">Der Export wird gespeichert unter:</p>
<pre class="overflow-visible! px-0!" data-start="18826" data-end="18856"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>frameguard-exports</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="18858" data-end="18884">Der Export kann enthalten:</p>
<ul data-start="18886" data-end="19052">
<li data-section-id="1lw0gxl" data-start="18886" data-end="18898">
latest.log
</li>
<li data-section-id="unqxmb" data-start="18899" data-end="18910">
debug.log
</li>
<li data-section-id="mzoqfn" data-start="18911" data-end="18926">
Crash-Reports
</li>
<li data-section-id="3t0cas" data-start="18927" data-end="18947">
FrameGuard-Configs
</li>
<li data-section-id="srbu95" data-start="18948" data-end="18980">
gefilterte wichtige Log-Zeilen
</li>
<li data-section-id="el30ve" data-start="18981" data-end="19002">
Systeminformationen
</li>
<li data-section-id="12od502" data-start="19003" data-end="19052">
Minecraft-/Forge- oder NeoForge-Zusammenfassung
</li>
</ul>
<p data-start="19054" data-end="19188">Der Log-Export ist hilfreich, wenn Probleme an Modpack-Ersteller, Server-Admins oder den FrameGuard-Entwickler gemeldet werden sollen.</p>
<hr data-start="19190" data-end="19193">
<h1 data-section-id="arbwck" data-start="19195" data-end="19209">Crash-Export</h1>
<p data-start="19211" data-end="19280">FrameGuard kann bei einem Crash automatisch einen Export vorbereiten.</p>
<p data-start="19282" data-end="19333">Die Funktion wird über die Client-Config gesteuert.</p>
<p data-start="19335" data-end="19456">Wenn <code data-start="19340" data-end="19362">auto_export_on_crash</code> aktiviert ist, versucht FrameGuard bei einem Crash relevante Logs automatisch zu exportieren.</p>
<hr data-start="19458" data-end="19461">
<h1 data-section-id="4rvxgy" data-start="19463" data-end="19473">Commands</h1>
<h2 data-section-id="1dc8bv5" data-start="19475" data-end="19491">Client-Befehl</h2>
<pre class="overflow-visible! px-0!" data-start="19493" data-end="19527"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard exportlogs</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="19529" data-end="19568">Erstellt einen Log- und Diagnoseexport.</p>
<h2 data-section-id="1fsm9l4" data-start="19570" data-end="19587">Server-Befehle</h2>
<pre class="overflow-visible! px-0!" data-start="19589" data-end="19701"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard item ban</span><br><span>/frameguard item banlist</span><br><span>/frameguard item list</span><br><span>/frameguard item unban &lt;item_id&gt;</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="19703" data-end="19788">Alle Server-Befehle benötigen das in der Server-Config eingestellte Permission-Level.</p>
<hr data-start="19790" data-end="19793">
<h1 data-section-id="o37wxg" data-start="19795" data-end="19820">Client-Config Übersicht</h1>
<p data-start="19822" data-end="19827">Pfad:</p>
<pre class="overflow-visible! px-0!" data-start="19829" data-end="19881"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>config/frameguard/frameguard-client.toml</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="19883" data-end="19901">Wichtige Bereiche:</p>
<pre class="overflow-visible! px-0!" data-start="19903" data-end="20094"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>hud_thresholds</span><br><span>hud_state</span><br><span>hud</span><br><span>fps_control</span><br><span>performance.client</span><br><span>performance.client.entity_render_guard</span><br><span>debug_hud</span><br><span>hud_visible</span><br><span>network_thresholds</span><br><span>session</span><br><span>network</span><br><span>crash_export</span><br><span>log_export</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="p7l0e" data-start="20096" data-end="20122">Debug-HUD Client-Config</h2>
<p data-start="20124" data-end="20139">Wichtige Werte:</p>
<pre class="overflow-visible! px-0!" data-start="20141" data-end="20555"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[debug_hud]</span><br><span>resource_monitoring_enabled = true</span><br><span>show_ram = true</span><br><span>show_cpu = true</span><br><span>show_gpu = true</span><br><span>allow_system_ram_fallback = false</span><br><span>allow_system_cpu_fallback = false</span><br><span>allow_system_gpu_fallback = false</span><br><span>show_unavailable_as_na = true</span><br><span>resource_sample_interval_ms = 1000</span><br><span>ram_warn_percent = 80.0</span><br><span>ram_bad_percent = 90.0</span><br><span>cpu_warn_percent = 80.0</span><br><span>cpu_bad_percent = 95.0</span><br><span>gpu_warn_percent = 80.0</span><br><span>gpu_bad_percent = 95.0</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="20557" data-end="20661">Fallbacks sind standardmäßig deaktiviert, damit keine irreführenden systemweiten Werte angezeigt werden.</p>
<hr data-start="20663" data-end="20666">
<h1 data-section-id="j1dr8o" data-start="20668" data-end="20693">Server-Config Übersicht</h1>
<p data-start="20695" data-end="20700">Pfad:</p>
<pre class="overflow-visible! px-0!" data-start="20702" data-end="20754"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>config/frameguard/frameguard-server.toml</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="20756" data-end="20774">Wichtige Bereiche:</p>
<pre class="overflow-visible! px-0!" data-start="20776" data-end="21011"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>server</span><br><span>tps_sync</span><br><span>commands</span><br><span>performance</span><br><span>performance.server.entity_cramming_guard</span><br><span>performance.server.xp_orb_merge</span><br><span>performance.server.ground_item_merge</span><br><span>performance.server.ground_item_cleanup</span><br><span>performance.server.tnt_guard</span><br><span>item_ban</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="21013" data-end="21016">
<h1 data-section-id="pjnqff" data-start="21018" data-end="21034">Häufige Fragen</h1>
<h2 data-section-id="1smpqt4" data-start="21036" data-end="21066">Welche Version brauche ich?</h2>
<p data-start="21068" data-end="21111">Für Minecraft 1.20.1 mit Forge brauchst du:</p>
<pre class="overflow-visible! px-0!" data-start="21113" data-end="21149"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>FrameGuard 0.1.5 (Forge)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="21151" data-end="21197">Für Minecraft 1.21.1 mit NeoForge brauchst du:</p>
<pre class="overflow-visible! px-0!" data-start="21199" data-end="21238"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>FrameGuard 0.1.5 (NeoForge)</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="21240" data-end="21292">Forge- und NeoForge-Dateien sind nicht austauschbar.</p>
<h2 data-section-id="1ggna81" data-start="21294" data-end="21321">Warum steht bei TPS N/A?</h2>
<p data-start="21323" data-end="21416">TPS ist nur verfügbar, wenn der Server FrameGuard korrekt geladen hat und TPS-Sync aktiv ist.</p>
<p data-start="21418" data-end="21424">Prüfe:</p>
<ul data-start="21426" data-end="21568">
<li data-section-id="4y2yxd" data-start="21426" data-end="21470">
Ist FrameGuard auf dem Server installiert?
</li>
<li data-section-id="n38f2x" data-start="21471" data-end="21517">
Ist TPS-Sync in der Server-Config aktiviert?
</li>
<li data-section-id="14stijn" data-start="21518" data-end="21568">
Ist der Client korrekt mit dem Server verbunden?
</li>
</ul>
<h2 data-section-id="1xqbvtu" data-start="21570" data-end="21604">Muss FrameGuard auf den Server?</h2>
<p data-start="21606" data-end="21716">Für reine Client-Funktionen wie HUD, Debug-HUD, FPS-Control oder Client Entity Render Guard reicht der Client.</p>
<p data-start="21718" data-end="21780">Für Server-Funktionen wird FrameGuard auf dem Server benötigt.</p>
<p data-start="21782" data-end="21819">Server-Funktionen sind unter anderem:</p>
<ul data-start="21821" data-end="21968">
<li data-section-id="12ffx9x" data-start="21821" data-end="21831">
TPS-Sync
</li>
<li data-section-id="8csen7" data-start="21832" data-end="21843">
TNT Guard
</li>
<li data-section-id="qxa7c6" data-start="21844" data-end="21867">
Entity Cramming Guard
</li>
<li data-section-id="1mf9opu" data-start="21868" data-end="21884">
XP-Orb-Merging
</li>
<li data-section-id="1w9kdhh" data-start="21885" data-end="21906">
Ground Item Merging
</li>
<li data-section-id="k1ymds" data-start="21907" data-end="21921">
Item-Cleanup
</li>
<li data-section-id="r0vqnp" data-start="21922" data-end="21939">
Item-Ban-System
</li>
<li data-section-id="teqltq" data-start="21940" data-end="21968">
Server-Performance-Profile
</li>
</ul>
<h2 data-section-id="1dg0rfs" data-start="21970" data-end="21997">Warum steht GPU auf N/A?</h2>
<p data-start="21999" data-end="22104">FrameGuard zeigt GPU-Auslastung nur an, wenn ein zuverlässiger Minecraft-spezifischer Wert verfügbar ist.</p>
<p data-start="22106" data-end="22218">Aktuell ist GPU häufig <code data-start="22129" data-end="22134">N/A</code>, weil Standard-Java keine zuverlässige prozessbezogene GPU-Auslastung bereitstellt.</p>
<p data-start="22220" data-end="22317">FrameGuard zeigt lieber <code data-start="22244" data-end="22249">N/A</code>, statt falsche systemweite GPU-Werte als Minecraft-Wert auszugeben.</p>
<h2 data-section-id="cuj929" data-start="22319" data-end="22353">Warum explodiert TNT verzögert?</h2>
<p data-start="22355" data-end="22377">Das ist der TNT Guard.</p>
<p data-start="22379" data-end="22511">Er verhindert, dass zu viele TNT-Entities gleichzeitig aktiv sind oder dass große TNT-Ketten in einem Tick komplett gezündet werden.</p>
<h2 data-section-id="eh0wfm" data-start="22513" data-end="22555">Warum werden XP-Kugeln zusammengeführt?</h2>
<p data-start="22557" data-end="22588">Das ist die XP-Orb-Optimierung.</p>
<p data-start="22590" data-end="22736">Sie verändert nicht die XP-Menge. Sie reduziert nur die Anzahl der XP-Orb-Entities, indem XP-Orbs in einem größeren Radius zusammengeführt werden.</p>
<h2 data-section-id="x3aroj" data-start="22738" data-end="22786">Warum werden Items am Boden größer gestapelt?</h2>
<p data-start="22788" data-end="22820">Das ist das Ground Item Merging.</p>
<p data-start="22822" data-end="22919">Es betrifft nur Items am Boden und verändert keine Inventar-, Kisten- oder Container-Stacklimits.</p>
<h2 data-section-id="fepcoi" data-start="22921" data-end="22989">Warum werden meine gerade gedroppten Items nicht direkt gemerged?</h2>
<p data-start="22991" data-end="23083">Items, die kürzlich von Spielern gedroppt wurden, sind für eine einstellbare Zeit geschützt.</p>
<p data-start="23085" data-end="23098">Standardwert:</p>
<pre class="overflow-visible! px-0!" data-start="23100" data-end="23149"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>player_dropped_protection_ticks = 200</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="23151" data-end="23183">Das entspricht etwa 10 Sekunden.</p>
<h2 data-section-id="1q8688i" data-start="23185" data-end="23240">Warum kommt eine Chat-Warnung wegen Item-Aufräumung?</h2>
<p data-start="23242" data-end="23327">FrameGuard hat erkannt, dass zu viele nicht geschützte Item-Entities am Boden liegen.</p>
<p data-start="23329" data-end="23476">Nach dem Countdown werden nicht geschützte Item-Entities entfernt. Kürzlich von Spielern gedroppte Items bleiben während ihrer Schutzzeit erhalten.</p>
<h2 data-section-id="1h17qna" data-start="23478" data-end="23506">Warum verschwinden Items?</h2>
<p data-start="23508" data-end="23524">Mögliche Gründe:</p>
<ol data-start="23526" data-end="23714">
<li data-section-id="r8bprk" data-start="23526" data-end="23585">
Ein Admin hat das Item über das Item-Ban-System gebannt.
</li>
<li data-section-id="13unk2n" data-start="23586" data-end="23643">
Das Item wurde durch das Item-Cleanup-System entfernt.
</li>
<li data-section-id="e7h04s" data-start="23644" data-end="23714">
Das Item wurde mit anderen gleichen Items am Boden zusammengeführt.
</li>
</ol>
<p data-start="23716" data-end="23735">Prüfe bei Item-Ban:</p>
<pre class="overflow-visible! px-0!" data-start="23737" data-end="23773"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>/frameguard item banlist</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="23775" data-end="23816">Prüfe bei Item-Cleanup die Server-Config:</p>
<pre class="overflow-visible! px-0!" data-start="23818" data-end="23870"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[performance.server.ground_item_cleanup]</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="9mfhwc" data-start="23872" data-end="23915">Warum werden nicht alle Kisten gescannt?</h2>
<p data-start="23917" data-end="24021">FrameGuard scannt aktuell keine geschlossenen Welt-Container global. Das schützt die Server-Performance.</p>
<p data-start="24023" data-end="24135">Gebannte Items werden entfernt, sobald sie in Online-Spieler-Inventaren, offenen Menüs oder als Drop auftauchen.</p>
<h2 data-section-id="juogfo" data-start="24137" data-end="24202">Warum wird mein FPS-Limit nicht mehr im Optionsmenü verändert?</h2>
<p data-start="24204" data-end="24284">Seit FrameGuard 0.1.5 verändert FrameGuard den sichtbaren FPS-Slider nicht mehr.</p>
<p data-start="24286" data-end="24394">Menü- und Hintergrund-FPS werden intern begrenzt, ohne die sichtbare Minecraft-Einstellung zu überschreiben.</p>
<hr data-start="24396" data-end="24399">
<h1 data-section-id="uan7g7" data-start="24401" data-end="24427">Empfohlene Standardwerte</h1>
<p data-start="24429" data-end="24486">Für normale Nutzung wird das Profil <code data-start="24465" data-end="24475">balanced</code> empfohlen.</p>
<p data-start="24488" data-end="24533">Für vorsichtige Server wird <code data-start="24516" data-end="24522">safe</code> empfohlen.</p>
<p data-start="24535" data-end="24612">Für extreme TNT-, XP- oder Item-Situationen kann <code data-start="24584" data-end="24596">aggressive</code> genutzt werden.</p>
<p data-start="24614" data-end="24695">Wenn die Performance-Guards deaktiviert werden sollen, kann <code data-start="24674" data-end="24679">off</code> genutzt werden.</p>
<hr data-start="24697" data-end="24700">
<h1 data-section-id="hoehu4" data-start="24702" data-end="24735">Hinweise für Modpack-Entwickler</h1>
<p data-start="24737" data-end="24774">FrameGuard eignet sich besonders für:</p>
<ul data-start="24776" data-end="25030">
<li data-section-id="3moqpc" data-start="24776" data-end="24798">
große Forge-Modpacks
</li>
<li data-section-id="sjqcwk" data-start="24799" data-end="24824">
große NeoForge-Modpacks
</li>
<li data-section-id="1uhzwtp" data-start="24825" data-end="24844">
technische Server
</li>
<li data-section-id="wslti5" data-start="24845" data-end="24873">
öffentliche Modpack-Server
</li>
<li data-section-id="1fscqlz" data-start="24874" data-end="24911">
Diagnose bei FPS- und TPS-Problemen
</li>
<li data-section-id="kduzr7" data-start="24912" data-end="24941">
TNT- und Entity-Spam-Schutz
</li>
<li data-section-id="an8sdx" data-start="24942" data-end="24963">
XP-Farm-Optimierung
</li>
<li data-section-id="1n30h2v" data-start="24964" data-end="24987">
Item-Entity-Reduktion
</li>
<li data-section-id="vfitd7" data-start="24988" data-end="25030">
Admin-Werkzeuge über das Item-Ban-System
</li>
</ul>
<p data-start="25032" data-end="25047">Empfohlen wird:</p>
<ul data-start="25049" data-end="25293">
<li data-section-id="146qr11" data-start="25049" data-end="25096">
FrameGuard auf Client und Server installieren
</li>
<li data-section-id="189fh4f" data-start="25097" data-end="25136">
die passende Loader-Version verwenden
</li>
<li data-section-id="5szgvc" data-start="25137" data-end="25167">
Server-Config bewusst prüfen
</li>
<li data-section-id="1mkb12q" data-start="25168" data-end="25246">
alte Config-Dateien beim Update auf 0.1.5 löschen oder neu generieren lassen
</li>
<li data-section-id="zt9g2d" data-start="25247" data-end="25293">
bei Fehlerberichten den Log-Export anfordern
</li>
</ul>
<hr data-start="25295" data-end="25298">
<h1 data-section-id="1o6jtt0" data-start="25300" data-end="25343">Kompatibilität / bekannte Einschränkungen</h1>
<p data-start="25345" data-end="25434">Derzeit sind keine bekannten kritischen Inkompatibilitäten mit anderen Mods dokumentiert.</p>
<p data-start="25436" data-end="25714">Interne Tests der aktuellen FrameGuard-Version <strong data-start="25483" data-end="25492">0.1.5</strong> für Forge und NeoForge haben keine kritischen Bugs gezeigt. Getestete Umgebungen können jedoch nicht alle möglichen Modpacks, Server-Setups, Betriebssysteme, Hardware-Kombinationen oder Modloader-Konfigurationen abdecken.</p>
<p data-start="25716" data-end="25741">Mögliche Einschränkungen:</p>
<ul data-start="25743" data-end="26167">
<li data-section-id="1iuw73t" data-start="25743" data-end="25871">
GPU-Auslastung wird aktuell häufig als <code data-start="25784" data-end="25789">N/A</code> angezeigt, weil kein zuverlässiger Minecraft-spezifischer GPU-Wert verfügbar ist.
</li>
<li data-section-id="19eg9br" data-start="25872" data-end="25968">
Geschlossene Kisten und Welt-Container werden aus Performance-Gründen nicht global durchsucht.
</li>
<li data-section-id="1kadfaa" data-start="25969" data-end="26025">
Server-Funktionen benötigen FrameGuard auf dem Server.
</li>
<li data-section-id="rnbvr2" data-start="26026" data-end="26079">
Forge- und NeoForge-Builds sind nicht austauschbar.
</li>
<li data-section-id="19vxa1y" data-start="26080" data-end="26167">
Nach größeren Updates sollten alte Config-Dateien gelöscht oder neu generiert werden.
</li>
</ul>
<p data-start="26169" data-end="26215">Wenn ein Problem auftritt, melde es bitte mit:</p>
<ul data-start="26217" data-end="26417">
<li data-section-id="1s3lkmf" data-start="26217" data-end="26237">
FrameGuard-Version
</li>
<li data-section-id="1lxdedu" data-start="26238" data-end="26257">
Minecraft-Version
</li>
<li data-section-id="1l3y0o0" data-start="26258" data-end="26291">
Modloader und Modloader-Version
</li>
<li data-section-id="hw7stv" data-start="26292" data-end="26322">
Client oder Dedicated Server
</li>
<li data-section-id="zsqpba" data-start="26323" data-end="26350">
kurzer Fehlerbeschreibung
</li>
<li data-section-id="qynawg" data-start="26351" data-end="26374">
FrameGuard-Log-Export
</li>
<li data-section-id="n73n7j" data-start="26375" data-end="26417">
relevanter Crash-Report, falls vorhanden
</li>
</ul>
<hr data-start="26419" data-end="26422">
<h1 data-section-id="h7j3q5" data-start="26424" data-end="26439">Fehler melden</h1>
<p data-start="26441" data-end="26572">FrameGuard wird aktuell alleine entwickelt. Dadurch können Fehler, Bugs oder unerwartete Probleme in einzelnen Versionen auftreten.</p>
<p data-start="26574" data-end="26678">Wenn du einen Fehler findest, melde ihn bitte als Kommentar auf CurseForge oder über den Discord-Server.</p>
<p data-start="26680" data-end="26761">Bitte füge bei technischen Problemen möglichst einen FrameGuard-Log-Export hinzu.</p>
<hr data-start="26763" data-end="26766">
<h1 data-section-id="9j0ol" data-start="26768" data-end="26775">Links</h1>
<p data-start="26777" data-end="26801">CurseForge Projektseite:</p>
<p data-start="26803" data-end="26858"><a data-start="26803" data-end="26858" rel="noopener" target="_new" class="decorated-link" href="https://www.curseforge.com/minecraft/mc-mods/frameguard?utm_source=chatgpt.com">https://www.curseforge.com/minecraft/mc-mods/frameguard</a></p>
<p data-start="26860" data-end="26875">Discord Server:</p>
<p data-start="26877" data-end="26906" data-is-last-node="" data-is-only-node=""><a data-start="26877" data-end="26906" data-is-last-node="" rel="noopener" target="_new" class="decorated-link cursor-pointer">https://discord.gg/hH7mPYR9vG</a></p></div></div></div></div><div class="z-0 flex min-h-[46px] justify-start"></div></div></div></section></div></div><div aria-hidden="true" class="pointer-events-none -mt-px h-px translate-y-[calc(var(--scroll-root-safe-area-inset-bottom)-14*var(--spacing))]"></div><!--EndFragment-->
</body>
</html>FrameGuard Wiki
Überblick

FrameGuard ist eine Performance-, Diagnose- und Server-Utility-Mod für Minecraft.

Die Mod bietet ein Ingame-Performance-HUD, Diagnosewerte, Log-Export-Funktionen, Crash-Export-Unterstützung und serverseitige Performance-Guards gegen typische Lag-Quellen wie TNT-Ketten, Entity-Spam, zu viele XP-Orbs und zu viele herumliegende Item-Entities.

Ab Version 0.1.5 wurde FrameGuard deutlich erweitert. Neben dem normalen HUD gibt es jetzt mehrere HUD-Modi, einen Debug-Modus mit Ressourcenwerten, verbessertes XP-Orb-Merging, erweitertes Item-Merging am Boden, Item-Cleanup mit Chat-Warnung und einen überarbeiteten FPS-Limiter, der die sichtbare Minecraft-FPS-Einstellung nicht mehr überschreibt.

FrameGuard ist aktuell für Forge 1.20.1 und NeoForge 1.21.1 verfügbar. Beide Versionen sind separate Builds und müssen passend zum verwendeten Modloader heruntergeladen werden.

FrameGuard wird aktuell alleine entwickelt. Deshalb können Fehler, Bugs oder unerwartete Probleme in einzelnen Versionen auftreten. Wenn dir ein Fehler auffällt, melde ihn bitte als Kommentar auf CurseForge oder über den Discord-Server.

Unterstützte Versionen
FrameGuard-Version	Minecraft-Version	Modloader	Java-Version	Status
FrameGuard 0.1.5 (Forge)	1.20.1	Forge	Java 17	Verfügbar
FrameGuard 0.1.5 (NeoForge)	1.21.1	NeoForge	Java 21	Verfügbar
Wichtige Hinweise zur Kompatibilität

Forge- und NeoForge-Builds sind nicht austauschbar.

Das bedeutet:

Für Minecraft 1.20.1 mit Forge muss FrameGuard 0.1.5 (Forge) verwendet werden.
Für Minecraft 1.21.1 mit NeoForge muss FrameGuard 0.1.5 (NeoForge) verwendet werden.
Die Forge-JAR sollte nicht in einem NeoForge-Modpack verwendet werden.
Die NeoForge-JAR sollte nicht in einem Forge-Modpack verwendet werden.
Client und Server sollten denselben passenden Loader-Build verwenden.
Wenn FrameGuard auf dem Server installiert ist, muss auch dort der passende Loader-Build genutzt werden.

Auf CurseForge wird die Version entsprechend gekennzeichnet, zum Beispiel:

FrameGuard 0.1.5 (Forge)
FrameGuard 0.1.5 (NeoForge)

Die Datei selbst kann je nach Upload-System ähnlich heißen. Entscheidend ist der angezeigte Modloader in der CurseForge-Dateibeschreibung.

Feature-Kompatibilität

Die Funktionen aus FrameGuard 0.1.5 sind für beide aktuellen Builds vorgesehen.

Funktion	Forge 1.20.1	NeoForge 1.21.1
Performance-HUD	Ja	Ja
HUD-Modi Normal / Erweitert / Debug	Ja	Ja
Debug-HUD	Ja	Ja
RAM-Anzeige	Ja	Ja
CPU-Anzeige	Ja	Ja
GPU als N/A, wenn kein zuverlässiger Minecraft-spezifischer Wert verfügbar ist	Ja	Ja
F9 HUD ein/aus	Ja	Ja
F10 HUD-Modus wechseln	Ja	Ja
Alt + F9 Statistik-Reset	Ja	Ja
FPS-Control für Menü und Hintergrund	Ja	Ja
FPS-Slider wird nicht sichtbar überschrieben	Ja	Ja
TPS-Sync	Ja	Ja
Server-Status im HUD	Ja	Ja
XP-Orb-Merging	Ja	Ja
Ground Item Merging	Ja	Ja
Schutz für kürzlich von Spielern gedroppte Items	Ja	Ja
Item-Cleanup mit Chat-Warnung	Ja	Ja
Entity Cramming Guard	Ja	Ja
TNT Guard	Ja	Ja
TNT Activation Queue	Ja	Ja
Item-Ban-System	Ja	Ja
Log-Export	Ja	Ja
Crash-Export	Ja	Ja
Wichtiger Hinweis beim Update auf 0.1.5

Vor dem Update auf FrameGuard 0.1.5 wird empfohlen, die alten FrameGuard-Config-Dateien zu sichern und anschließend zu löschen.

Grund: In Version 0.1.5 wurden viele neue Config-Optionen hinzugefügt und Teile der Config erweitert. Je nach vorheriger Version kann es vorkommen, dass alte Config-Dateien nicht automatisch entfernt werden. Dadurch können mehrere FrameGuard-Config-Dateien gleichzeitig entstehen, was zu Verwirrung oder falschen Einstellungen führen kann.

Empfohlene Schritte:

Alte FrameGuard-Configs sichern, falls du deine bisherigen Einstellungen behalten möchtest.
Alte FrameGuard-Config-Dateien löschen.
Spiel oder Server einmal starten, damit neue Config-Dateien erstellt werden.
Eigene Einstellungen bei Bedarf neu eintragen.

Hauptordner der neuen Configs:

config/frameguard/

Mögliche alte oder vorhandene Config-Dateien:

config/frameguard-client.toml
config/frameguard-server.toml
config/frameguard-common.toml
config/frameguard/frameguard-client.toml
config/frameguard/frameguard-server.toml
Installation
Client-Installation

Lege die passende FrameGuard-JAR in den Mods-Ordner deines Minecraft-Clients.

Typischer Pfad:

.minecraft/mods

Wichtig:

Für Minecraft 1.20.1 Forge muss die Forge-Version verwendet werden.
Für Minecraft 1.21.1 NeoForge muss die NeoForge-Version verwendet werden.

Auf dem Client bietet FrameGuard unter anderem:

Performance-HUD
HUD-Modi
Debug-HUD
FPS-/Frametime-Anzeige
Ping-Anzeige
FPS-Control für Menü und Hintergrund
Ingame-Config-Screen
Log-Export
Crash-Export
Client Entity Render Guard
Server-Installation

Lege dieselbe passende FrameGuard-JAR in den Mods-Ordner deines Servers.

Typischer Pfad:

server/mods

Für Server-Funktionen muss FrameGuard auf dem Server installiert sein.

Dazu gehören unter anderem:

TPS-Sync
Server-Status im HUD
Server-Performance-Profile
Entity Cramming Guard
TNT Guard
TNT Activation Queue
XP-Orb-Merging
Ground Item Merging
Item-Cleanup mit Warnung
Item-Ban-System

Für vollständige Funktionalität sollte FrameGuard auf Client und Server installiert sein.

Config-Dateien

FrameGuard nutzt getrennte Config-Dateien für Client und Server.

Client-Config

Pfad:

config/frameguard/frameguard-client.toml

Die Client-Config enthält Einstellungen für:

HUD
HUD-Position
HUD-Sichtbarkeit
HUD-Modi
Debug-HUD
RAM-/CPU-/GPU-Anzeige
FPS-Control
Client Entity Render Guard
Ping-/TPS-Farben
Log-Export
Crash-Export
Ingame-Config-Screen

Viele Client-Werte können direkt im Ingame-Config-Screen geändert werden.

Client-Config-Änderungen sollen ingame übernommen werden, ohne dass das Spiel, die Welt oder die Serververbindung neu gestartet werden muss.

Server-Config

Pfad:

config/frameguard/frameguard-server.toml

Die Server-Config enthält Einstellungen für:

Server-Funktionen
TPS-Sync
Permission-Level
Performance-Profile
Entity Cramming Guard
XP-Orb-Merging
Ground Item Merging
Item-Cleanup
TNT Guard
TNT Activation Queue
Item-Ban-System

Die Server-Config wird bewusst nicht im Ingame-Config-Screen angezeigt. Server-Einstellungen sollen direkt über die Datei geändert werden.

Nach Änderungen an der Server-Config sollte der Server neu gestartet werden, damit alle Werte sicher übernommen werden.

Ingame-Config-Screen

FrameGuard besitzt einen Ingame-Config-Screen im Minecraft-Mods-Menü.

Der Ingame-Config-Screen zeigt nur Client-Einstellungen an. Server-Einstellungen werden dort nicht angezeigt.

Im Ingame-Config-Screen können unter anderem folgende Werte geändert werden:

HUD an/aus
HUD-Position
HUD-Zeilenabstand
HUD-Schatten
sichtbare HUD-Zeilen
FPS-Control
Client Entity Render Guard
Debug-HUD
RAM-/CPU-/GPU-Anzeige
Ressourcen-Warnwerte
Ressourcen-Fallbacks
Warnwerte für FPS, Frametime, Ping und TPS
Log-Export-Einstellungen
Crash-Export-Einstellungen

Änderungen an Client-Werten werden direkt übernommen und benötigen keinen Neustart.

HUD

FrameGuard zeigt wichtige Performance-Werte direkt im Spiel an.

HUD-Modi ab 0.1.5

Ab Version 0.1.5 gibt es mehrere HUD-Modi.

Mit F10 wird zwischen den Modi gewechselt:

Normal -> Erweitert -> Debug -> Normal

F10 schaltet das HUD nicht aus. Das HUD selbst wird nur mit F9 ein- oder ausgeschaltet.

Normales HUD

Das normale HUD kann folgende Werte anzeigen:

FrameGuard-Titel
FPS
Frametime
Server-FrameGuard-Status
Ping

Der Serverstatus zeigt an, ob der verbundene Server ebenfalls FrameGuard geladen hat.

Wenn ein Wert nicht verfügbar ist, zeigt FrameGuard N/A an.

Erweitertes HUD

Das erweiterte HUD zeigt zusätzliche Diagnosewerte:

TPS
durchschnittliche Frametime
P99-Frametime
maximale Frametime
1 Prozent Low FPS

Das erweiterte HUD ist hilfreich, um Stottern, kurze Performance-Einbrüche oder Serverprobleme besser zu erkennen.

Debug-HUD

Der Debug-Modus zeigt zusätzliche Ressourcenwerte.

Mögliche Werte:

RAM aktuell / Minimum / Maximum
CPU aktuell / Minimum / Maximum
GPU aktuell / Minimum / Maximum

RAM und CPU beziehen sich möglichst auf den Minecraft-/Java-Prozess.

GPU wird aktuell als N/A angezeigt, wenn keine zuverlässige Minecraft-spezifische GPU-Auslastung verfügbar ist. FrameGuard zeigt lieber N/A, statt falsche oder irreführende systemweite GPU-Werte als Minecraft-Wert auszugeben.

Optional können Fallbacks für Ressourcenwerte in der Config aktiviert werden. Diese Fallbacks sind standardmäßig deaktiviert.

HUD-Steuerung

Standard-Tasten:

Taste	Funktion
F9	HUD ein-/ausschalten
F10	HUD-Modus wechseln
Alt + F9	Werte und Statistiken zurücksetzen

Die Tasten können in den Minecraft-Steuerungsoptionen geändert werden.

Tab-Menü Ping-Anzeige

FrameGuard kann im Tab-Menü den Ping als Zahl anzeigen.

Das Ziel ist, das Vanilla-Ping-Symbol durch eine direkte Ping-Zahl zu ersetzen, während das Tab-Menü ansonsten möglichst nah am Vanilla-Verhalten bleibt.

Der Ping wird farblich nach den Ping-Grenzwerten aus der Client-Config eingefärbt.

Grün bedeutet guter Ping.
Orange bedeutet Warnbereich.
Rot bedeutet schlechter Ping.
FPS-Control

FrameGuard kann die FPS je nach Situation begrenzen.

Typische Werte:

30 FPS im Hintergrund
60 FPS in Menüs

Ab Version 0.1.5 wurde der FPS-Limiter überarbeitet.

FrameGuard verändert nicht mehr den sichtbaren Minecraft-FPS-Slider in den Videoeinstellungen, wenn Menü- oder Hintergrund-FPS-Limits greifen.

Das bedeutet:

Menü-FPS-Limit funktioniert weiterhin.
Hintergrund-FPS-Limit funktioniert weiterhin.
Der normale FPS-Wert des Spielers bleibt erhalten.
Die Videoeinstellungen wirken nicht mehr so, als würden sie von FrameGuard überschrieben.
Im normalen Gameplay nutzt Minecraft wieder den normalen FPS-Wert des Spielers.
Performance-Profile

Serverseitige Performance-Funktionen können über Profile gesteuert werden.

Die Profile befinden sich in der Server-Config im Bereich:

[performance]

Verfügbare Profile:

Profil	Bedeutung
off	Deaktiviert die Performance-Guards
safe	Vorsichtige Optimierungen
balanced	Standard, Mittelweg zwischen Performance und Verhalten
aggressive	Stärkere Eingriffe für große Server oder extreme Situationen
Client Entity Render Guard

Der Client Entity Render Guard reduziert Rendering-Last, wenn sehr viele Entities vorhanden sind.

Wenn die Anzahl der Entities über dem eingestellten Limit liegt, kann FrameGuard entfernte Living-Entities ausblenden. Diese Entities werden dabei nicht gelöscht und auch nicht vom Server entfernt. Sie werden nur clientseitig nicht gerendert.

Standardmäßig werden Spieler nicht ausgeblendet.

Zusätzlich können geschützt werden:

benannte Entities
Boss-Entities
gezähmte Entities

Entities innerhalb der eingestellten Chunk-Distanz um den Spieler bleiben sichtbar.

Diese Funktion ist clientseitig und wird über die Client-Config gesteuert.

Server Entity Cramming Guard

Der Server Entity Cramming Guard erweitert den Schutz gegen Entity-Spam auf nichtlebende Entities.

Vanilla Entity Cramming betrifft nicht alle problematischen Entity-Arten gleich stark. FrameGuard kann deshalb zusätzliche nichtlebende Entities pro Block begrenzen.

Betroffene Entities können zum Beispiel sein:

Boote
Loren
Armor Stands
andere nichtlebende Entities

Gedroppte Items werden standardmäßig ignoriert.

TNT wird vom Entity Cramming Guard ignoriert, weil TNT vom TNT Guard separat behandelt wird.

Die Einstellung:

max_entity_cramming = 0

bedeutet, dass FrameGuard die Vanilla-Gamerule maxEntityCramming nutzt.

Wenn die Vanilla-Gamerule maxEntityCramming ebenfalls 0 ist, ist der Entity Cramming Guard aus.

Über ignored_entity_types können bestimmte Entity-Typen vom Guard ausgeschlossen werden.

XP-Orb-Merging

Ab Version 0.1.5 kann FrameGuard XP-Orbs stärker zusammenführen.

Wichtig:

FrameGuard verändert nicht, wie viel XP Mobs, Blöcke, Farmen oder andere Mods erzeugen.

Stattdessen werden bereits vorhandene XP-Orbs in einem größeren Radius zusammengeführt. Dadurch kann die Anzahl der XP-Entities deutlich reduziert werden.

Das ist besonders hilfreich bei:

Mob-Farmen
XP-Farmen
Mod-Farmen
großen XP-Drops
Servern mit vielen XP-Orbs

Wichtige Server-Config-Werte:

[performance.server.xp_orb_merge]
enabled = true
radius = 6.0
scan_interval_ticks = 20
max_value_per_orb = 32767
max_merges_per_scan = 1000
max_orbs_per_scan = 5000

max_value_per_orb ist bewusst begrenzt. FrameGuard verwendet kein echtes unendliches XP-Limit, weil extrem hohe Werte zu Kompatibilitäts- oder Speicherproblemen führen könnten.

Ground Item Merging

Ab Version 0.1.5 kann FrameGuard gedroppte Items in einem größeren Radius zusammenführen.

Diese Funktion betrifft nur Item-Entities, die am Boden liegen.

Nicht verändert werden:

Spieler-Inventare
Kisten
Container
normale Inventar-Stacklimits

Standardmäßig können Item-Stacks am Boden ungefähr bis zum Dreifachen der normalen Stackgröße zusammengeführt werden.

Beispiel:

normales Stacklimit: 64
Standard-Bodenlimit: 192

Items, die kürzlich von Spielern gedroppt wurden, werden geschützt und für eine einstellbare Zeit nicht von FrameGuard zusammengeführt.

Wichtige Server-Config-Werte:

[performance.server.ground_item_merge]
enabled = true
radius = 5.0
scan_interval_ticks = 20
stack_multiplier = 3
max_stack_size = 192
max_merges_per_scan = 1000
max_items_per_scan = 5000
player_dropped_protection_ticks = 200

player_dropped_protection_ticks = 200 entspricht ungefähr 10 Sekunden.

Item-Cleanup mit Chat-Warnung

Ab Version 0.1.5 enthält FrameGuard ein optionales Cleanup-System für herumliegende Items.

Wenn zu viele nicht geschützte Item-Entities am Boden liegen, startet FrameGuard zuerst eine Warnphase im Chat. Danach werden die betroffenen nicht geschützten Items entfernt.

Kürzlich von Spielern gedroppte Items bleiben während ihrer Schutzzeit erhalten.

Standard-Warnpunkte:

30 Sekunden
15 Sekunden
10 Sekunden
5 Sekunden
3 Sekunden
2 Sekunden
1 Sekunde

Beispielhafte Chat-Meldungen:

FrameGuard: Zu viele herumliegende Items erkannt. Nicht geschützte Item-Entities werden in 30 Sekunden aufgeräumt.
FrameGuard: Item-Aufräumung in 15 Sekunden.
FrameGuard: Item-Aufräumung in 10 Sekunden.
FrameGuard: Item-Aufräumung in 5 Sekunden.
FrameGuard: Item-Aufräumung in 3 Sekunden.
FrameGuard: Item-Aufräumung in 2 Sekunden.
FrameGuard: Item-Aufräumung in 1 Sekunde.
FrameGuard: Item-Aufräumung abgeschlossen. Entfernte nicht geschützte Item-Entities: <Anzahl>.

Wenn die Anzahl der nicht geschützten Items vor Ablauf des Countdowns wieder unter das Limit fällt, wird die Aufräumung abgebrochen.

Wichtige Server-Config-Werte:

[performance.server.ground_item_cleanup]
enabled = true
max_unprotected_items = 1000
scan_interval_ticks = 100
warning_seconds = 30
broadcast_warnings = true
warning_points_seconds = [30, 15, 10, 5, 3, 2, 1]
max_removed_per_cleanup = 0

max_removed_per_cleanup = 0 bedeutet unbegrenzt. Standardmäßig werden nach der Warnphase alle nicht geschützten Item-Entities entfernt.

Wenn ein Limit gesetzt werden soll, kann ein Wert größer als 0 eingetragen werden.

Beispiel:

max_removed_per_cleanup = 5000

Dann werden pro Cleanup maximal 5000 nicht geschützte Item-Entities entfernt.

TNT Guard

Der TNT Guard ist ein serverseitiges Performance-System gegen große TNT-Mengen.

FrameGuard verhindert, dass extrem viele TNT-Entities gleichzeitig aktiv laufen und explodieren.

Intern unterscheidet FrameGuard zwischen aktiver TNT und wartender TNT.

Aktive TNT läuft normal weiter und kann explodieren.

Wartende TNT bleibt als TNT-Entity vorhanden, wird aber eingefroren. Der Fuse-Timer wird pausiert. Wartende TNT kann unsichtbar, stumm und bewegungslos gemacht werden.

Wenn wieder aktive Slots frei sind, werden wartende TNT-Entities nach und nach aktiviert.

TNT Activation Queue

Große TNT-Ketten können extremen Lag erzeugen, weil Explosionen sehr viele TNT-Blöcke gleichzeitig zünden.

FrameGuard kann diese TNT-Blöcke abfangen und in eine Warteschlange legen. Pro Tick werden nur begrenzt viele TNT-Blöcke aktiviert.

Dadurch laufen große TNT-Ketten kontrollierter und verursachen weniger FPS- und TPS-Einbrüche.

Wichtige Server-Config-Werte:

max_active_tnt
freeze_excess_tnt
queue_exploded_tnt_blocks
max_queued_tnt_activations_per_tick
max_queued_tnt_blocks
Item-Ban-System

FrameGuard besitzt ein serverseitiges Item-Ban-System.

Damit können Admins Items bannen, auch wenn sie von anderen Mods stammen.

Alle Item-Ban-Befehle laufen unter:

/frameguard
Item-Ban-Befehle
/frameguard item ban

Bannt das Item, das der ausführende Spieler in der Hand hält. Wenn die Mainhand leer ist, wird die Offhand geprüft.

/frameguard item banlist

Zeigt alle gebannten Items an.

/frameguard item list

Alternative Anzeige der Banliste.

/frameguard item unban <item_id>

Entfernt ein Item wieder von der Banliste.

Beispiel:

/frameguard item unban minecraft:bedrock
Item-Ban Permissions

Das benötigte Permission-Level ist in der Server-Config einstellbar.

Standardmäßig ist OP-Level 3 vorgesehen.

Config-Wert:

[commands]
permission_level = 3
Was entfernt das Item-Ban-System?

Gebannte Items werden entfernt aus:

Online-Spieler-Inventaren
Enderchests
offenen Menüs
Cursor-/Carried-Stacks
gedroppten Item-Entities

Spieler können optional benachrichtigt werden, wenn ein gebanntes Item entfernt wurde.

Offline-Spieler-Inventare werden nicht direkt bearbeitet. Sobald ein Spieler wieder joint, werden gebannte Items aus seinem Inventar entfernt.

Geschlossene Kisten und Container in der Welt werden nicht global durchsucht. Das schützt die Server-Performance.

Log-Export

FrameGuard kann Logs und Diagnoseinformationen exportieren.

Befehl:

/frameguard exportlogs

Der Export wird gespeichert unter:

frameguard-exports

Der Export kann enthalten:

latest.log
debug.log
Crash-Reports
FrameGuard-Configs
gefilterte wichtige Log-Zeilen
Systeminformationen
Minecraft-/Forge- oder NeoForge-Zusammenfassung

Der Log-Export ist hilfreich, wenn Probleme an Modpack-Ersteller, Server-Admins oder den FrameGuard-Entwickler gemeldet werden sollen.

Crash-Export

FrameGuard kann bei einem Crash automatisch einen Export vorbereiten.

Die Funktion wird über die Client-Config gesteuert.

Wenn auto_export_on_crash aktiviert ist, versucht FrameGuard bei einem Crash relevante Logs automatisch zu exportieren.

Commands
Client-Befehl
/frameguard exportlogs

Erstellt einen Log- und Diagnoseexport.

Server-Befehle
/frameguard item ban
/frameguard item banlist
/frameguard item list
/frameguard item unban <item_id>

Alle Server-Befehle benötigen das in der Server-Config eingestellte Permission-Level.

Client-Config Übersicht

Pfad:

config/frameguard/frameguard-client.toml

Wichtige Bereiche:

hud_thresholds
hud_state
hud
fps_control
performance.client
performance.client.entity_render_guard
debug_hud
hud_visible
network_thresholds
session
network
crash_export
log_export
Debug-HUD Client-Config

Wichtige Werte:

[debug_hud]
resource_monitoring_enabled = true
show_ram = true
show_cpu = true
show_gpu = true
allow_system_ram_fallback = false
allow_system_cpu_fallback = false
allow_system_gpu_fallback = false
show_unavailable_as_na = true
resource_sample_interval_ms = 1000
ram_warn_percent = 80.0
ram_bad_percent = 90.0
cpu_warn_percent = 80.0
cpu_bad_percent = 95.0
gpu_warn_percent = 80.0
gpu_bad_percent = 95.0

Fallbacks sind standardmäßig deaktiviert, damit keine irreführenden systemweiten Werte angezeigt werden.

Server-Config Übersicht

Pfad:

config/frameguard/frameguard-server.toml

Wichtige Bereiche:

server
tps_sync
commands
performance
performance.server.entity_cramming_guard
performance.server.xp_orb_merge
performance.server.ground_item_merge
performance.server.ground_item_cleanup
performance.server.tnt_guard
item_ban
Häufige Fragen
Welche Version brauche ich?

Für Minecraft 1.20.1 mit Forge brauchst du:

FrameGuard 0.1.5 (Forge)

Für Minecraft 1.21.1 mit NeoForge brauchst du:

FrameGuard 0.1.5 (NeoForge)

Forge- und NeoForge-Dateien sind nicht austauschbar.

Warum steht bei TPS N/A?

TPS ist nur verfügbar, wenn der Server FrameGuard korrekt geladen hat und TPS-Sync aktiv ist.

Prüfe:

Ist FrameGuard auf dem Server installiert?
Ist TPS-Sync in der Server-Config aktiviert?
Ist der Client korrekt mit dem Server verbunden?
Muss FrameGuard auf den Server?

Für reine Client-Funktionen wie HUD, Debug-HUD, FPS-Control oder Client Entity Render Guard reicht der Client.

Für Server-Funktionen wird FrameGuard auf dem Server benötigt.

Server-Funktionen sind unter anderem:

TPS-Sync
TNT Guard
Entity Cramming Guard
XP-Orb-Merging
Ground Item Merging
Item-Cleanup
Item-Ban-System
Server-Performance-Profile
Warum steht GPU auf N/A?

FrameGuard zeigt GPU-Auslastung nur an, wenn ein zuverlässiger Minecraft-spezifischer Wert verfügbar ist.

Aktuell ist GPU häufig N/A, weil Standard-Java keine zuverlässige prozessbezogene GPU-Auslastung bereitstellt.

FrameGuard zeigt lieber N/A, statt falsche systemweite GPU-Werte als Minecraft-Wert auszugeben.

Warum explodiert TNT verzögert?

Das ist der TNT Guard.

Er verhindert, dass zu viele TNT-Entities gleichzeitig aktiv sind oder dass große TNT-Ketten in einem Tick komplett gezündet werden.

Warum werden XP-Kugeln zusammengeführt?

Das ist die XP-Orb-Optimierung.

Sie verändert nicht die XP-Menge. Sie reduziert nur die Anzahl der XP-Orb-Entities, indem XP-Orbs in einem größeren Radius zusammengeführt werden.

Warum werden Items am Boden größer gestapelt?

Das ist das Ground Item Merging.

Es betrifft nur Items am Boden und verändert keine Inventar-, Kisten- oder Container-Stacklimits.

Warum werden meine gerade gedroppten Items nicht direkt gemerged?

Items, die kürzlich von Spielern gedroppt wurden, sind für eine einstellbare Zeit geschützt.

Standardwert:

player_dropped_protection_ticks = 200

Das entspricht etwa 10 Sekunden.

Warum kommt eine Chat-Warnung wegen Item-Aufräumung?

FrameGuard hat erkannt, dass zu viele nicht geschützte Item-Entities am Boden liegen.

Nach dem Countdown werden nicht geschützte Item-Entities entfernt. Kürzlich von Spielern gedroppte Items bleiben während ihrer Schutzzeit erhalten.

Warum verschwinden Items?

Mögliche Gründe:

Ein Admin hat das Item über das Item-Ban-System gebannt.
Das Item wurde durch das Item-Cleanup-System entfernt.
Das Item wurde mit anderen gleichen Items am Boden zusammengeführt.

Prüfe bei Item-Ban:

/frameguard item banlist

Prüfe bei Item-Cleanup die Server-Config:

[performance.server.ground_item_cleanup]
Warum werden nicht alle Kisten gescannt?

FrameGuard scannt aktuell keine geschlossenen Welt-Container global. Das schützt die Server-Performance.

Gebannte Items werden entfernt, sobald sie in Online-Spieler-Inventaren, offenen Menüs oder als Drop auftauchen.

Warum wird mein FPS-Limit nicht mehr im Optionsmenü verändert?

Seit FrameGuard 0.1.5 verändert FrameGuard den sichtbaren FPS-Slider nicht mehr.

Menü- und Hintergrund-FPS werden intern begrenzt, ohne die sichtbare Minecraft-Einstellung zu überschreiben.

Empfohlene Standardwerte

Für normale Nutzung wird das Profil balanced empfohlen.

Für vorsichtige Server wird safe empfohlen.

Für extreme TNT-, XP- oder Item-Situationen kann aggressive genutzt werden.

Wenn die Performance-Guards deaktiviert werden sollen, kann off genutzt werden.

Hinweise für Modpack-Entwickler

FrameGuard eignet sich besonders für:

große Forge-Modpacks
große NeoForge-Modpacks
technische Server
öffentliche Modpack-Server
Diagnose bei FPS- und TPS-Problemen
TNT- und Entity-Spam-Schutz
XP-Farm-Optimierung
Item-Entity-Reduktion
Admin-Werkzeuge über das Item-Ban-System

Empfohlen wird:

FrameGuard auf Client und Server installieren
die passende Loader-Version verwenden
Server-Config bewusst prüfen
alte Config-Dateien beim Update auf 0.1.5 löschen oder neu generieren lassen
bei Fehlerberichten den Log-Export anfordern
Kompatibilität / bekannte Einschränkungen

Derzeit sind keine bekannten kritischen Inkompatibilitäten mit anderen Mods dokumentiert.

Interne Tests der aktuellen FrameGuard-Version 0.1.5 für Forge und NeoForge haben keine kritischen Bugs gezeigt. Getestete Umgebungen können jedoch nicht alle möglichen Modpacks, Server-Setups, Betriebssysteme, Hardware-Kombinationen oder Modloader-Konfigurationen abdecken.

Mögliche Einschränkungen:

GPU-Auslastung wird aktuell häufig als N/A angezeigt, weil kein zuverlässiger Minecraft-spezifischer GPU-Wert verfügbar ist.
Geschlossene Kisten und Welt-Container werden aus Performance-Gründen nicht global durchsucht.
Server-Funktionen benötigen FrameGuard auf dem Server.
Forge- und NeoForge-Builds sind nicht austauschbar.
Nach größeren Updates sollten alte Config-Dateien gelöscht oder neu generiert werden.

Wenn ein Problem auftritt, melde es bitte mit:

FrameGuard-Version
Minecraft-Version
Modloader und Modloader-Version
Client oder Dedicated Server
kurzer Fehlerbeschreibung
FrameGuard-Log-Export
relevanter Crash-Report, falls vorhanden
Fehler melden

FrameGuard wird aktuell alleine entwickelt. Dadurch können Fehler, Bugs oder unerwartete Probleme in einzelnen Versionen auftreten.

Wenn du einen Fehler findest, melde ihn bitte als Kommentar auf CurseForge oder über den Discord-Server.

Bitte füge bei technischen Problemen möglichst einen FrameGuard-Log-Export hinzu.

Links

CurseForge Projektseite:

[https://www.curseforge.com/minecraft/mc-mods/frameguard](https://www.curseforge.com/minecraft/mc-mods/frameguard?utm_source=chatgpt.com)

Discord Server:

https://discord.gg/hH7mPYR9vG