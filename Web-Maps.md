If your server runs [squaremap](https://modrinth.com/mod/squaremap) or [Pl3xMap](https://modrinth.com/mod/pl3xmap),
Tiny Trains adds two layers to the web map. There's nothing to set up: install either map mod on the server and the
layers appear.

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
- Neither map mod is required. Without them Tiny Trains works exactly the same, and only the client needs Tiny
  Trains itself.

---

← [Commands](Commands) · [Home](Home) · [Resource Packs](Resource-Packs) →
