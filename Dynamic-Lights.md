Tiny Trains has no headlight of its own. If you use
[LambDynamicLights](https://modrinth.com/mod/lambdynamiclights) (in a version with data-driven entity lighting, for your loader), you can make the
locomotive glow without any code by adding this file to a resource pack:

`assets/tinytrains/dynamiclights/entity/locomotive.json`

```json
{
  "match": { "type": "tinytrains:locomotive" },
  "luminance": 12
}
```

> [!NOTE]
> This uses LambDynamicLights' data-driven entity lighting. It isn't shipped with the mod and hasn't been tested
> together with it yet.

---

← [Resource Packs](Resource-Packs) · [Home](Home) · [Troubleshooting](Troubleshooting) →
