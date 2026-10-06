# Configuration

The config file is `config/immersive_portals.json`. With [Mod Menu](https://modrinth.com/mod/modmenu) installed you can edit it in game.

With Sodium installed, the most used settings (preset, performance and visual options) are also in Sodium's Video
Settings screen, on the "Immersively Vibed Portals" page (6.1.0-beta.12+); "All Settings..." there opens
the full config screen.

## Presets (6.1.0-beta.10+)
`preset` [balanced], at the top of the config screen, sets the options that cost the most performance at once:

| | performance | balanced (defaults) | quality |
|---|---|---|---|
| `maxPortalLayer` | 2 | 5 | 5 |
| `reducedPortalRendering` (views at 1/3 render distance) | on | off | off |
| `indirectLoadingRadiusCap` (chunks loaded behind distant portals; singleplayer only) | 4 | 8 | 16 |
| `renderYourselfInPortal` | off | on | on |
| `enableClientPerformanceAdjustment` (less at low FPS) | on | on | off |
| `reduceFarPortalUpdates` | on | on | off |

A preset is applied when you save; changing one of these options by hand makes the preset `custom`.

## Options
Useful options (defaults in brackets):

| Option | What it does |
|---|---|
| `maxPortalLayer` [5] | How many portals deep a view is rendered (a portal seen through a portal is layer 2). Lower it if FPS is low. |
| `portalRenderLimit` [200] | Maximum number of portal views rendered per frame. |
| `enableClientPerformanceAdjustment` [true] | Lowers portal rendering when FPS is low. |
| `reduceFarPortalUpdates` [true] | Small portals far away are rendered only every 2nd or 3rd frame while you stand still and don't turn. |
| `renderYourselfInPortal` [true] | Show your own player through portals. |
| `enableCrossPortalSound` [true] | Hear sounds through portals. |
| `netherPortalOverlay` [false] | Draw the purple nether portal overlay on portal surfaces. |
| `lightVanillaNetherPortalWhenCrouching` [true] | Crouch to light a vanilla (non-see-through) nether portal. |
| `enableDatapackPortalGen` [true] | Custom portal generation from datapacks. |
| `portalSearchingRange` [128] | How far to search for an existing destination frame. |
| `enableServerPerformanceAdjustment` [true] | Lowers server-side portal chunk loading under load. |

Some options from the original mod do nothing in the port:
`useDepthClampForPortalRendering`, `compatibilityRenderMode`, `doCheckGlError`, `sharedBlockMeshBufferOptimization`
(the 26.3 renderer works differently), and `checkModInfoFromInternet` (the port never contacts the internet).
