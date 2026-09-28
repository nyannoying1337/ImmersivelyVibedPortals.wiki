# Configuration

The config file is `config/immersive_portals.json`. With [Mod Menu](https://modrinth.com/mod/modmenu) installed you can edit it in game.

Useful options (defaults in brackets):

| Option | What it does |
|---|---|
| `maxPortalLayer` [5] | How many portals deep a view is rendered (a portal seen through a portal is layer 2). Lower it if FPS is low. |
| `portalRenderLimit` [200] | Maximum number of portal views rendered per frame. |
| `enableClientPerformanceAdjustment` [true] | Lowers portal rendering when FPS is low. |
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
