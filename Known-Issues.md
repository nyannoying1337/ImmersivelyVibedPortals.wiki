# Known Issues

This is beta software. Besides the list below, expect bugs anywhere.

## Sodium and Iris
- **Sodium** (0.9.2+) is supported and tested.
- **Iris** (1.11.6+) is supported. **Shaderpacks are experimental**: tested only with a minimal test pack so far.
  Programs a shaderpack doesn't have use Iris' own fallback shaders, which are not clipped at portals.
  Shaderpacks need the OpenGL graphics backend (an Iris requirement).
  Performance with heavy shaderpacks can be low, because every visible portal runs the pack once more.

## Not supported yet
- **Leashes and name tags** of entities crossing a portal are not cut at the portal plane.

## Untested
Ported and compiling, but not tested in game yet: the portal wand, the portal helper, the command stick,
custom portal generation (datapacks), dimension stack settings when creating a world, most `/portal` commands.

## Harmless log messages
- `Chunk loading failure` messages from the chunk ticket system can appear; they are being looked into.

If you hit something not listed here, see [[Reporting Bugs]].
