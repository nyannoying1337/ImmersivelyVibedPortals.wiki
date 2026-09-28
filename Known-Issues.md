# Known Issues

This is beta software. Besides the list below, expect bugs anywhere.

## Sodium and Iris
- **Sodium** (0.9.2+) is supported and tested.
- **Iris** (1.11.6+) is supported. **Shaderpacks are experimental**: tested only with a minimal test pack so far.
  With shaders on, entities, block entities and particles right behind a portal's destination may show inside the portal.
  Shaderpacks need the OpenGL graphics backend (an Iris requirement).
  Performance with heavy shaderpacks can be low, because every visible portal runs the pack once more.

## Not supported yet
- **Third-person view through portals** is not ported.
- **Entities crossing a portal** are not cut at the portal plane (part of the entity may show on the wrong side).
- **Global portals from 1.21.1 worlds** are not migrated.

## Untested
Ported and compiling, but not tested in game yet: end portals, the portal wand, the portal helper, the command stick,
custom portal generation (datapacks), dimension stack settings when creating a world, most `/portal` commands.

## Harmless log messages
- `Chunk loading failure` messages from the chunk ticket system can appear; they are being looked into.

If you hit something not listed here, see [[Reporting Bugs]].
