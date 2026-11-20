## Getting the jar

Download Tiny Trains from the **Files** tab of its [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/tiny-trains).
Each file is labelled with its loader and Minecraft version: pick **Fabric** for Minecraft 26.3 or **NeoForge** for
Minecraft 1.21.1 (see [Requirements](Requirements)).

## Fabric edition (Minecraft 26.3)

### Single player

1. Install Fabric Loader for Minecraft 26.3 with the [Fabric installer](https://fabricmc.net/use/).
2. Download Fabric API for 26.3 and put the jar in your `.minecraft/mods` folder.
3. Put the Tiny Trains Fabric jar in the same `mods` folder.
4. Start the game with the Fabric profile. In creative mode the Locomotive, Passenger Coach and Station are in the
   **Tiny Trains** and **Tools & Utilities** tabs, or search for "train".

### Dedicated server

1. Install the Fabric server launcher for 26.3.
2. Put Fabric API and the Tiny Trains Fabric jar in the server's `mods` folder.
3. Give every player the same two jars.
4. **Recommended:** in `server.properties`, set `pause-when-empty-seconds=0` if you want trains to keep running
   while nobody is online (see [Chunk loading](Chunk-Loading)).

## NeoForge edition (Minecraft 1.21.1)

### Single player

1. Install NeoForge 21.1 for Minecraft 1.21.1 with the [NeoForge installer](https://neoforged.net/).
2. Put the Tiny Trains NeoForge jar in your `.minecraft/mods` folder. No other mods are needed.
3. Start the game with the NeoForge profile. In creative mode the Locomotive, Passenger Coach and Station are in the
   **Tiny Trains** and **Tools & Utilities** tabs, or search for "train".

### Dedicated server

1. Install the NeoForge 21.1 server for Minecraft 1.21.1 (the installer's **Install server** option).
2. Put the Tiny Trains NeoForge jar in the server's `mods` folder.
3. Give every player the same jar.

Minecraft 1.21.1 servers keep ticking with nobody online, so there is no server setting to change.

> [!WARNING]
> **Back up your world before removing the mod.** Without it, Minecraft cannot load the trains or the station
> blocks, so they disappear from the world.

---

← [Requirements](Requirements) · [Home](Home) · [Quick Start](Quick-Start) →
