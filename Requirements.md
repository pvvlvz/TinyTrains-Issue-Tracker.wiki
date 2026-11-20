There are two editions of Tiny Trains. Use the one that matches your loader and Minecraft version.

## Fabric edition

| What | Version |
|---|---|
| Minecraft: Java Edition | **26.3** |
| [Fabric Loader](https://fabricmc.net/use/) | **0.19.5** or newer |
| [Fabric API](https://modrinth.com/mod/fabric-api) | **0.164.0+26.3** or newer for 26.3 |
| Java | **25** (bundled with the official launcher for 26.3) |
| *Optional:* [squaremap](https://modrinth.com/mod/squaremap) or [Pl3xMap](https://modrinth.com/mod/pl3xmap) | squaremap **1.4.3** or Pl3xMap **26.3-557** or newer, on the server, to see trains on a web map |
| *Optional:* [Diorama](https://modrinth.com/mod/diorama-map) | **0.11.0** or newer, on the client, to see nearby trains on its minimap and map (see [Diorama](Web-Maps#diorama)) |
| *Optional:* [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights) | Any build for 26.3, on the client, to light up trains (see [Dynamic Lights](Dynamic-Lights)) |

## NeoForge edition

| What | Version |
|---|---|
| Minecraft: Java Edition | **1.21.1** |
| [NeoForge](https://neoforged.net/) | **21.1** |
| Java | **21** (bundled with the official launcher for 1.21.1) |
| *Optional:* [squaremap](https://modrinth.com/mod/squaremap) | **1.3.2** or newer for NeoForge 1.21.1, on the server, to see trains on a web map |
| *Optional:* [Diorama](https://modrinth.com/mod/diorama-map) | **0.11.0** or newer for NeoForge 1.21.1, on the client, to see nearby trains on its minimap and map (see [Diorama](Web-Maps#diorama)) |
| *Optional:* [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights) | Any build for NeoForge 1.21.1, on the client, to light up trains (see [Dynamic Lights](Dynamic-Lights)) |

The NeoForge edition needs nothing besides NeoForge: no other library mods.

## Differences between the editions

| | Fabric | NeoForge |
|---|---|---|
| Web maps | squaremap and Pl3xMap | squaremap |
| Chains for coupling | Iron or copper | Iron |
| Dedicated server with nobody online | Pauses after `pause-when-empty-seconds` (60 by default), trains included | Keeps ticking, so trains keep running |

Everything else (items, recipes, controls, screens, stations, schedules, safety, commands, the config file, Diorama and
add-ons) is the same.

The mod must be installed on **both** the client and the server. It adds new entities and a new block, which a
client without the mod cannot show.

---

← [Features](Features) · [Home](Home) · [Installation](Installation) →
