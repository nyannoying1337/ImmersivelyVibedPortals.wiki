# Known Issues

This is beta software. Besides the list below, expect bugs anywhere.

## Fixed in recent versions
- **Crash** when clicking the *Dimension Stack* button on the create world screen (More tab) in 6.1.0-beta.4 and older (fixed in 6.1.0-beta.5).
- **Dimension stack:** a dark red band at the overworld horizon, and portals seen from inside lava, water or powder snow showing as a clear/black rectangle, in 6.1.0-beta.5 and older (fixed in 6.1.0-beta.6: portals are fogged like terrain).
- **Dimension Stack screen** list cut off at the left edge with missing icons in 6.1.0-beta.5 and older (fixed in 6.1.0-beta.6).
- **See-through terrain:** blocks placed into empty space (e.g. with `/fill`) could stay invisible while a portal to a far part of the same dimension was rendered, in 6.1.0-beta.4 to beta.6 (fixed in 6.1.0-beta.7).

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

If you hit something not listed here, see [[Reporting Bugs]].
