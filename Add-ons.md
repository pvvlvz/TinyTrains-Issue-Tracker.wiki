Tiny Trains itself is passenger only. **Add-ons** are separate mods that build on it: they can bring their own cars
and hold trains at stations, for example until a freight car is full. Both editions support add-ons from 1.1.0.

## Tiny Trains: Expansion

[Tiny Trains: Expansion](https://www.curseforge.com/minecraft/mc-mods/tiny-trains-expansion) adds freight cars:

| Car | Holds | Recipe (shaped) |
|---|---|---|
| **Freight Car** | 54 stacks, as much as a double chest | Top row: Chest, Iron Ingot, Chest. Bottom row: Iron Ingot, Minecart, Iron Ingot. |
| **Small Freight Car** | 27 stacks, as much as a chest | Top row: Chest in the middle. Bottom row: Iron Ingot, Minecart, Iron Ingot. |

- Place and couple them like coaches: chain to couple, shears to uncouple. Mix them with coaches in one train.
- Right-click a freight car to open it.
- A hopper under the track empties a car while it stands over it or rolls over it. A hopper pointing down, two
  blocks above the rail, fills it. A hopper powered by redstone stays locked, as usual.
- Freight cars run on schedules, load chunks and save with their train like any other car.
- Breaking a freight car drops the car and everything inside it.

## Installing an add-on

- Install it on **both** the client and the server, next to Tiny Trains.
- Use the add-on's file for your edition (Fabric or NeoForge) and Minecraft version. Add-ons need Tiny Trains
  **1.1.0** or newer.
- Back up your world before removing an add-on. Its cars, and everything in them, are deleted without it.

## Trains held at stations

An add-on can keep an automatic train at a station after its waiting time, for example until its wagons are loaded.

- The station sign shows *"Bluebell waiting to depart"*, and riders see *"Waiting to depart"* once.
- The train leaves when the add-on lets it go, or after the station's **Max hold** time at the latest.
- **Max hold** (0 to 60 minutes, default 5) is on the [station screen](Stations#setting-a-station-up). It only
  appears when an add-on that holds trains is installed. `0` means trains are never held at that station.
- Only automatic trains are held. Removing the add-on lets held trains go at once.

## Making an add-on

Add-ons use Tiny Trains' API in the package `lol.pvvlvz.tinytrains.api`, which stays compatible across 1.x releases.
It covers car types of any length, departure holds, arrival and departure events, queries for trains and stations,
and the key of the **Tiny Trains** creative tab.

---

← [Web Maps and Diorama](Web-Maps) · [Home](Home) · [Resource Packs](Resource-Packs) →
