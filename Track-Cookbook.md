Legend: `═ ║` rail, `╔ ╗ ╚ ╝` curves, `╦ ╩ ╠ ╣` junction rails (plain rails), `[S]` station block beside the
track, `P` powered rail.

## 1. Shuttle line (one train)

```
 [S] West                                              [S] East
 ═════════════════════════════════════════════════════════════
```

One automatic train, empty schedule. Stations within 4 blocks of each end. The train runs West ⇄ East forever,
reversing at each terminus.

## 2. Circle line

```
 ╔══════════════[S] Hill═════════════╗
 ║                                    ║
[S] Lake                            [S] Mill
 ║                                    ║
 ╚══════════════[S] Town═════════════╝
```

Any number of automatic trains, empty schedules. They go round and round, stopping at every station and following
each other at a safe distance. Nothing to configure.

## 3. Single line with a passing loop (two trains, opposite directions)

```
[S] A ═══════════════╦═══════════════════╦═══════════════ B [S]
                     ╚═══════════════════╝
```

Two automatic trains, one starting at each end. Train 1: schedule `B`, `A`. Train 2: schedule `A`, `B`. They cross in
the loop every trip. With more trains, add more loops so every pair of opposing trains has somewhere to pass, or
put a station inside a loop so they cross at a platform (see #5).

## 4. Main line with a branch

```
                                  ╔═══════════════ [S] Mine
                                  ║
[S] Harbour ═══════[S] Market═════╩═══════════════ [S] Castle
```

- Express to the castle: schedule `Harbour`, `Castle`.
- Mine shuttle: schedule `Market`, `Mine`. It flips the junction towards the mine and back.
- Stopping train: empty schedule. It goes to whichever way the junction is set.

## 5. Island platform between two tracks

```
 A ══════════════╦═════════════════════╦══════════════ B
                 ║    [S] Central      ║
                 ╚═════════════════════╝
```

Leave a one-block gap between the two sides of the loop and put the station block in the gap. It touches a rail on
both sides, so *both* tracks get a platform called `Central`. Trains in both directions stop there and can pass each
other at the same time.

## 6. Depot with a signal

```
 main line ════════════╦════════════════
                       ║
                       P ← lever: off = trains wait here
                       ║
                 [S] Depot
```

Park spare trains in a siding behind an unpowered powered rail. Flip the lever to release them.

---

← [Safety](Safety) · [Home](Home) · [Chunk Loading](Chunk-Loading) →
