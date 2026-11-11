## Getting the jar

Every push to `main` builds the mod automatically on GitHub. Open the repository's **Actions** tab, pick the latest
**Build jar** run, and download the `tinytrains-<version>-<commit>.jar` file listed under **Artifacts**. You need to
be signed in to GitHub (and able to see the repository) to download it, and GitHub keeps each build for 90 days.
You can also [build it yourself](Building-from-Source).

## Single player

1. Install Fabric Loader for Minecraft 26.3 with the [Fabric installer](https://fabricmc.net/use/).
2. Download Fabric API for 26.3 and put the jar in your `.minecraft/mods` folder.
3. Put `tinytrains-<version>.jar` in the same `mods` folder.
4. Start the game with the Fabric profile. In creative mode the Locomotive, Passenger Coach and Station are in the
   **Tools & Utilities** tab, or search for "train".

## Dedicated server

1. Install the Fabric server launcher for 26.3.
2. Put Fabric API and `tinytrains-<version>.jar` in the server's `mods` folder.
3. Give every player the same two jars.
4. **Recommended:** in `server.properties`, set `pause-when-empty-seconds=0` if you want trains to keep running
   while nobody is online (see [Chunk loading](Chunk-Loading)).

> [!WARNING]
> **Back up your world before removing the mod.** Without it, Minecraft cannot load the trains or the station
> blocks, so they disappear from the world.

---

← [Requirements](Requirements) · [Home](Home) · [Quick Start](Quick-Start) →
