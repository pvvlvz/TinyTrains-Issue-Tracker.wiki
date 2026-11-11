```
TinyTrains/
├── .github/workflows/build.yml                         Builds the jar on GitHub for every push
├── build.gradle, gradle.properties, settings.gradle   Gradle build (Fabric Loom)
├── docs/images/                                        Pictures for this README
├── tools/gen_textures.py                               Draws every texture (stdlib-only Python)
└── src/
    ├── main/java/lol/pvvlvz/tinytrains/
    │   ├── TinyTrains.java          Mod entry point
    │   ├── command/                 /tinytrains for operators
    │   ├── compat/                  squaremap and Pl3xMap layers (only loaded when that map is installed)
    │   ├── entity/                  RailCarEntity (seats, boarding), LocomotiveEntity (runs the train), CoachEntity
    │   ├── item/                    RailCarItem: places a car on a rail
    │   ├── mixin/                   Lets detector rails see trains
    │   ├── network/                 Station and train screens, list of station names
    │   ├── rail/                    RailGeometry, RailSegment, TrackPath, Junctions, LevelRails, DetectorRails
    │   ├── registry/                Blocks, items, entities, sounds
    │   ├── station/                 Station block, block entity and per-dimension registry
    │   └── train/                   Train, TrainSettings, TrainController, Autopilot, Router,
    │                                TrackClaims, LevelTrackside, Coupling, TrainChunkLoader, TrainRegistry
    ├── main/resources/              Assets (textures, models, sounds, lang) and data (recipes, loot, tags)
    ├── client/java/…/client/        Renderers, models, screens, rolling sound, tooltips
    ├── test/java/…                  Unit tests
    └── gametest/java/…/test/        Server and client game tests
```

---

← [Tests](Tests) · [Home](Home) · [Credits and License](Credits-and-License) →
