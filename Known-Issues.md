# Known Issues

This is beta software. Besides the list below, expect bugs anywhere.

## Fixed in recent versions
- **Crash** when clicking the *Dimension Stack* button on the create world screen (More tab) in 6.1.0-beta.4 and older (fixed in 6.1.0-beta.5).
- **Dimension stack:** a dark red band at the overworld horizon, and portals seen from inside lava, water or powder snow showing as a clear/black rectangle, in 6.1.0-beta.5 and older (fixed in 6.1.0-beta.6: portals are fogged like terrain).
- **Dimension Stack screen** list cut off at the left edge with missing icons in 6.1.0-beta.5 and older (fixed in 6.1.0-beta.6).
- **See-through terrain:** blocks placed into empty space (e.g. with `/fill`) could stay invisible while a portal to a far part of the same dimension was rendered, in 6.1.0-beta.4 to beta.6 (fixed in 6.1.0-beta.7).
- **Missing terrain behind portals** when several portals in view lead to far-apart places of the same dimension (no terrain, or only a small patch), in 6.1.0-beta.7 and older (fixed in 6.1.0-beta.8).
- **Sky with a hard edge behind portals** (terrain loaded only 8 chunks behind the portal in front of you, while the view was rendered to the full render distance), in 6.1.0-beta.8 and older (fixed in 6.1.0-beta.9: the portal in front of you is loaded as far as the render distance, and views end in fog where their terrain ends).

## Sodium and Iris
- **Sodium** (0.9.2+) is supported and tested.
  Portals hidden behind blocks are skipped to save performance (6.1.0-beta.7+), but not with Sodium yet: there every portal in view is rendered.
- **Iris** (1.11.6+) is supported. **Shaderpacks are experimental**: tested with Complementary Reimagined r5.9.3 and BSL v10.1.8 in the automated visual test (portal views, mirrors, entities crossing portals), not in real gameplay yet.
  Shaderpacks need the OpenGL graphics backend (an Iris requirement).
  Performance with heavy shaderpacks can be low, because every visible portal runs the pack once more.

## Tested
Besides portal rendering, the automated feature test covers: the portal wand, portal helper, command stick,
breakable mirrors, custom portal generation from datapacks, the dimension stack screen when creating a world,
and every `/portal` subcommand (except `/portal debug`) runs without errors.

## Harmless log messages
- `Chunk loading failure` messages from the chunk ticket system can appear in 6.1.0-beta.3 and older (false alarms, fixed in 6.1.0-beta.4).

## Terrain missing behind a portal
Run `/imm_ptl_client_debug report_portal_views` twice (the first run turns it on) while looking at the portal, and include
the output in your report. It shows, for each portal view, sections without loaded chunks ("no chunk"), sections waiting
for their neighbors or for light, and terrain that isn't built ("uncompiled"), plus your performance level: at low FPS
(below about 30) much less terrain is loaded and rendered behind portals. Portals further than 5 blocks away load less terrain by design
(2/3 of the render distance within 15 blocks, 1/3 beyond, at most "indirect loading radius cap" chunks, 8 by default,
which can be raised in the config); their views end in fog there.

If you hit something not listed here, see [[Reporting Bugs]].
