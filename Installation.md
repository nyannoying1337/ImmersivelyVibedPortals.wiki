> [!WARNING]
> BETA: back up your worlds before installing.

# Installation

## Requirements
- Minecraft **26.3**
- Fabric Loader **0.19.5** or newer
- [Fabric API](https://modrinth.com/mod/fabric-api) **0.161.0+26.3** or newer
- Java **25**

DimLib and Cloth Config are bundled in the jar; you don't need to install them.

## Steps
1. Download the jar from [Modrinth](https://modrinth.com/mod/immersively-vibed-portals).
2. Put it and Fabric API into your `mods` folder.
3. Start the game. The mod is needed on **both the client and the server**.

## Incompatible mods
The mod refuses to load together with these (declared in `fabric.mod.json`):
- **Sodium** and **Iris** (support is planned)
- OptiFabric, Canvas, Cardboard, ResolutionControl, VMP, Gravity API, ViaFabric (1.19), Pehkui older than 3.4.1

## Upgrading from Immersive Portals 1.21.1
The mod id is still `immersive_portals`, so worlds and addons keep working, but:
- global portals saved by 1.21.1 (world wrapping, dimension stacks) are **not migrated** yet;
- nothing else about old worlds has been tested. Back them up.
