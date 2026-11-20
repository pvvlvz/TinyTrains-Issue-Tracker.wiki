If your server runs [squaremap](https://modrinth.com/mod/squaremap) or [Pl3xMap](https://modrinth.com/mod/pl3xmap),
Tiny Trains adds two layers to the web map. There's nothing to set up: install either map mod on the server and the
layers appear.

| Edition | Supported web maps |
|---|---|
| Fabric (26.3) | squaremap 1.4.3+ and Pl3xMap 26.3-557+ |
| NeoForge (1.21.1) | squaremap 1.3.2+ |

| Layer | Shows | Hover |
|---|---|---|
| **Stations** | A station icon on every station | The station's name |
| **Trains** | A locomotive icon on every train, moving with it | Name, automatic or manual, speed and number of coaches |

<p>
  <img src="https://raw.githubusercontent.com/wiki/pvvlvz/TinyTrains-Issue-Tracker/images/map-squaremap.png" width="400" alt="squaremap: a train icon with its tooltip, Unnamed train, manual, 0 km/h, 1 coach">
  <img src="https://raw.githubusercontent.com/wiki/pvvlvz/TinyTrains-Issue-Tracker/images/map-pl3xmap.png" width="400" alt="Pl3xMap: train and station icons, with a tooltip on one train">
</p>

- Trains move on the map about **once a second**, plus however often the map's page refreshes its markers.
- Parked trains in unloaded areas stay on the map at their last known position.
- Each dimension has its own layers.
- Viewers can switch either layer off in the map's **layer control**.
- Names chosen by players are shown as plain text, never as HTML, so a station called `<script>` is just a funny
  name.
- Neither map mod is required. Without them Tiny Trains works exactly the same. The map mods only go on the server;
  Tiny Trains itself is still needed on both the server and every client.

## Diorama

[Diorama](https://modrinth.com/mod/diorama-map) is a minimap and world map that runs in the game. With Diorama
**0.11.0** or newer on your client, every locomotive near you shows on Diorama's radar, on the minimap and the full
map, with a locomotive icon and the train's name. There's nothing to set up. It works in both editions.

- Only trains your game has loaded show up, the same as mobs on the radar. Far-away trains don't.
- Stations aren't marked. Station blocks still appear on Diorama's map as part of the terrain, without their names.
- Trains follow Diorama's settings for **passive mobs**, and you can give them a radar category of their own.
- Diorama isn't required. Tiny Trains works exactly the same without it.

---

← [Commands](Commands) · [Home](Home) · [Add-ons](Add-ons) →
