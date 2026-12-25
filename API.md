# Entwickler-API für FrameGuard

Die Strukturbeispiele beziehen sich auf **NeoForge 0.6.7** (Minecraft 1.21.1) und **Forge 0.6.7** (Minecraft 1.20.1). Versions- und loaderabhängige Schnittstellen sind gekennzeichnet. Die [Forge-1.16.5-Beta](Forge-1.16.5-Beta#struktur--und-lager-api-f%C3%BCr-java-8) bietet eine eigene Struktur- und Blacklist-API für Java 8.

## Einstieg in die Struktur-API

| Aufgabe | Öffentlicher Einstieg |
| --- | --- |
| Körper, Position, Geometrie, Persistenz | `FrameGuardStructureApi.world`, `blockWorld`, `StructureBlockVolume`, `FrameGuardBoxBodies` |
| Gelenke, Anker und paarweise Kontakte | `FrameGuardStructureApi.joints`, `FrameGuardWorldAnchors`, `FrameGuardBlockContacts` |
| Kräfte, Masse und Physikzeit | `FrameGuardPhysicsSteps`, `FrameGuardShipPhysics`, `FrameGuardPhysicsTime`, `FrameGuardStructureApi.materials` |
| Rumpf verbinden, prüfen und teilen | `FrameGuardShipConnections`, `FrameGuardHullPreflight`, `FrameGuardHullSections`, `FrameGuardStructureApi.topology` |
| Maschinendaten, Bindung und lokale Welt | `FrameGuardNativeSpaces`, `FrameGuardShipBlocks`, `FrameGuardShipRegions` und die Sublevel-API |
| Spielerinteraktion und Bauen | `FrameGuardShipBuilding` und die dokumentierten Schiffsinteraktionen |
| Deckkontakt und befestigte Dekorationen | `FrameGuardDecks`, `FrameGuardDeckDecorations` (moderne Ausgaben) |
| Zeit nativer Maschinenbereiche | `FrameGuardMachineTime` (moderne Ausgaben) |
| Eigentümer, Grenzen, Ladegruppen und Tickets | `FrameGuardShipLimits`, `FrameGuardShipGraph`, `FrameGuardShipTickets` |
| Baupläne, Änderung und Entfernen | `FrameGuardShipBlueprints`, `FrameGuardNativeHullEdits`, `FrameGuardShipLifecycle` |
| Abfragen und Ereignisse | `FrameGuardShipQueries`, `FrameGuardProjectileContacts`, `FrameGuardShipEvents` |
| Clientabfragen, Wasser und Licht | `FrameGuardClientStructures`, `FrameGuardClientShipQueries`, `FrameGuardWaterMasks`, `FrameGuardShipLight` |

Die Tabelle beschreibt den erweiterten NeoForge-Stand. Auf Forge stehen unter anderem Materialregeln, Kräfte, präzise Kontakte, Weltanker, Gelenke und Box-Körper zur Verfügung. Prüfe für deine Ausgabe `FrameGuardStructureApi.capabilities()`. Die Entwickler-JAR kann unter `META-INF/frameguard/` die passende Dokumentation und unter `META-INF/frameguard/examples/` Beispiele enthalten.

### Die richtige Datei einbinden

Verwende die zur Minecraft- und Loader-Version passende Entwickler-API. NeoForge 0.6.7 nutzt Java 21, Forge 0.6.7 Java 17. Die beiden separaten Entwicklerdateien heißen jeweils `frameguard-0.6.7-structure-api.jar`. Binde die passende Entwicklerdatei als Compile-only-Abhängigkeit ein, sofern sie dir separat vorliegt. Alternativ kann die zur Plattform passende unveränderte offizielle Mod-JAR als Compile-only-Abhängigkeit dienen. Die offizielle Mod-JAR gehört in die Startumgebung. Für die Blacklist-Klasse kannst du die offizielle Mod-JAR als Kompilierabhängigkeit verwenden, da die separate Struktur-API auf die Strukturpakete begrenzt ist.

### Nur die benötigten Dienste anfordern

Fordere die benötigten Dienste einmal im gemeinsamen Setup der Integrationsmod an. Die API arbeitet pro Prozess. Ein Client kann damit keine Module eines fremden Servers einschalten. Das Ergebnis zeigt aktivierte Dienste und vom Betreiber gesperrte Anforderungen. Manuelle Regeln in `[api_activation]` gelten weiter.

```java
import de.nachtvisionar.frameguard.api.structure.activation.FrameGuardFeatureRequirements;
import java.util.Set;

final class ExampleFrameGuardSetup {
    static FrameGuardFeatureRequirements.RequestResult enable() {
        return FrameGuardFeatureRequirements.requestFeatures("examplemod", Set.of(
                FrameGuardFeatureRequirements.Feature.NATIVE_MACHINE_SPACES,
                FrameGuardFeatureRequirements.Feature.STRUCTURE_SYNC));
    }
}
```

Zu den anforderbaren Diensten gehören `STRUCTURE_ENGINE`, `BLOCK_TRANSFERS`, `LOCAL_SUBLEVELS`, `STRUCTURE_SYNC`, `SHIP_BLOCK_USE`, `SHIP_INVENTORIES`, `SHIP_DECKS`, `NATIVE_MACHINE_SPACES` und `SHIP_BUILDING`. `status(modId)` und `providerStatuses()` liefern die aktuelle Prozesssicht. `REGISTERED_BUT_BLOCKED` bedeutet, dass die Anforderung bekannt ist und bei einer Betreiberänderung erneut ausgewertet werden kann. Client-only-Code bleibt im Client-Einstieg. Server- und Welt-APIs gehören auf den Serverthread der Host-Dimension.

### Einen technischen Körper anlegen

Rufe die folgende Methode auf dem **Serverthread** auf. Deine Integration erzeugt die UUID einmal und speichert sie für spätere Zugriffe. Das Beispiel legt einen leeren Körper an und gibt ihm einen Impuls. Für eine sichtbare Konstruktion braucht er anschließend einen Blockbestand.

```java
import de.nachtvisionar.frameguard.api.structure.*;
import net.minecraft.server.level.ServerLevel;
import java.util.Optional;
import java.util.UUID;

final class ShipBodies {
    static Optional<StructureSnapshot> createBody(ServerLevel level, UUID id) {
        return FrameGuardStructureApi.world(level).flatMap(world -> {
            var pose = new StructurePose(new StructureVector(0, 100, 0),
                                         StructureRotation.IDENTITY);
            world.create(new StructureDefinition(id, "examplemod", pose, 100, 100, 0));
            world.applyImpulse(id, new StructureVector(100, 0, 0));
            return world.find(id);
        });
    }
}
```

Übernimm Blöcke mit `FrameGuardTransferApi.assemble(level, id, positions, origin)`. Voraussetzung sind ein vorhandener leerer Körper und eine zulässige Blockauswahl. Mit `FrameGuardTransferApi.restoreBlocks(level, id, destination)` gibst du die Blöcke an freien Zielzellen zurück. Beide Methoden liegen im Paket `api.structure.transfer` und können eine `IOException` melden. Bei einem fehlgeschlagenen Transfer erst Diagnose und Wiederherstellungsstatus prüfen, bevor das Add-on selbst Weltblöcke verändert. [Transfer-Ausnahmen](Blacklist)

### Maschinen an Bord anbinden

1. Prüfe die Blockauswahl, die geladene Umgebung und die Betreibergrenzen beispielsweise mit `FrameGuardHullPreflight.check`. Der Vorabtest reserviert noch keinen Rumpf. Reserviere über die Strukturwelt, bevor du Quellblöcke bewegst.
2. Halte Host-Dimension, Schiffs-UUID und schiffslokale Position getrennt. Nutze `FrameGuardNativeSpaces.binding` und `ownerAt`, um die zugehörige persistente Zuordnung aufzulösen. Halte eine Hardware- oder Weltreferenz nur so lange, wie ihr dokumentierter Lebenszyklus gilt.
3. Verwende für Maschinen den vorgesehenen nativen Bereich oder die dokumentierten lokalen Ausführungsschnittstellen. Registriere übertragbare Mod-Blockfamilien gezielt und teste Ticker, Inventare, Nachbarn und eigene Weltbezüge. Für private Daten wie Maschinen-NBT entscheidet der Server über Zugriff, Kopie und Speicherung.
4. Verarbeite Spieleraktionen über die vorgesehenen Berechtigungsprüfungen. Client-Zielstrahlen gelten für die Darstellung und Bedienung. Der Server prüft autoritative Reichweite, Blockzustand und Zugriff. Löse Integrationseinträge, Tickets und eigene Verweise bei Schlafen, Entladen oder Entfernen entsprechend der jeweiligen API.

### Deckkontakt und Hängedekoration

In Forge 1.20.1 und NeoForge bieten die Fähigkeiten `DECK_RIDER_LIFECYCLE` und `DECK_DECORATIONS` die Unterstützung für den gespeicherten Deckbezug von Passagieren, Bodenobjekte sowie Bilderrahmen und Gemälde. Prüfe beides über `FrameGuardStructureApi.capabilities()`.

`FrameGuardDecks.contact(entity)` liefert optional die Schiffs-UUID, lokale Fußposition und weltbezogene Geschwindigkeit des Kontaktpunkts. `FrameGuardDecks.standingOn(livingEntity)` ermittelt das aktuell getragene Schiff. Mit `FrameGuardDecks.registerGroundRider(entityType)` können Integrationen geeignete weitere registrierte Entity-Typen im gemeinsamen Setup anmelden. Die Deckregeln des Servers gelten weiterhin.

`FrameGuardDeckDecorations.attach` befestigt eine vorhandene Hänge-Entity serverseitig an einer lokalen Rumpfposition und Seite. Die aufzurufende Integration ist für normale Platzierungsberechtigungen und das Erzeugen der Entity verantwortlich. Pro Befestigungsfläche und Seite kann eine Dekoration montiert werden. Bei größerer Dekoration kann die `Mount`-Überladung eine genaue lokale Mitte übergeben. `mount(entity)` liefert den gespeicherten Anker; `detach(host, entity)` gibt die Entity an ihrer aktuellen Weltposition an Vanilla zurück. Alle Weltzugriffe gehören auf den Serverthread.

```java
import de.nachtvisionar.frameguard.api.structure.FrameGuardStructureApi;
import de.nachtvisionar.frameguard.api.structure.passengers.FrameGuardDeckDecorations;
import net.minecraft.core.BlockPos;
import net.minecraft.core.Direction;
import net.minecraft.server.level.ServerLevel;
import net.minecraft.world.entity.decoration.HangingEntity;
import java.util.UUID;

static boolean attachToHull(ServerLevel host, HangingEntity decoration,
                            UUID shipId, BlockPos localSupport, Direction face) {
    return FrameGuardStructureApi.capabilities().contains(
               FrameGuardStructureApi.Capability.DECK_DECORATIONS)
        && FrameGuardDeckDecorations.attach(host, decoration, shipId, localSupport, face);
}
```

Der Rückgabewert beschreibt, ob FrameGuard die Befestigung übernommen hat. Im Spiel werden gespeicherte Befestigungen mit dem Schiff bewegt und aktualisiert. Die [Deckkonfiguration](Konfiguration#schiffe-und-funktionsfreigaben) kann diese Dienste einschränken. Auf Forge 1.16.5 stehen zwar physische Körper und deren Zeitsteuerung bereit, die vollständige Deck-Lebenszyklus- und Maschinenraum-API der modernen Ausgaben gehört nicht zum aktuellen Beta-Umfang.

### Interaktion, Anzeige und Datenimport

| Ziel | Öffentliche Schnittstelle |
| --- | --- |
| Menü für eine Block- und Maschinenfamilie bereitstellen | `FrameGuardShipMachines.register(namespace, blockFamily, machineType, menuFactory)` |
| Zugriffsregeln für Platzieren und Abbauen an Bord registrieren | `FrameGuardShipBuilding.register(modId, (click, action) -> ...)`; die Integration prüft z. B. die Crewzugehörigkeit von `click.player()`. |
| Auf dem Client den getroffenen Schiffblock für ein Overlay lesen | `FrameGuardClientStructures.targetedBlock()` liefert ein `Optional<ClientStructureHit>`. Nur im clientseitigen Code verwenden. |
| Zwei bestehende Körper verbinden | `FrameGuardStructureApi.joints(level)` liefert Zugriff auf das Gelenksystem für Stangen, Seile oder Kugelgelenke. |
| Daten eines unterstützten Sable-Rumpfs übernehmen | Auf einer Kopie der Quelldatei mit `FrameGuardShipImport.occupiedSlots(path)` und `readSableRecord(path, slot)` den Eintrag auswählen, mit `decodeSableHull(record, layout)` umwandeln und am Serverthread über `FrameGuardStructureApi.importer(level)` importieren. Für private Maschinendaten kann die Integration einen `MachineConverter` übergeben. |

Eine bestehende Schiffsmod muss FrameGuard ausdrücklich über ein Add-on oder eine eigene Integration ansprechen. Für die Verwaltung der beiden Schiffstypen findest du die Befehle auf der Server-Seite. [Serverbetrieb](Serverbetrieb)

**Erweiterte NeoForge-Schnittstellen für Maschinen und Integrationen**

**Kontakte, Rückstoß und Gelenke.** `FrameGuardBlockContacts` liefert Kontaktnormale, Kontaktpunkt und relative Geschwindigkeit einschließlich Drehung und erlaubt eine tangentiale Kontaktantwort. Nutze `watchResolved` für tatsächlich aufgelöste Kontakte. Plane dauerhafte Änderungen aus einem Beobachter für einen späteren Serverdurchlauf ein. `FrameGuardWorldAnchors` verbindet einen Körper mit einem festen Weltpunkt und hat eigene Gelände-Kontaktregeln. `FrameGuardProjectileContacts.sweep` prüft einen Punktpfad gegen bewegte Schiffsblöcke. Der Adapter entscheidet über Projektilschaden und wendet die ausgewählte Antwort an.

**Topologie, Ereignisse und Fahrzustand.** Verbindungen aus `FrameGuardShipConnections` überbrücken Luft zwischen belegten Zellen. Teilungsereignisse liefern alte und neue UUID und versetzte Zellen. Mit `FrameGuardShipEvents.enable(modId)` schaltest du die Ereignisse für deine Integration frei. Listener am NeoForge-Event-Bus können `ContainerReady`, `ShipTick`, Physikphasen, `BlocksChanged` und Lebenszyklus beobachten. Verwende für dieselbe Kraft entweder den geeigneten Ereignisweg oder den direkten Physikrückruf, damit sie einmal wirkt. Binde Physikgriffe nach Austausch eines Schiffs neu.

**Ladeansprüche und Maschinenabfragen.** `FrameGuardShipTickets.retain` hält sitzungsgebundene Host- oder Maschinenchunks pro Besitzer. `retainClaim` speichert einen Anspruch für die spätere Wiederherstellung und kann verbundene Schiffe berücksichtigen. Verwende `held`, `heldClaim` und die Freigabeoperationen für den tatsächlichen Zustand. `FrameGuardShipGraph` unterscheidet physische Verbindungen von registrierten Ladeabhängigkeiten. `FrameGuardShipRegions` trennt Hostchunks, reservierte Maschinenchunks und ungenutzten Maschinenraum. Virtuelle Karten- oder Plotkoordinaten verwaltet der Adapter selbst.

**Baupläne und Entfernen.** `FrameGuardShipBlueprints` kann Rumpf, Maschinenzustände und verfügbare lokale Tickdaten aufnehmen. Speichere Baupläne mit Maschineninventaren nur in dafür vorgesehenem Serverspeicher. Verarbeite Platzierung und Landung über die transaktionalen APIs. `FrameGuardShipLifecycle.removeOwned` räumt die registrierten Strukturdaten auf. Verknüpfungen zu fremden Mods und Berechtigungen bleiben Aufgabe der Integration.

**Rumpfänderungen über mehrere Ticks.** Prüfe `NATIVE_HULL_EDITS`, öffne den Maschinenbereich und beginne mit `FrameGuardNativeHullEdits.begin(host, ship, owner)`. `setBlock` bereitet Position und Zustand vor. Bis zum Commit läuft die automatische Teilung für diesen Rumpf pausiert. `commit` übernimmt neue Geometrie, Kollision und Masseneigenschaften. Ein offener Vorgang kann über `close` verworfen werden. `FrameGuardShipConnections.permitsAutomaticSplit` meldet, ob der Adapter gerade teilen darf.

**Maschinenzeit und Physikzeit.** Prüfe `NATIVE_MACHINE_TIME` beziehungsweise `OWNED_BODY_PHYSICS_TIME`. `FrameGuardMachineTime.pause` hält für den eigenen Besitzer den nativen Maschinenraum an. Dazu gehören Blockentitäts-, Block-, Flüssigkeits- und Zufallsticks sowie eingereihte Vanilla-Blockereignisse. Beim Fortsetzen behalten geplante Ticks ihre Restlaufzeit. Andere beteiligte Besitzer können unabhängig eine Pause halten. Die Physikzeit steuert separat Bewegung und Integration. Die Skala reicht von `0` (Pause bei erhaltenem Impuls) bis `4`, wobei `1` die normale Rate ist. Die besitzerbezogene `setScale(host, owner, bodies, 1)` gibt nur die eigene Anforderung frei. `effectiveScale(host, ship)` liefert die aktuell wirksame Rate. Bei verbundenen Körpern wird der langsamste ausdrückliche Wert wirksam. `FrameGuardMachineTime.state(host, ship)` liefert optional den Zustand des geöffneten Maschinenbereichs einschließlich eigener Pause-Anforderungen und aktiver Rumpfänderungen. Maschinen- und Physikzeit gelten für die jeweilige Sitzung beziehungsweise den geöffneten Bereich.

```java
import de.nachtvisionar.frameguard.api.structure.physics.FrameGuardPhysicsTime;
import de.nachtvisionar.frameguard.api.structure.sublevel.FrameGuardMachineTime;
import java.util.List;
import java.util.UUID;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.server.level.ServerLevel;

final class ExampleShipPause {
    private static final ResourceLocation OWNER =
            ResourceLocation.fromNamespaceAndPath("examplemod", "ship_pause");

    static void pause(ServerLevel host, UUID ship) {
        FrameGuardMachineTime.pause(host, ship, OWNER);
        FrameGuardPhysicsTime.setScale(host, OWNER, List.of(ship), 0);
    }

    static void resume(ServerLevel host, UUID ship) {
        FrameGuardMachineTime.resume(host, ship, OWNER);
        FrameGuardPhysicsTime.setScale(host, OWNER, List.of(ship), 1);
    }
}
```

**Wasser und Licht.** `FrameGuardWaterMasks` liefert bewegliche Ausschlussmasken für darzustellendes Wasser. Sie verändern weder Flüssigkeits-Ticks noch Auftrieb. Andere Renderer müssen die Maskendaten in ihrem eigenen Wasserpass auswerten. `FrameGuardShipLight.sample` liefert verfügbares Himmels- und Blocklicht in Vanilla-Einheiten. Fehlt ein Ergebnis, verwende die eigene Standarddarstellung. Führe diese Abfragen auf dem Clientthread aus.

Weiterführende Referenzen in der passenden API-JAR sind `FAB_API_063_DE.md`, `FAB_API_014_DE.md`, `FAB_API_NATIVE_DE.md`, `STRUCTURE_API.md` und `SUBLEVEL_API.md`. Prüfe den tatsächlichen Einsatz mit dem jeweiligen Adapter und den Originalmods. Der FrameGuard-Release-Test deckt die dokumentierten FrameGuard-Schnittstellen ab und ersetzt keine Abnahme jedes Add-ons.

### Kontakte, Gelenke und Kräfte auf Forge 1.20.1

`FrameGuardBlockContacts.register` registriert eine Kontaktantwort für einen Blocktyp. `registerResponse` beobachtet mögliche Kontakte in der Dimension einschließlich eigenständiger Box-Körper. Der Kontakt enthält Weltpunkt, optionale Normale und relative Geschwindigkeit am Punkt einschließlich Rotation. `normalImpactSpeed()` liefert die Annäherungsgeschwindigkeit entlang der Kontaktnormalen.

Ein Rückruf kann die Standardantwort belassen, ignorieren, halten oder mit `FrameGuardBlockContacts.slide(tangentVelocity)` eine tangentiale Geschwindigkeit vorgeben. Die Koeffizienten für Reibung und Rückprall betreffen die unterstützte Gelände-Kontaktantwort. Für Aktionen nach einer bestätigten Auflösung verwende `watchResolved`. Plane dauerhafte Weltänderungen aus einem Beobachter für einen späteren Serverdurchlauf ein. Entferne deine Registrierung beim Ende der Integration mit der entsprechenden `unregister`- oder `unwatchResolved`-Methode.

`FrameGuardShipPhysics.bind(level, shipId)` liefert für die Lebenszeit des Schiffs einen Physikgriff. Beispiel auf dem Serverthread für einen Impuls an einer Weltposition.

```java
import de.nachtvisionar.frameguard.api.structure.StructureVector;
import de.nachtvisionar.frameguard.api.structure.physics.FrameGuardShipPhysics;
import net.minecraft.server.level.ServerLevel;
import java.util.UUID;

final class ShipKick {
    static void apply(ServerLevel level, UUID shipId, StructureVector worldPoint) {
        FrameGuardShipPhysics.bind(level, shipId).ifPresent(handle ->
                handle.impulseAt(worldPoint, new StructureVector(0, 0.5, 0)));
    }
}
```

`FrameGuardStructureApi.joints(level)` öffnet die Gelenkverwaltung. Feste Gelenke, Scharniere und Gelenke mit sechs Freiheitsgraden unterstützen Achsgrenzen und geeignete Motoren. `FrameGuardWorldAnchors` verwaltet feste Anker und Geländekontaktregeln. `FrameGuardBoxBodies` verwaltet eigenständige Box-Körper. Gelenke, Anker und Box-Körper werden mit der Welt gespeichert.

### Wasserauftrieb für Rumpfmaterialien

Melde Verdrängungsvolumen und Auftriebsfaktor über ein Rumpfmaterial in `FrameGuardStructureApi.materials(level)`. Beide Werte müssen positiv sein, damit die Zelle zum Auftrieb beiträgt. Die Berechnung verwendet den eingetauchten Anteil in bereits geladenem Wasser, die konfigurierte Wasserdichte und die Schwerkraft der Dimension. Die Kraft kann um den Massenschwerpunkt drehen. `FrameGuardStructureApi.dimensionPhysics(level)` liefert auf dem Serverthread das aktive Dimensionsprofil. [Server-Konfiguration](Konfiguration#server-einstellungen)

### Schiffsgeräusche und Partikel

Seit 0.6.4 können Integrationen in beiden modernen Ausgaben einmalige Effekte an der aktuellen Weltposition eines Schiffspunkts erzeugen. Prüfe `FrameGuardStructureApi.Capability.SHIP_POSITIONAL_EFFECTS` und rufe `de.nachtvisionar.frameguard.api.structure.effects.FrameGuardShipEffects` auf dem Serverthread auf. Gib die Serverwelt des Schiffs, dessen UUID und einen Punkt relativ zum Schiff an.

```java
var localPoint = new StructureVector(2.5, 1.2, 0.5);
boolean played = FrameGuardShipEffects.sound(
        hostLevel, shipId, localPoint, soundHolder, SoundSource.BLOCKS, 0.7F, 1.0F);
int recipients = FrameGuardShipEffects.particles(
        hostLevel, shipId, localPoint, ParticleTypes.SMOKE,
        6, new StructureVector(0.15, 0.10, 0.15), 0.02);
```

`soundHolder` ist ein `Holder<SoundEvent>`. `played` meldet, ob der Geräuschaufruf angenommen wurde. Bei Partikeln liefert die Methode die Anzahl der Empfänger. Eine positive Partikelanzahl verwendet die angegebenen Streuungswerte entlang der Weltachsen. Mit `count = 0` wird ein gerichteter Partikel mit schiffslokaler Richtung ausgelöst. Die Aufrufe verwenden Vanilla-Effekte. Betreiber können das Effektmodul und seine Budgets über `[structure_engine.effects]` einstellen.

## Kompatibilitätsausnahmen mit der Blacklist-API

`de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi` erlaubt kompatibilitätsbezogene Laufzeitausnahmen pro Mod-ID. Registriere sie auf der betroffenen Seite. Die Registrierung schreibt keine TOML und gilt in der laufenden Installation. Betreiber können sie über `[api]` in der lokalen Blacklist sperren.

## Abhängigkeit optional halten

Falls FrameGuard optional ist, prüfe zuerst mit der `ModList` deines Loaders `isLoaded("frameguard")`. Rufe die Anbindung danach in einer separaten Klasse auf. Klassen und Methodensignaturen, die der Loader auch ohne FrameGuard lädt, dürfen keine FrameGuard-Typen voraussetzen. Teste mit Mod, ohne Mod und mit einer älteren unterstützten Datei. Wenn die gesamte eigene Mod das Framework voraussetzt, deklariere die passende Laufzeitabhängigkeit in den Loader-Metadaten.

`FrameGuardStructureApi.capabilities()` beschreibt die Fähigkeiten des geladenen Builds. `world(level)` kann leer sein, wenn der Dienst in dieser Welt nicht bereit oder gesperrt ist. Prüfe Fähigkeiten, bevor du neue APIs aufrufst. Die Bezeichnung `0.6.3` allein reicht bei früheren Builds derselben Versionsnummer nicht aus. Vergleiche bei Unterstützung älterer Builds Capability-Namen, bevor eine Klasse geladen wird, die deren neuere API-Typen referenziert.

Plane für Client-Server-Funktionen ein eigenes kompatibles Protokoll und einen Rückfall für die fehlende Gegenstelle. Prüfe vor dem Senden, ob die Gegenseite den Kanal unterstützt. Ein inkompatibles neues Nachrichtenformat benötigt eine eigene Kanal-ID, damit ältere gemeinsame Funktionen erhalten bleiben können. Die FrameGuard-Version, ein HUD-Status oder die bloße Installation des Mods sind dafür keine ausreichende Freigabe. Berechtigungen und Weltänderungen bleiben serverseitig.

### Forge 1.20.1 mit ForgeGradle

Für ForgeGradle verwende das Forge-Artefakt und den zum Projekt passenden Abhängigkeitsweg. Wenn die vollständige Spiel-JAR im Entwicklungsprofil geladen wird, verwende die von ForgeGradle vorgesehene Deobf-Abhängigkeit. [ForgeGradle](https://docs.minecraftforge.net/en/fg-6.x/dependencies/) · [NeoForge ModDev](https://docs.neoforged.net/docs/1.21.1/gettingstarted/)

### NeoForge 1.21.1 mit ModDevGradle

```groovy
// NeoForge 1.21.1 mit ModDevGradle, die Datei liegt lokal im Projekt unter libs/.
dependencies {
    compileOnly files('libs/frameguard-0.6.7-structure-api.jar')
}
```

## Blacklist-Beispiel für Forge und NeoForge

Weitere Einstiege sind `registerAlwaysRenderedBlockEntity`, `registerAlwaysVisibleParticle`, `registerNonOccludingBlock`, `registerProtectedGroundItem`, `registerItemBanExemption`, `registerStorageProtectedBlockEntity`, `registerProtectedTntEntity`, `registerNeverScannedPath` und `registerNeverExportedPath`. Verwende möglichst enge Regeln. `ADDED` und `ALREADY_REGISTERED` bestätigen die Registrierung. `API_DISABLED`, `MOD_NOT_ALLOWED`, `INVALID_MOD_ID` und `INVALID_VALUE` erklären abgelehnte Anfragen. Behandle sie als Hinweise für die Integration. Teste auch mit deaktivierter API und prüfe, ob deine Mod dann weiterhin sinnvoll startet.

Die folgende optionale Bridge verwendet die Blacklist-Methoden, die bereits ab 0.4.1 verfügbar sind. Eine optionale Bridge für die Struktur-API muss den für ihre verwendeten Funktionen passenden Build voraussetzen.

Registriere den Handler beim Aufbau deiner Mod am **Mod-Eventbus**, zum Beispiel mit `modBus.addListener(FrameGuardHook::onCommonSetup)`. Wähle die zwei Imports für deinen Loader. Die Registrierung ist klein, einmalig und eignet sich für Common Setup.

```java
package examplemod.compat;

// Forge 1.20.1:
import net.minecraftforge.fml.ModList;
import net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent;
// Für NeoForge 1.21.1 die beiden Forge-Imports durch diese ersetzen:
// import net.neoforged.fml.ModList;
// import net.neoforged.fml.event.lifecycle.FMLCommonSetupEvent;

import org.apache.maven.artifact.versioning.ComparableVersion;

public final class FrameGuardHook {
    private static final ComparableVersion MIN_API = new ComparableVersion("0.4.1");

    private FrameGuardHook() {}

    public static void onCommonSetup(FMLCommonSetupEvent event) {
        var file = ModList.get().getModFileById("frameguard");
        if (file == null) {
            return;
        }

        boolean supported = file.getMods().stream()
                .filter(info -> "frameguard".equals(info.getModId()))
                .map(info -> new ComparableVersion(info.getVersion().toString()))
                .anyMatch(version -> version.compareTo(MIN_API) >= 0);
        if (supported) {
            event.enqueueWork(FrameGuardBridge::register);
        }
    }
}
```

Kopiere die Bridge in eine **eigene** Datei. Ersetze `examplemod` und alle Beispiel-IDs durch deine echten Registry-IDs. Registriere nur Regeln, die deine Mod tatsächlich braucht.

```java
package examplemod.compat;

import de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi;
import de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi.RegistrationResult;

final class FrameGuardBridge {
    private static final String MOD_ID = "examplemod";
    private static final System.Logger LOG = System.getLogger(MOD_ID);

    private FrameGuardBridge() {}

    static void register() {
        report("ship",
                FrameGuardBlacklistApi.registerAlwaysRenderedEntity(MOD_ID, "examplemod:ship"));
        report("display",
                FrameGuardBlacklistApi.registerAlwaysRenderedBlockEntity(MOD_ID, "examplemod:display"));
        report("signal",
                FrameGuardBlacklistApi.registerAlwaysVisibleParticle(MOD_ID, "examplemod:signal"));
        report("critical drop",
                FrameGuardBlacklistApi.registerProtectedGroundItem(MOD_ID, "examplemod:critical_drop"));
        report("private report analysis",
                FrameGuardBlacklistApi.registerNeverScannedPath(MOD_ID, "crash-reports/private-*.txt"));
        report("private report export",
                FrameGuardBlacklistApi.registerNeverExportedPath(MOD_ID, "crash-reports/private-*.txt"));
    }

    private static void report(String rule, RegistrationResult result) {
        switch (result) {
            case ADDED, ALREADY_REGISTERED -> { }
            case API_DISABLED, MOD_NOT_ALLOWED ->
                    LOG.log(System.Logger.Level.DEBUG, "FrameGuard policy rejected {0}: {1}", rule, result);
            case INVALID_MOD_ID, INVALID_VALUE ->
                    LOG.log(System.Logger.Level.WARNING, "Invalid FrameGuard rule {0}: {1}", rule, result);
        }
    }
}
```

Eine Common-Setup-Registrierung läuft in jeder Installation, in der deine Mod und FrameGuard zusammen installiert sind. Eine Regel für Clientdarstellung wirkt im Clientprozess. Eine Regel für Cleanup oder Item-Banns wirkt im Serverprozess. Bei einem getrennten Client und Server werden Ausnahmen nicht übertragen. In Einzelspielerwelten teilen sich Client und integrierter Server den Prozess. Registriere nur einmal beim Laden, statt bei jedem Tick oder Spielerbeitritt.

Der Mindestversionscheck in diesem Beispiel überspringt ältere Builds. Teste jede spätere FrameGuard-Version, die du offiziell unterstützen möchtest.

## Registrierungen und Geltungsbereich

Alle folgenden Methoden erwarten als ersten Parameter deine Mod-ID (`String`) und geben `RegistrationResult` zurück. Die ID-basierten Methoden bieten für den zweiten Parameter sowohl `String` als auch `ResourceLocation`. Bei Namespace und Pfad wird als zweiter Parameter ein `String` erwartet.

| Methode | Zweiter Parameter | Wirkung |
| --- | --- | --- |
| `registerIgnoredNamespace` | Namespace, z. B. `examplemod` | Inhalte mit diesem Namespace in angebundenen ID-basierten Systemen ausnehmen. Der bekannte Besitzer eines dauerhaften Mod-Chunk-Tickets kann ebenfalls geschützt werden. |
| `registerIgnoredDimension` | Dimensions-ID | Dimension von angebundenen Serveroptimierungen, Chunk-Diagnosen und ausgewählten Clientprüfungen ausnehmen. |
| `registerGloballyProtectedItem` | Item-ID | Item von den angebundenen FrameGuard-Item-Systemen ausnehmen. |
| `registerAlwaysRenderedEntity` | Entity-Typ-ID | Entity-Typ vor FrameGuards Entity Render Guard und Wandverdeckung schützen. |
| `registerCrammingProtectedEntity` | Entity-Typ-ID | Entity-Typ vor dem FrameGuard Cramming Guard schützen. |
| `registerMobStackingProtectedEntity` | Entity-Typ-ID | Typ von FrameGuards Mob-Stapeln ausnehmen. |
| `registerAlwaysRenderedBlockEntity` | Block-Entity-Typ-ID | Block-Entity-Typ von der Wandverdeckung ausnehmen. |
| `registerAlwaysVisibleParticle` | Partikeltyp-ID | Partikeltyp vom dekorativen Budget ausnehmen. `minecraft:smoke` ist zugleich die Ausnahme für FrameGuards TNT-Rauchbudget. |
| `registerNonOccludingBlock` | Block-ID | Blocktyp aus der Prüfung möglicher undurchsichtiger Wände ausschließen. |
| `registerProtectedGroundItem` | Item-ID | Item vor Boden-Merge, Cleanup und zusätzlicher Explosionsdrop-Bündelung schützen. |
| `registerItemBanExemption` | Item-ID | Item vom Item-Ban-System ausnehmen. |
| `registerStorageProtectedBlockEntity` | Block-Entity-Typ-ID | Typ von unterstütztem statischem Truhenrendering, Trichteroptimierung und Wandverdeckung ausnehmen. |
| `registerStaticFrameProtectedItem` | Item-ID | Itemrahmen mit diesem Inhalt auf dem normalen Renderer belassen. |
| `registerProtectedTntEntity` | Entity-Typ-ID der Explosionsquelle | Quelle von den neueren TNT-Optimierungen, der Drop-Bündelung und der Rauchreduktion ausnehmen. Der getrennte Legacy-Zündungs-Guard hat eigene Regeln. |
| `registerNeverScannedPath` | Relatives Pfadmuster | Quelle von der Analyse ausschließen. |
| `registerNeverExportedPath` | Relatives Pfadmuster | Quelle vollständig aus dem Diagnosearchiv ausschließen. |

Für Pfadregeln verwende relative Muster bis 512 Zeichen ohne Laufwerksangabe und ohne `..`. `*`, `**` und `?` sind Platzhalter. Für Dateien, die bereits bei einem früh nachgeholten Crash-Export geschützt sein sollen, braucht der Betreiber eine manuelle Blacklist-Regel. [Pfadmuster und Datenschutz](Blacklist)

### Rückgabewerte

| Wert | Bedeutung |
| --- | --- |
| `ADDED` | Die neue Regel wurde für diesen Prozess registriert. |
| `ALREADY_REGISTERED` | Dieselbe Regel desselben Besitzers war bereits vorhanden. |
| `API_DISABLED` | Die Installation erlaubt aktuell keine automatischen Einträge. |
| `MOD_NOT_ALLOWED` | Die Mod-ID fällt nicht unter die aktuelle Freigabe oder wurde gesperrt. |
| `INVALID_MOD_ID` | Die Mod-ID ist ungültig. Nach Normalisierung verlangt die API 2 bis 64 Zeichen, einen Buchstaben am Anfang und danach Kleinbuchstaben, Ziffern oder Unterstriche. |
| `INVALID_VALUE` | Namespace, Registry-ID oder Pfadmuster hat kein zulässiges Format. Eine syntaktisch gültige ID kann trotzdem unregistriert sein. Prüfe die echte Registry-ID. |

### Abfragen und Nutzerkontrolle

- `isRegistrationAllowed(String modId)` prüft die aktuelle API-Freigabe. Das Ergebnis ersetzt die Rückgabewertprüfung der eigentlichen Registrierung nicht.
- `getActiveRegistrationCount(String modId)` zählt aktuell wirksame Einträge dieses Besitzers. Bei gesperrtem Zugriff ist die Zahl null.
- `isNamespaceIgnoredByRegistration(String namespace)` prüft aktive Namespace-Registrierungen. Die weiteren Abfragen nach API-Einträgen sind unten gruppiert. Ihr Ergebnis berücksichtigt API-Regeln. Manuelle TOML-Einträge und die vollständige Entscheidung eines Optimierers werden separat verarbeitet.

| Parameter | Weitere öffentliche Abfragen |
| --- | --- |
| `ResourceLocation` | `isDimensionProtectedByRegistration`, `isItemGloballyProtectedByRegistration`, `isEntityAlwaysRenderedByRegistration`, `isEntityCrammingProtectedByRegistration` |
| `ResourceLocation` | `isBlockEntityAlwaysRenderedByRegistration`, `isParticleAlwaysVisibleByRegistration`, `isBlockNonOccludingByRegistration` |
| `ResourceLocation` | `isGroundItemProtectedByRegistration`, `isItemBanExemptByRegistration`, `isStorageBlockEntityProtectedByRegistration`, `isStaticFrameItemProtectedByRegistration`, `isTntProtectedByRegistration` |
| `String` | `isLogScanBlockedByRegistration`, `isLogExportBlockedByRegistration` |

Die Registrierungen leben im laufenden Prozess und werden nach einem Neustart erneut gesetzt. Die API schreibt keine TOML-Datei. FrameGuard prüft die Nutzerfreigabe beim Registrieren und bei der Verwendung der Einträge. Die übergebene Mod-ID dient dieser Zuordnung. Die Integration ist kooperativ und bietet keine Sicherheitsgrenze zwischen Mods desselben Prozesses.

## Testfälle für die Blacklist-Integration

1. Starte deine Mod allein. Die optionale Bridge darf dabei keine fehlende API-Klasse laden.
2. Wiederhole den Test mit FrameGuard 0.6.7 auf Forge und NeoForge, soweit du beide anbietest. Prüfe die richtige Seite und vergleiche das Verhalten mit und ohne die einzelne Regel.
3. Setze im Testprofil `[api].allow_mod_registrations = false`. Deine Mod muss normal weiterlaufen und die Laufzeit-Ausnahme darf nicht greifen.
4. Teste danach erlaubte und gesperrte Mod-IDs sowie dieselbe Registrierung zweimal. Erwarte `ADDED` beim ersten erlaubten Aufruf und `ALREADY_REGISTERED` beim zweiten.
5. Kontrolliere die Registry-ID und den tatsächlich verwendeten Renderer oder das betroffene Server-System. Eine wirksame API-Regel ändert nur das FrameGuard-Verhalten ihres jeweiligen Bereichs.
6. Starte neu und prüfe, ob die Regeln erneut registriert werden. Teste vertrauliche Diagnosepfade getrennt und sichere sie bei Bedarf zusätzlich in der manuellen Blacklist.

Für eine Strukturintegration zusätzlich eine gesperrte Funktionsanforderung, Speichern und Wiederladen eines beladenen Schiffs sowie zwei Spieler am selben Inventar prüfen.

[Blacklist für Betreiber](Blacklist) · [Konfiguration](Konfiguration) · [Zur Startseite](Home)
