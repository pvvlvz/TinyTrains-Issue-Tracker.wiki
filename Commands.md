Operators (permission level 2, the same as `/tp`) get a `/tinytrains` command for keeping an eye on every train:

| Command | What it does |
|---|---|
| `/tinytrains list` | Every train in every dimension: its id, name, position, mode, speed, number of coaches, chunk loading, and whether it's loaded right now. **Click a line to teleport there.** |
| `/tinytrains tp <train>` | Teleports you to the train, loading its chunk if needed. |
| `/tinytrains stop <train>` | Switches the train to Manual with the throttle closed, so it brakes to a stop. Riders see *"A server operator stopped this train."* |
| `/tinytrains stop all` | Stops every train. |

`<train>` is the 8-character id from `list` (press Tab to complete it), or the train's name, in quotes if it contains
spaces: `/tinytrains stop "Oak Express"`.

Example `list` output (the ids are random for every train):

```
Tiny Trains: 2 train(s). Click one to teleport.
[1a2b3c4d] Bluebell minecraft:overworld 120 64 -30 automatic, 29 km/h, 2 coach(es), chunk loading on
[9f8e7d6c] Unnamed train minecraft:overworld -40 70 12 manual, 0 km/h, 0 coach(es), chunk loading on (not loaded)
```

- Trains report where they are about once a second while loaded, and the list is saved with the world, so `list`
  and `tp` find **parked trains in unloaded chunks** too, at their last known position.
- A stop request for a train that isn't loaded waits until the train next loads, so it can't drive off before you
  get there.
- **Finding a runaway train:** `/tinytrains list`, click it, then `/tinytrains stop <id>`. To stop it loading chunks
  for good, open its train screen and switch **Chunk loading** off.

---

← [Multiplayer](Multiplayer) · [Home](Home) · [Web Maps and Diorama](Web-Maps) →
