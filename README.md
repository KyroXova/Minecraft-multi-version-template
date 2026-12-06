# Minecraft multi-version template

A shared Java core with thin Fabric, Forge, and NeoForge entrypoints. The inventory covers every stable Java Edition release from **1.16 through 26.3**, including patch releases: 40 releases and 98 loader targets at creation.

No Stonecutter, Architectury, preprocessing, runtime compatibility framework, or local mod JAR dependencies. Standard loader Gradle plugins remain necessary.

## Start here

Install Python 3.11+ and JDKs 8, 16, 17, 21, and 25 for the complete matrix. Set `JAVA_8_HOME`, `JAVA_16_HOME`, `JAVA_17_HOME`, `JAVA_21_HOME`, and `JAVA_25_HOME` to their installation directories. A selected target only needs its Minecraft JDK plus the JDK running its Gradle profile (21 or 25). The launcher checks the Gradle runtime before starting; Gradle toolchains select the target JDK for compilation, tests, and supported game launch tasks. The standalone core check uses JDK 21 and enforces Java 8 APIs.

```powershell
python tools/kyro/template.py validate
python tools/kyro/template.py core
.\modw.bat '-Pmc=1.16.2' '-Ploader=fabric' build
.\modw.bat '-Pmc=1.20.1' '-Ploader=forge' build
.\modw.bat '-Pmc=1.21.1' '-Ploader=neoforge' build
.\modw.bat '-Pmc=26.3' '-Ploader=fabric' build
```

On Linux/macOS use `sh modw` instead of `.\modw.bat`. Quote the `-P` arguments in PowerShell. With no target flags, the default is Minecraft 1.20.1 Fabric. Use `python tools/kyro/template.py list` for the complete inventory.

`modw` is the version-selecting convenience launcher. The conventional `gradlew` files remain official, checksum-pinned Gradle wrappers for the root dispatcher and require JDK 25 in `JAVA_HOME`. Use `modw` or the Python CLI for target-specific tasks such as `runClient` and `runServer`.

Artifacts are written to `build/<minecraft>/<loader>/libs/`. Distribute the production JAR; do not distribute development or sources JARs. A successful compile is not a gameplay compatibility test.

## Where code belongs

* `common/src/main/java`: shared initialization, configuration, gameplay rules, and narrow platform contracts. This is the default destination for feature work. No Minecraft or loader imports are allowed here. The standalone core build enforces Java 8 API compatibility.
* `common/src/main/resources`: assets and data that are valid on every selected version.
* `versions/<version>/common/src/main`: Minecraft API adaptations shared by that version's loaders. Obfuscated targets use official Mojang mappings where supported; 26.x uses unobfuscated names. Legacy Forge 1.16 retains older class packages even with official member mappings, so namespace-specific imports stay in its loader adapter. Loader-patched APIs and loader integrations also belong in loader-specific adapters.
* `versions/<version>/<loader>/src/main`: loader entrypoints, adapters, metadata, mixins, and version-specific resources.
* `properties/mod.properties`: mod metadata.
* `properties/<minecraft>.properties`: pinned dependency versions, mappings, Java target, and available loaders.
* `build-logic`: centrally maintained build scripts. Version directories contain no build scripts.
* `gradle/profiles.json`: exact Gradle runtime profiles and verified wrapper checksums.

There is one shared source root: `common/`. Add a small platform capability when shared logic needs a Minecraft operation, then implement it in the affected adapters. Do not duplicate gameplay rules across initializers.

Each target compiles the root shared sources, its version's shared sources, and its loader sources together. No copying into version folders is needed. Every `check`/`build` runs `verifySourceLayout` against the effective compiler and resource inputs after the loader plugin configures them. Its local report is `build/<minecraft>/<loader>/reports/source-layout.json`. The artifact verifier checks that every shared class and shared resource is packaged in the production JAR.

Client features belong in a `client` package and must be reached exclusively from loader client initialization. A package is not an isolation mechanism: shared bootstrap code must never reference client classes. The starter contains no client-only code.

The example initializes a JSON configuration and supplies a unit-tested reward policy. It does not register content or subscribe to player events. Those operations need explicit platform capabilities appropriate to the feature.

Older NeoGradle targets fetch client media for client launch and IDE preparation, rather than ordinary compilation and common-logic tests. Pass `-PdownloadAssets=true` to `modw` if a custom test or task needs those assets. The build JVM sets finite default URLConnection timeouts; native tools can have independent network settings.

These targets use a distinct asset-index filename per Minecraft version while sharing immutable, content-addressed asset objects. A standard-library Python helper prepares and verifies those objects atomically instead of NeoGradle's whole-directory asset-cache restore. It consumes the native plugin's version metadata and honors offline mode. This avoids cross-version cache replacement during concurrent launches without adding a compatibility framework.

## Customize the template

Run the customization helper on a fresh copy before adding features:

```text
python tools/kyro/customize.py --id mymod --group dev.example --name "My Mod"
python tools/kyro/template.py validate
python tools/kyro/template.py core
```

This updates Java packages, mod constants, configuration filenames, metadata entrypoint names, named mod blocks, and `properties/mod.properties` together. Edit the description and license in that properties file as appropriate. Rebuild your selected targets afterward.

Root shared Java sources use Java 8 syntax and APIs so they can compile for 1.16. Higher-version APIs belong in the selected adapter. Minecraft APIs, rendering, networking, and resource formats change substantially across this range; initializer-only adaptations cannot cover arbitrary features.

## Build isolation

The root scripts load only one Minecraft/loader toolchain per Gradle invocation. Five checksum-pinned wrapper profiles isolate Fabric, ForgeGradle 6, ForgeGradle 7, older NeoForge, and 26.x NeoForge. Fabric's 26.x path uses its unobfuscated plugin; older Fabric releases use remapping. Modern Forge profiles follow the plugin major in the exact official MDK; different patch lines can require different plugin generations. NeoForge before 1.21 uses NeoGradle, while later targets use ModDevGradle. Legacy NeoGradle's source transformer runs on Java 21 independently of the Java 17 game/compiler toolchain.

`buildSrc` is deliberately unnecessary: it would compile inside each selected Gradle runtime and would not solve incompatible plugin versions. Outputs, project caches, and game directories are separated by target. The launcher limits its Windows Gradle process priority; Gradle workers default to two. Adjust worker limits for your machine.

The root Gradle project is a lightweight dispatcher; the authoritative target build is `build-logic/target.gradle`. The launcher copies that build into a generated per-target working directory. This also isolates older Forge plugins that create temporary files outside the configured build directory.

For IDE development, configure a target once with the launcher, then import `.gradle/build-roots/<minecraft>/<loader>` as the Gradle project. Use that profile's Gradle JDK (21 or 25). Its source roots point back to the real `common/` and `versions/` directories. Import one target at a time to avoid overlapping IDE source roots. Importing the repository root provides dispatcher tasks rather than a Minecraft development classpath.

Duplicate Java classes and resource paths fail validation. Resource overlays are not silently merged. Keep version-specific formats out of the universal resource directory. No Minecraft snapshot releases, dynamic plugin ranges, automatic dependency updates, or automatic server EULA acceptance are configured.

Legacy Forge 1.16.1–1.16.4 uses the exact MCP mapping snapshot in its official MDK. These are mapping datasets for stable Minecraft releases. Applying Mojang method names to those historical Forge binary patches can create duplicate methods at client startup. Later Forge targets use official Mojang mappings.

Forge 1.16.4 pins ModLauncher 8.1.3 to support current Java 8 updates; its original launcher references a JDK-internal constructor that changed. Modern Forge combines classes and resources in each source set's output directory, following its MDK module layout. Forge 1.21.6+ also pins the event-bus annotation processor from its exact MDK. Version-specific `pack.mcmeta` files live under each version's shared resources, so no universal pack-format assumption is made.

Forge 1.21 pins jopt-simple 5.0.4 as required by its MDK, preventing a transitive upgrade from changing its Java module name. NeoForge 1.20.4+ uses typed dependency declarations; 1.20.4 still retains the older `mods.toml` filename. Validation checks these schema differences before building and when inspecting production JARs. Development-tool dependency pins do not update an independently installed production loader.

Forge 1.21+ requests at least NightConfig 3.8.3 for Forge's internal configuration files. This fixes the older library's non-daemon file-watcher executor that can keep a stopped server JVM alive. The example mod itself continues to use Gson JSON configuration.

## Local game launches

```powershell
.\modw.bat '-Pmc=1.20.1' '-Ploader=fabric' runClient
.\modw.bat '-Pmc=1.20.1' '-Ploader=forge' runServer
.\modw.bat '-Pmc=1.21.1' '-Ploader=neoforge' runClient
```

Run directories default to `run/<minecraft>/<loader>/client` or `server`, resolved from the repository location. Optional `-PrunRoot=another-run-folder` changes that root; relative paths are repository-relative. Both the selector and root Gradle dispatcher forward this option. Accept Minecraft's EULA yourself before starting a dedicated world.

Server runs forward console input. The smoke-test helper supports `--stop-method console` to verify that a typed `stop` reaches the server; its default RCON method checks graceful shutdown independently of terminal input.

Client runs extract bundled LWJGL native libraries inside their own run directory, keeping versions and loaders separate from the shared system temporary directory.

`tools/kyro/runtime.py` provides repeatable isolated startup checks. Supply `--target <minecraft>/<loader>` (repeatable), `--mode client` or `--mode server`, `--run-root <external-folder>`, and `--report-dir <external-folder>`. Use up to `--workers 4`; memory limits may reduce concurrency. Server checks require your explicit `--accept-eula`, use fresh loopback-only worlds, and request a graceful stop after world startup. Client checks require shared initialization, JSON config, audio and texture loading, then 15 seconds of continued execution. They terminate their own test process trees afterward. These are startup checks; they do not claim visual correctness or gameplay coverage. `--all` selects the full inventory; `--resume` reuses successful reports only when code and pins have not changed.

Smoke runs cap the game heap at 1536 MiB and expose two logical processors to each game JVM. These limits apply only to the helper's `-PsmokeTest=true` launches.

Machine-specific JDK and cache locations belong exclusively in ignored `local.properties` or environment variables. No personal installation locations are required by tracked build files. `python tools/kyro/portability.py` checks distributable files, and ZIP exports run this check automatically.

For a source-only relocation check, run `python tools/kyro/relocation.py --destination-root <external-folder> --target 1.16.1/fabric`. It copies indexed source files into a new folder, transfers JDK/cache choices through the child process environment, and builds there without copying `local.properties` or repository build caches.

## Verification and support claims

The pinned template baseline was locally build-verified on Windows on 2026-11-02: all 98 catalogued targets passed compilation, common tests, production-JAR metadata/content checks, and Java bytecode target checks. Native startup checks are recorded separately from build checks. Rebuild and repeat the relevant launch checks after customizing or changing dependencies.

`targets.json` records **availability**, not a support promise. Entries start as `unverified`. Upstream Maven availability alone does not prove a toolchain compiles or launches correctly. Local build reports and CI results provide the evidence for a target. Do not label an entire version family supported based on one representative build.

NeoForge is included from 1.20.2 onward. Where an exact Minecraft release has only a beta NeoForge build, that beta is pinned explicitly rather than silently omitting the target. The historical NeoForge 1.20.1 fork is intentionally omitted in favor of Forge, following NeoForge's recommendation. Other loader families and Minecraft snapshots are outside this template's scope.

The GitHub workflow validates the structure, tests the core, and builds every catalogued loader combination with independent matrix results. It has not run until this repository is hosted and the workflow executes. Before a release, also test the production JAR in a real client and dedicated server for each claimed target; review logs and exercise the actual mod features. Run profiles are available via `runClient` / `runServer` (task names may vary with the loader plugin).

To refresh upstream pins intentionally:

```text
python tools/kyro/catalog.py
python tools/kyro/wrappers.py
python tools/kyro/template.py validate
```

Review all changes and rebuild the matrix afterward. Catalog refresh resets verification statuses. It preserves existing source files and reads the configured package and mod ID for new adapters.

For repeatable local build and JAR verification:

```text
python tools/kyro/verify.py --workers 2
python tools/kyro/verify.py --target 1.20.1/forge --target 26.3/fabric
```

The verifier checks production JAR contents, expanded metadata, and test results, then updates each target's build status. Detailed evidence stays in the sibling `minecraft-mod-template-support/verification` directory. `build-verified` means compilation, tests, and packaging passed; runtime testing is still required.

Use `python tools/kyro/runtime_report.py --report-dir <runtime-reports> --build-report-dir <build-reports>` to summarize the latest result for every target. Optional `--output <external-file>` writes a portable JSON report containing statuses and artifact checksums without local machine paths. `--require-complete` fails unless every target has successful build, client-startup, and server-startup evidence. A later failed attempt supersedes an earlier success.

`python tools/kyro/verify.py --audit-only` rechecks existing artifacts and their test reports without rebuilding. Parallel batches may use separate report directories with `--no-catalog-update`; consolidate them afterward with repeated `--merge-reports <directory>` options. Consolidation validates each report's JAR checksum before updating the inventory.
On Windows the verifier caps the requested parallelism using available memory, budgeting roughly 3 GiB per worker with a 2 GiB reserve. Two workers are the default; up to four are supported. `--resume` skips targets already marked build-verified; use it only when source and build configuration have not changed since those results.

The complete matrix needs substantial disk space for Minecraft dependency preparation. Before starting, the verifier estimates 2 GiB plus 0.5 GiB per uncached target and 0.05 GiB per target with an existing artifact. Set `GRADLE_USER_HOME` to a cache location with sufficient free space. Target project caches live under `.gradle/build-roots`, separately from the source directories. Inventory updates are atomic; `python tools/kyro/catalog.py --recover` can reconstruct the inventory offline from pinned properties and saved evidence if needed.

For a repository-specific cache location, put `gradle.user.home=/absolute/cache/path` in ignored `local.properties`. This overrides `GRADLE_USER_HOME` for this template's launcher and verifier without changing other projects.
You can also set `java.8.home`, `java.16.home`, `java.17.home`, `java.21.home`, and `java.25.home` there instead of setting the matching environment variables. Local settings stay out of Git and exports.

## Upstream references

* [Mojang version manifest](https://piston-meta.mojang.com/mc/game/version_manifest_v2.json)
* [Fabric metadata](https://meta.fabricmc.net/)
* [Fabric Loom documentation](https://docs.fabricmc.net/develop/loom/)
* [ForgeGradle documentation](https://docs.minecraftforge.net/en/fg-6.x/)
* [Forge official MDKs](https://files.minecraftforge.net/)
* [NeoForge ModDevGradle](https://github.com/neoforged/ModDevGradle)
* [NeoGradle](https://github.com/neoforged/NeoGradle)
* [Minecraft pack metadata](https://www.minecraft.net/en-us/article/minecraft-snapshot-25w31a)
* [LWJGL native-library configuration](https://javadoc.lwjgl.org/org/lwjgl/system/Configuration.html#SHARED_LIBRARY_EXTRACT_PATH)
* [NightConfig file-watcher fix](https://github.com/TheElectronWill/night-config/releases/tag/v3.8.3)

The MIT license covers this template. Minecraft, loader tooling, and dependencies retain their own licenses.
