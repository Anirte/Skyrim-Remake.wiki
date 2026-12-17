# Project Overview

## What it is

**Skyrim Remake** is a deep rework of Skyrim SE (AE 1.7.104) rendering and world systems on top of the [CreationEngineRaytracing](https://github.com/Gistix/CreationEngineRaytracing) (CERT) renderer. It is not a "graphics settings" mod: the game's sky, light, weather, water, particles, geometry, textures, grass and animation are rebuilt, and path tracing is built into the game itself.

Community Shaders is not required: my own layer starts the renderer, draws the frame and gives the result back to Skyrim. All shaders are my own; Community Shaders code is not used or copied.

## Main areas

- Sky, atmosphere, lighting and clouds.
- Landscape, geometry, materials, textures, grass and trees.
- Weather, water and environment particles: dust and flying leaves.
- Characters and animation; sound is research only for now.
- Path tracing, game testing and performance.

## The idea

1. **Full path tracing in the game.** Instead of old screen-space effects (SSAO, TAA, DOF and the like) the frame is drawn by path tracing with my own shader: light behaves physically.
2. **A coherent world.** Sky and clouds follow the weather; the weather prototype knows it is dry under a roof and wet in the rain.
3. **Modern geometry.** Small clusters instead of huge meshes, opacity micromaps for foliage, with a path toward Nanite-like meshes and voxels.
4. **Own grass and vegetation.** Grass is generated around the camera instead of a flat vanilla carpet.
5. **Newest technologies as a continuation:** neural textures (NTC), neural materials, faster indirect light, neural cloth movement.

## Development rig

- Game: Skyrim SE AE 1.7.104.
- GPU: NVIDIA RTX 4090, target resolution 3440×1440.
- Build: CMake + Visual Studio Build Tools, NVRHI, D3D12, dependencies via vcpkg.
- Agility SDK 1.619.5 (`D3D12Core.dll` next to the plugin), DXC for shaders.

## Working principles

- **No "magic constants"** without physical meaning and calibration.
- **I do not bring back Community Shaders** and do not copy its code; from the original sources I take only data structures.
- **Open technologies:** I prefer standards that work on any modern GPU, not one-vendor exclusives.
- **No CPU physics readback:** the game asks the GPU, not the other way round.

## What I deliberately do not do

- Bring back Community Shaders or copy its code.
- Re-enable vanilla screen-space effects (TAA/FXAA/SSAO/SSR/IBL/volumetric/DOF/lens flare).
- Fix bugs with "magic multipliers" without explanation.

More: [Current Features](Current-Features) and [Roadmap](Roadmap).
