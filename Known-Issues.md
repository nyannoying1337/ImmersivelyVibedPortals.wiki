# Known Issues

This is beta software. Besides the list below, expect bugs anywhere.

## Not supported yet
- **Sodium and Iris**: the mod refuses to load with them. Both exist for 26.3, and support is planned.
- **Third-person view through portals** is not ported.
- **Entities crossing a portal** are not cut at the portal plane (part of the entity may show on the wrong side).
- **Global portals from 1.21.1 worlds** are not migrated.

## Untested
Ported and compiling, but not tested in game yet: end portals, the portal wand, the portal helper, the command stick,
custom portal generation (datapacks), dimension stack settings when creating a world, most `/portal` commands.

## Harmless log messages
- `Chunk loading failure` messages from the chunk ticket system can appear; they are being looked into.

If you hit something not listed here, see [[Reporting Bugs]].
