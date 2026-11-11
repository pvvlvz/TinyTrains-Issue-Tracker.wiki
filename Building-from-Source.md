You need **JDK 25**. Everything else (Gradle, Minecraft, Fabric) is downloaded by the Gradle wrapper.

```bash
git clone https://github.com/pvvlvz/TinyTrains.git
```

```bash
cd TinyTrains
```

```bash
./gradlew build
```

The mod jar ends up in `build/libs/tinytrains-<version>.jar`. On Windows use `gradlew.bat` instead of `./gradlew`.
GitHub builds the same jar on every push to `main` (see `.github/workflows/build.yml`
and [Getting the jar](Installation#getting-the-jar)).

| Task | What it does |
|---|---|
| `./gradlew build` | Compiles, runs the unit tests and builds the jar |
| `./gradlew runClient` | Starts a development client with the mod |
| `./gradlew runServer` | Starts a development server with the mod |
| `./gradlew test` | Unit tests only (no Minecraft needed) |
| `./gradlew runGameTest` | Headless server game tests, in a fresh world every run |
| `./gradlew runClientGameTest` | Client game tests: opens a real game window, plays through the mod and saves screenshots to `build/run/clientGameTest/screenshots` |

squaremap and Pl3xMap are loaded in every dev and test run (`localRuntime`), but never shipped in the jar. Both want
web port 8080, so in dev runs Pl3xMap's own web server can't start. Its markers still work, and real servers only
run one map anyway.

> [!NOTE]
> The test runs accept the Minecraft EULA automatically (`eula = true` in `build.gradle`). By running them you
> agree to the [Minecraft EULA](https://aka.ms/MinecraftEULA).

**Versions used:** Minecraft 26.3 (unobfuscated, Mojang names, no mappings), Fabric Loader 0.19.5, Fabric API
0.164.0+26.3, Fabric Loom 1.18.4, Gradle 9.7.1. They're set in `gradle.properties`.

---

← [How It Works](How-It-Works) · [Home](Home) · [Tests](Tests) →
