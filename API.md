# FrameGuard API für Mod-Entwickler

Die öffentliche Java-Schnittstelle von FrameGuard 0.5.0 heißt `de.nachtvisionar.frameguard.api.FrameGuardBlacklistApi`. Sie ist in Forge und NeoForge verfügbar. Andere Mods können damit gezielt Ausnahmen für ihre Inhalte registrieren. Beispiele sind ein eigener Renderer, besondere Explosionsquellen oder Dateien, die aus der Diagnose herausgehalten werden sollen.

Die API liefert Kompatibilitätsausnahmen. Für HUD-Messwerte, Render-Erweiterungen und Shader bietet diese Version keine öffentliche Entwickler-Schnittstelle.

## Abhängigkeit optional halten

1. Verwende die FrameGuard-JAR für deinen Loader und deine Minecraft-Version. Lege eine lokale Kopie beispielsweise unter `libs/` ab.
2. Nutze sie zum Kompilieren. Lass FrameGuard außerhalb deiner eigenen JAR und deines Jar-in-Jar-Pakets.
3. Halte sämtliche direkten API-Aufrufe, Imports und API-Typen in einer eigenen Integrationsklasse. Die übrigen Mod-Klassen müssen sich auch ohne FrameGuard laden lassen.
4. Prüfe zur Laufzeit mit dem Modloader, ob eine unterstützte FrameGuard-Ausgabe installiert ist. Lade die Integrationsklasse erst danach. Installiert der Spieler FrameGuard nicht oder nutzt er eine zu alte Version, soll deine Mod mit ihrer normalen Funktion weiterlaufen.

### Forge 1.20.1 mit ForgeGradle

Für das Beispiel heißt die lokale Datei `libs/frameguard-0.5.0-forge-1.20.1.jar`. Ergänze die vorhandenen Gradle-Blöcke.

```groovy
repositories {
    flatDir { dirs 'libs' }
}

dependencies {
    compileOnly fg.deobf('local.frameguard:frameguard:0.5.0:forge-1.20.1')
}
```

`local.frameguard` ist hier ein lokaler Gruppenname. ForgeGradle löst den Dateinamen aus Artefakt, Version und Klassifikator auf. Die ForgeGradle-Zuordnung ist für die Entwicklung. Verwende für den Test der offiziellen Signatur die unveränderte Originaldatei in einer normalen Spielinstanz. [ForgeGradle-Dokumentation zu lokalen Mod-Abhängigkeiten](https://docs.minecraftforge.net/en/fg-6.x/dependencies/)

### NeoForge 1.21.1 mit ModDevGradle

Lege `libs/frameguard-0.5.0-neoforge-1.21.1.jar` im NeoForge-Projekt ab. Das Beispiel für die gemeinsame Bridge verwendet die String-Überladungen.

```groovy
dependencies {
    compileOnly files('libs/frameguard-0.5.0-neoforge-1.21.1.jar')
}
```

`compileOnly` fügt die Mod nicht automatisch zu einem Testlauf hinzu. Teste die fertig gebaute eigene Mod in einem separaten Profil zusammen mit der passenden FrameGuard-JAR und in einem zweiten Profil ohne sie. [NeoForge-Einstieg für Minecraft 1.21.1](https://docs.neoforged.net/docs/1.21.1/gettingstarted/)

Eine zusätzliche Pflichtabhängigkeit in `mods.toml` oder `neoforge.mods.toml` ist für diese optionale Integration nicht erforderlich. Das Beispiel prüft die Version zur Laufzeit.

## Beispiel für Forge und NeoForge

Das Beispiel kann weiterhin ab FrameGuard 0.4.1 geladen werden. Die verwendeten öffentlichen Methoden sind auch in 0.5.0 vorhanden.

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

## Testfälle für die Integration

1. Starte deine Mod allein. Die optionale Bridge darf dabei keine fehlende API-Klasse laden.
2. Wiederhole den Test mit FrameGuard 0.5.0 auf Forge und NeoForge, soweit du beide anbietest. Prüfe die richtige Seite und vergleiche Verhalten mit und ohne einzelne Regel.
3. Setze im Testprofil `[api].allow_mod_registrations = false`. Deine Mod muss normal weiterlaufen und die Laufzeit-Ausnahme darf nicht greifen.
4. Teste danach erlaubte und gesperrte Mod-IDs sowie dieselbe Registrierung zweimal. Erwarte `ADDED` beim ersten erlaubten Aufruf und `ALREADY_REGISTERED` beim zweiten.
5. Kontrolliere die Registry-ID und den tatsächlich verwendeten Renderer oder das betroffene Server-System. Eine wirksame API-Regel ändert nur das FrameGuard-Verhalten ihres jeweiligen Bereichs.
6. Starte neu und prüfe, ob die Regeln erneut registriert werden. Teste vertrauliche Diagnosepfade getrennt und sichere sie bei Bedarf zusätzlich in der manuellen Blacklist.

[Blacklist für Betreiber](Blacklist) · [Zur Startseite](Home)