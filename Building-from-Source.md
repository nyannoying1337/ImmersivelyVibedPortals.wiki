# Building from Source

You need **JDK 25** and Git.

```
git clone -b port/26.3 https://github.com/nyannoying1337/DimLib.git
git clone -b port/26.3 https://github.com/nyannoying1337/ImmersivelyVibedPortals.git
cd ImmersivelyVibedPortals
./gradlew build
```

The build uses the DimLib checkout next to it (`../DimLib`); pass `-Pdimlib_path=<path>` to use another location.
The jar is in `build/libs/`.

## Running
- `./gradlew runClient` starts a development client.
- `./gradlew runClientGameTest [-PipBackend=opengl|vulkan]` runs the automated visual test: it builds portal scenes,
  takes screenshots from fixed camera positions and writes them to `build/visual-test/<backend>/`.

## Design
Minecraft 26.x has a new graphics layer (OpenGL or Vulkan, no stencil buffer), so portal rendering was redesigned:
portal views are rendered into offscreen images before the main view, and the portal surfaces show them.
See [docs/rendering-26.3.md](https://github.com/nyannoying1337/ImmersivelyVibedPortals/blob/port/26.3/docs/rendering-26.3.md).
