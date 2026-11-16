Tiny Trains comes with a built-in resource pack, **Tiny Trains Dynamic Lights**, that makes trains light up their
surroundings with [LambDynamicLights](https://modrinth.com/mod/lambdynamiclights). It is off by default.

1. Install LambDynamicLights for your loader and Minecraft version. It only goes on the client.
2. Open **Options → Resource Packs**, move **Tiny Trains Dynamic Lights** to the right-hand list and click **Done**.

That's all: the locomotive now glows at light level 12 and each coach at light level 6, lighting the track as the train
passes. Without LambDynamicLights the pack does nothing. It is client-side, so each player chooses for themselves and
the server needs nothing.

To change how bright the trains are, put your own resource pack above it with these files (0 is off, 15 is the
brightest):

`assets/tinytrains/dynamiclights/entity/locomotive.json` and `assets/tinytrains/dynamiclights/entity/coach.json`

```json
{
  "match": { "type": "tinytrains:locomotive" },
  "luminance": 12
}
```

---

← [Resource Packs](Resource-Packs) · [Home](Home) · [Troubleshooting](Troubleshooting) →
