Like TrainCarts, Tiny Trains trains **keep running when nobody is near them**.

- A train that is **active** (automatic mode, an open throttle, or still rolling) keeps the chunks around it loaded.
  The front car's chunk and its 8 neighbours are fully active, so the train never stalls at a chunk border, and every
  chunk with a car in it stays active too.
- A moving train keeps roughly **50 to 75 chunks loaded**, of which about 9 to 18 are fully active (running
  entities). That is a small fraction of what a single player keeps loaded.
- A **parked manual train** (throttle closed and stopped) lets its chunks go straight away, so idle trains cost
  nothing.
- The train's chunks are saved with the world (chunk tickets on Fabric, forced chunks on NeoForge). After a restart a
  running train's chunks load by themselves and it carries on, even if no player is anywhere near.
- If part of a train's track is in a chunk that is still loading, the whole train waits until it has loaded. Cars
  can never be left behind.
- Each train has a **Chunk loading** switch in the [train screen](Train-Screen). Switched off, the train only
  runs where players keep the world loaded: it waits at the edge of the loaded area and carries on when someone comes
  near. Operators can see every train's setting with [`/tinytrains list`](Commands).
- **Fabric edition:** server owners can switch chunk loading off for **every** train in `config/tinytrains.properties`, which the
  mod writes on first start. Set `train_chunk_loading=false` and restart the server. Each train's own switch is then
  ignored, and `/tinytrains list` shows chunk loading as off.

  ```properties
  # false stops every train loading chunks, whatever each train's own setting says.
  train_chunk_loading=true
  ```

<img src="https://raw.githubusercontent.com/wiki/pvvlvz/TinyTrains-Issue-Tracker/images/chunk-loading.png" width="640" alt="After a save, quit and reopen with the player 3000 blocks away, the train is still coupled and has kept moving">

> [!IMPORTANT]
> **Fabric edition: dedicated servers pause when nobody is online.** Minecraft 26.3 servers stop ticking after
> `pause-when-empty-seconds` (60 by default) with no players online, and nothing moves while paused, trains
> included. Set it to `0` in `server.properties` if you want trains to run 24/7. While at least one player is online,
> trains run everywhere on the map.

> [!NOTE]
> **NeoForge edition:** Minecraft 1.21.1 servers keep ticking with nobody online, so trains with chunk loading on run
> 24/7 without any server settings.

---

← [Track Cookbook](Track-Cookbook) · [Home](Home) · [Sounds and Effects](Sounds-and-Effects) →
