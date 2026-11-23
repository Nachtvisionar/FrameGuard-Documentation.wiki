# Entwickler-API für FrameGuard 0.6.0

FrameGuard bietet auf **Forge 1.20.1** und **NeoForge 1.21.1** zwei öffentliche Java-Schnittstellen. Mit der **Blacklist-API** kann eine Kompatibilitätsmod bestimmte Inhalte von Optimierungen oder Diagnoseexporten ausnehmen. Die **experimentelle Struktur-API** gibt Integrationen die Bausteine für bewegliche Konstruktionen, Maschinenbetrieb, Interaktion und Darstellung. Ein Add-on legt fest, wie Spieler ein Schiff erstellen, steuern und wem Aktionen an Bord erlaubt sind.

## Einstieg in die Struktur-API

### Die richtige Datei einbinden

Verwende die `frameguard-0.6.0-structure-api.jar` aus dem **zur Zielplattform gehörenden Release-Paket**. Die API-Dateien beider Loader tragen denselben Namen. Lege im Entwicklungsprojekt die passende Datei unter `libs/` ab. Für den Spieltest gehört die vollständige FrameGuard-Mod derselben Edition in die Testinstanz. Die API-JAR dient nur zum Kompilieren.

```groovy
dependencies {
    compileOnly files('libs/frameguard-0.6.0-structure-api.jar')
}
```

Der Einstiegspunkt ist `de.nachtvisionar.frameguard.api.structure.FrameGuardStructureApi`. In 0.6.0 hat `API_VERSION` den Wert `1`. Beide API-JARs enthalten unter `META-INF/frameguard/` die Dateien `STRUCTURE_API.md`, `SUBLEVEL_API.md` und `STRUCTURE_API_USAGE.txt`. In der NeoForge-API-JAR liegen zusätzlich sechs Java-Beispiele unter `META-INF/frameguard/examples/`. Die Nutzungserlaubnis umfasst eigene Add-ons und Kompatibilitätsadapter. Diese dürfen FrameGuard als Pflichtabhängigkeit deklarieren. Die Laufzeit wird separat bezogen.

### Nur die benötigten Dienste anfordern

Das folgende Beispiel gehört in die Integrationsklasse deiner Mod. Rufe `ShipIntegration.register()` einmal im gemeinsamen Mod-Setup auf jeder Seite auf, auf der die Integration installiert ist. Ersetze `examplemod` durch deine Mod-ID. Das Beispiel benötigt ausschließlich die technische Struktur-Engine.

```java
import de.nachtvisionar.frameguard.api.structure.activation.FrameGuardFeatureRequirements;
import de.nachtvisionar.frameguard.api.structure.activation.FrameGuardFeatureRequirements.Feature;
import java.util.Set;

final class ShipIntegration {
    static void register() {
        var result = FrameGuardFeatureRequirements.requestFeatures(
                "examplemod", Set.of(Feature.STRUCTURE_ENGINE));
        if (!result.registered()) {
            System.getLogger("examplemod").log(System.Logger.Level.WARNING,
                    "FrameGuard registration: " + result.status());
        } else {
            var policy = result.providerStatus().orElseThrow();
            if (policy.blocked()) {
                System.getLogger("examplemod").log(System.Logger.Level.INFO,
                        "FrameGuard feature policy: " + policy.blockedFeatures());
            }
        }
    }
}
```

`registered()` bestätigt die Registrierung. Der zurückgegebene Status beschreibt die automatische Aktivierung durch diesen Anbieter. Mit `status(modId)` kann man die aktuelle Entscheidung erneut abfragen. Manuell aktivierte Dienste können auch bei gesperrter automatischer Aktivierung verfügbar sein. Prüfe beim Verwenden des Dienstes deshalb auch das zurückgegebene `Optional`.

| Aufgabe der Integration | Anzufordernder Dienst |
| --- | --- |
| Technische Körper, Kräfte und Impulse | `STRUCTURE_ENGINE` |
| Bestehende Blöcke von der Welt ins Schiff und zurück übertragen | `BLOCK_TRANSFERS` |
| Maschinen in einer isolierten lokalen Blockwelt ausführen | `LOCAL_SUBLEVELS` |
| Maschinen in echten Minecraft-Chunks mit einem `ServerLevel` betreiben | `NATIVE_MACHINE_SPACES` |
| Strukturzustand zum Client übertragen und auf Schiffblöcke zielen | `STRUCTURE_SYNC` |
| Auf Schiffblöcke rechtsklicken oder Inventare öffnen | `SHIP_BLOCK_USE`, `SHIP_INVENTORIES` |
| Spieler an Deck mitnehmen oder an Bord bauen lassen | `SHIP_DECKS`, `SHIP_BUILDING` |

FrameGuard berücksichtigt benötigte Voraussetzungen. Registrierungen gelten für den aktuellen Prozess. Betreiber steuern in `frameguard-server.toml` unter `[api_activation]` mit `automatic_activation_enabled`, `denied_mods` und `force_disabled_features`, was automatisch aktiviert werden darf. Eine erzwungene Sperre der `STRUCTURE_ENGINE` erfasst die abhängigen Dienste. Die Registrierung ändert weder TOML-Dateien noch die Regeln eines verbundenen Servers. [Konfiguration](Konfiguration)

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

- **Eigenständige Maschinenfamilien.** `FrameGuardPortableBlocks.registerFamily(modId, MyMachineBase.class)` beschreibt eine ganze Familie über ihre gemeinsame Basisklasse. Prüfe vorher, ob ihre beweglichen Daten vollständig im Block bzw. seiner Block-Entity gespeichert sind. Für passende geplante Updates einer Familie gibt es `FrameGuardLocalTicks.registerBlockFamily(...)`.
- **Isolierte Ausführung.** `FrameGuardSublevelApi.open(host, id)` liefert ein lokales Level. Koordinaten sind relativ zum Schiff. Löse benachbarte Inventare für den aktuellen Zugriff mit `withNeighborCapability(pos, richtung, capability, consumer)` auf. Forge verwendet dafür `ForgeCapabilities.ITEM_HANDLER`, NeoForge `Capabilities.ItemHandler.BLOCK`. Nach einem Blockwechsel wird der Handler neu abgefragt.
- **Echter Maschinenraum.** `FrameGuardNativeSpaces.open(host, id)` bindet beim ersten Mal einen leeren Körper. `space.activate(0, 0)` aktiviert die lokalen Chunkkoordinaten, `space.nativePosition(BlockPos.ZERO)` übersetzt eine lokale Position in die Maschinenwelt. Halte `space` während des Betriebs offen und rufe beim Beenden `close()` auf, damit die Chunks freigegeben werden. Externe Kabelnetze, absolute Positionen und eigene Datenbanken eines Mods können eine Anpassung der Integration verlangen.
- **Daten und Threads.** Live-Welten und Block-Entities gehören auf den Serverthread. Für Hintergrundauswertungen stehen unveränderliche Chunk-Snapshots bereit. Bei gespeicherten Items verwendet Forge 1.20.1 das dortige NBT-Format, Minecraft 1.21.1 auf NeoForge verwendet Datenkomponenten. Ein benutzerdefinierter Konverter muss zum Format seiner Edition passen.

### Interaktion, Anzeige und Datenimport

| Ziel | Öffentliche Schnittstelle |
| --- | --- |
| Menü für eine Block- und Maschinenfamilie bereitstellen | `FrameGuardShipMachines.register(namespace, blockFamily, machineType, menuFactory)` |
| Zugriffsregeln für Platzieren und Abbauen an Bord registrieren | `FrameGuardShipBuilding.register(modId, (click, action) -> ...)`; die Integration prüft z. B. die Crewzugehörigkeit von `click.player()`. |
| Auf dem Client den getroffenen Schiffblock für ein Overlay lesen | `FrameGuardClientStructures.targetedBlock()` liefert ein `Optional<ClientStructureHit>`. Nur im clientseitigen Code verwenden. |
| Zwei bestehende Körper verbinden | `FrameGuardStructureApi.joints(level)` liefert Zugriff auf das Gelenksystem für Stangen, Seile oder Kugelgelenke. |
| Daten eines unterstützten Sable-Rumpfs übernehmen | Auf einer Kopie der Quelldatei mit `FrameGuardShipImport.occupiedSlots(path)` und `readSableRecord(path, slot)` den Eintrag auswählen, mit `decodeSableHull(record, layout)` umwandeln und am Serverthread über `FrameGuardStructureApi.importer(level)` importieren. Für private Maschinendaten kann die Integration einen `MachineConverter` übergeben. |

Eine bestehende Schiffsmod muss FrameGuard ausdrücklich über ein Add-on oder eine eigene Integration ansprechen. Für die Verwaltung der beiden Schiffstypen findest du die Befehle auf der Server-Seite. [Serverbetrieb](Serverbetrieb)

## Kompatibilitätsausnahmen mit der Blacklist-API

`de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi` erlaubt gezielte Ausnahmen beispielsweise für eigene Renderer, besondere Explosionsquellen oder sensible Diagnosepfade. Zum Kompilieren dieser Schnittstelle verwende die **vollständige FrameGuard-Mod** für deine Edition. Die separate Struktur-API-JAR enthält die Klassen unter `api.structure`.

## Abhängigkeit optional halten

1. Verwende die FrameGuard-JAR für deinen Loader und deine Minecraft-Version. Lege eine lokale Kopie beispielsweise unter `libs/` ab.
2. Nutze sie zum Kompilieren. Lass FrameGuard außerhalb deiner eigenen JAR und deines Jar-in-Jar-Pakets.
3. Halte sämtliche direkten API-Aufrufe, Imports und API-Typen in einer eigenen Integrationsklasse. Die übrigen Mod-Klassen müssen sich auch ohne FrameGuard laden lassen.
4. Prüfe zur Laufzeit mit dem Modloader, ob eine unterstützte FrameGuard-Ausgabe installiert ist. Lade die Integrationsklasse erst danach. Installiert der Spieler FrameGuard nicht oder nutzt er eine zu alte Version, soll deine Mod mit ihrer normalen Funktion weiterlaufen.

### Forge 1.20.1 mit ForgeGradle

Für das Beispiel heißt die lokale Datei `libs/frameguard-0.6.0-forge-1.20.1.jar`. Ergänze die vorhandenen Gradle-Blöcke.

```groovy
repositories {
    flatDir { dirs 'libs' }
}

dependencies {
    compileOnly fg.deobf('local.frameguard:frameguard:0.6.0:forge-1.20.1')
}
```

`local.frameguard` ist hier ein lokaler Gruppenname. ForgeGradle löst den Dateinamen aus Artefakt, Version und Klassifikator auf. Die ForgeGradle-Zuordnung ist für die Entwicklung. Verwende für den Test der offiziellen Signatur die unveränderte Originaldatei in einer normalen Spielinstanz. [ForgeGradle-Dokumentation zu lokalen Mod-Abhängigkeiten](https://docs.minecraftforge.net/en/fg-6.x/dependencies/)

### NeoForge 1.21.1 mit ModDevGradle

Lege `libs/frameguard-0.6.0-neoforge-1.21.1.jar` im NeoForge-Projekt ab. Das Beispiel für die gemeinsame Bridge verwendet die String-Überladungen.

```groovy
dependencies {
    compileOnly files('libs/frameguard-0.6.0-neoforge-1.21.1.jar')
}
```

`compileOnly` fügt die Mod nicht automatisch zu einem Testlauf hinzu. Teste die fertig gebaute eigene Mod in einem separaten Profil zusammen mit der passenden FrameGuard-JAR und in einem zweiten Profil ohne sie. [NeoForge-Einstieg für Minecraft 1.21.1](https://docs.neoforged.net/docs/1.21.1/gettingstarted/)

Eine zusätzliche Pflichtabhängigkeit in `mods.toml` oder `neoforge.mods.toml` ist für diese optionale Integration nicht erforderlich. Das Beispiel prüft die Version zur Laufzeit.

## Blacklist-Beispiel für Forge und NeoForge

Die folgende optionale Bridge verwendet die Blacklist-Methoden, die bereits ab 0.4.1 verfügbar sind. Eine optionale Bridge für die neue Struktur-API muss mindestens 0.6.0 verlangen.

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
2. Wiederhole den Test mit FrameGuard 0.6.0 auf Forge und NeoForge, soweit du beide anbietest. Prüfe die richtige Seite und vergleiche Verhalten mit und ohne einzelne Regel.
3. Setze im Testprofil `[api].allow_mod_registrations = false`. Deine Mod muss normal weiterlaufen und die Laufzeit-Ausnahme darf nicht greifen.
4. Teste danach erlaubte und gesperrte Mod-IDs sowie dieselbe Registrierung zweimal. Erwarte `ADDED` beim ersten erlaubten Aufruf und `ALREADY_REGISTERED` beim zweiten.
5. Kontrolliere die Registry-ID und den tatsächlich verwendeten Renderer oder das betroffene Server-System. Eine wirksame API-Regel ändert nur das FrameGuard-Verhalten ihres jeweiligen Bereichs.
6. Starte neu und prüfe, ob die Regeln erneut registriert werden. Teste vertrauliche Diagnosepfade getrennt und sichere sie bei Bedarf zusätzlich in der manuellen Blacklist.

Für eine Strukturintegration zusätzlich eine gesperrte Funktionsanforderung, Speichern und Wiederladen eines beladenen Schiffs sowie zwei Spieler am selben Inventar prüfen.

[Blacklist für Betreiber](Blacklist) · [Konfiguration](Konfiguration) · [Zur Startseite](Home)
