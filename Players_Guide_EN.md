# Templates Pack NT 1.3.0 — Player guide

For VCMI 1.8.0 or later. Original author: luk3Z. This maintenance update retains all 200 existing templates in five thematic packs; it does not introduce new templates or rebalance existing ones.

## Required terrain mods

| Pack | Terrain selection | Required add-ons |
|---|---|---|
| Winter | Snow, Ice Sheet | New Terrains / Ice Sheet |
| Mystic | Heather Thicket, Stardust | New Terrains / Heather Thicket and Stardust |
| Cursed | Dead Land, Spoiled Land | New Terrains / Dead Land and Spoiled Land |
| Spoiled | Spoiled Land, Asphalt | New Terrains / Spoiled Land; Asphalt terrain |
| Desert | Wasteland, Dunes | Horn of the Abyss / Wasteland terrain; New Pavilion / Dunes terrain |

Use the VCMI 1.8-compatible releases of these dependencies. The audit used New Terrains 1.8.5 RC1. Enable the desired thematic pack and its individual templates in the launcher, then select the template in the random map setup. Towns New Views is not required for map generation. The separate Towns New Views Fix requires the original visual mod and its declared terrain add-ons; enable it only if you want the graphics and have those dependencies installed. Its visual compatibility was not verified in this headless audit.

## Known RMG limitations

- Small Ring and 2SM2c: S+U is recommended when available. On S, the generator may run out of room for required mines. The same limitation was observed with stock VCMI templates.
- Underground zones may use the standard Subterranean terrain even when a thematic surface terrain is selected. This follows the engine's level restrictions and fallback behavior.
- Rare intermittent RoadPlacer crashes were observed; repeating generation with the same settings succeeded in the tested cases. River placement and nearby resource placement can produce engine warnings even on completed maps. This mod does not patch the engine.
- Desert can contain the Pavilion Big Crystal Cavern with enhanced crystal output.
- Start new games after updating to VCMI 1.8. Historical save compatibility is not a release requirement.

Original content and credits are preserved. License: CC BY-SA 4.0, https://creativecommons.org/licenses/by-sa/4.0/.
