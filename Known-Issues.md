# Known Issues

This is beta software. Besides the list below, expect bugs anywhere.

## Sodium and Iris
- **Sodium** (0.9.2+) is supported and tested.
- **Iris** (1.11.6+) is supported. **Shaderpacks are experimental**: tested with Complementary Reimagined r5.9.3 and BSL v10.1.8 in the automated visual test (portal views, mirrors, entities crossing portals), not in real gameplay yet.
  Shaderpacks need the OpenGL graphics backend (an Iris requirement).
  Performance with heavy shaderpacks can be low, because every visible portal runs the pack once more.

## Untested
Ported and compiling, but not tested in game yet: dimension stack settings when creating a world,
most `/portal` commands. (The portal wand, portal helper, command stick, breakable mirrors and custom portal
generation from datapacks are covered by the automated feature test.)

## Harmless log messages
- `Chunk loading failure` messages from the chunk ticket system can appear in 6.1.0-beta.3 and older (false alarms, fixed in 6.1.0-beta.4).

If you hit something not listed here, see [[Reporting Bugs]].
