# Current Features

What the mod can do as of 17 December 2026. 🟢 works and confirmed in game · 🟡 built, still needs a check in game.

## Rendering

### 🟢 Path tracing without Community Shaders

Skyrim normally fakes light with cheap screen-space tricks. Here the frame is drawn by path tracing: rays leave the camera, bounce off surfaces and collect real light. My own layer starts the renderer, renders the frame and puts it into the Skyrim frame at the moment the world is drawn — but before particles and interface. Then the game draws its particles and HUD on top.

### 🟢 Own path tracer

Switched on by the `RemakePipeline` setting. It has:
- a radiance cache (SHaRC) — a cheap approximation of light bouncing between surfaces;
- a denoiser (NVIDIA NRD: ReBLUR or Relax);
- a switch back to the old renderer for comparison.

### 🟢 One tonemap and predictable exposure

The whole image goes through tonemapping in exactly one place — when the traced frame is put into the game's frame. Modes: ACES Filmic, AgX, Reinhard, Raw. Auto-exposure looks at the average brightness of the frame; the frame inspector shows the values it uses.

### 🟢 Steady camera

Camera position and rotation come from a single game source. Mixing sources makes the picture shiver and the view float away when the character is idle.

### 🟢 Fire, particles and interface

Ray-traced depth is written into the game's buffer, so vanilla fire, smoke and water are correctly hidden behind walls. The interface is drawn by the game itself, natively, without transparency tricks.

## Light

### 🟢 Linear lighting and ACEScg

Light is calculated in physically meaningful linear units (ACEScg) instead of vanilla brightness tweaks: `enableLinearLighting`, `enableACEScg`.

### 🟢 Sun, moons, candles, windows

- **Sun** — follows the in-game calendar, changes colour from warm at sunrise to neutral at noon, gets dimmer with weather.
- **Two moons** — Masser and Secunda with phases over a 24-day cycle.
- **Candles** — found automatically in each cell, flicker, up to 32 extra light sources.
- **Windows** — a narrow bright beam on the sunny side during the day; wide and cool in shade and at night.

### 🟢 Filtering fake lights

Skyrim contains many "fill" lights that light nothing. Rules drop them while keeping real light sources; the rules also cover mods.

### 🟡 Point light calibration

Still to finish: the exact brightness of point lights and taming single bright pixels without touching direct highlights.

## Sky and atmosphere

### 🟢 Own atmosphere

Fully my own: transmittance, multi-scattering, sky view and hemisphere tables; clouds with fluid simulation and light shafts; aurora. Everything is driven by the game's sky and weather.

### 🟡 Still in the sky

Distance haze, even sky brightness together with auto-exposure, aurora after a regression, cloud optimization. Square cloud artifacts are already fixed.

## Geometry

### 🟢 Opacity micromaps (OMM)

For foliage, transparency is baked on the GPU: leaves and branches are not traced as solid triangles, which speeds up ray tracing and looks cleaner. The log prints `[OMM] GPU bake enabled=true`.

### 🟡 Static geometry clusters

Static objects are split into small clusters instead of one huge mesh — this should make heavy scenes render faster. It is implemented, but there is a transform problem: with `clusterblas=1` the world shows either a hole in the ground or floating rocks. Until this is fixed, clustering is not considered accepted.

### 🟢 Terrain culling

The game's terrain height map is used to quickly skip everything hidden behind hills — for the scene, acceleration structures and grass.

### 🟡 Meshlet hierarchy groundwork

The data format for a meshlet hierarchy is declared, and the CPU side already prepares meshlet data with a root node. The full GPU hierarchy, visibility buffer, LOD streaming, HLOD and voxel traversal are planned.

## Grass and vegetation

### 🟡 GrassCover

Procedural grass spawned around the camera:
- three rings, 65,536 + 25,600 + 16,384 = up to 107,520 blades;
- six templates (near and mid detail);
- the far ring (88–228 m) is a prototype based on terrain heights;
- culling out of view, hidden by terrain, and on roads.

Status: speed, stability and road fixes have not yet been confirmed in game. The game's own grass instances are still used as well.

## Weather

### 🟡 Local weather (prototype)

- regional weather field with a 1.5 km step: temperature, humidity, wind, seasonal and daily cycle;
- local zones (canopies, roofs): less rain under a roof, wind can pass through;
- two GPU particle generators: ground (rays down onto geometry) and sky (rain and snow trajectories);
- water and snow accumulation on a 128×128 grid (0.5 m cells, a 64×64 m square around the camera);
- haze and thundercloud glow; vanilla precipitation is hidden.

Status: built and compiles, not checked in game. Weather stays under Skyrim's control — `fw` and scripted thunderstorms must keep working.

## In-game tools

### 🟢 `End` menu and performance overlay

A `Pass | CPU | GPU` overlay, preset toggles, a debug tab, the frame inspector and a settings bridge. There is also a separate overlay showing how much time each engine shader takes.

### 🟢 Shader cache and start-up

Shaders are compiled by DXC and cached in memory and on disk. Warm-up is two-phase: critical variants before the menu, the rest in the background.

### 🟢 Agility SDK 1.619.5

`D3D12Core.dll` and the debug layer ship next to the plugin; the D3D12 debug layer can be enabled.

### 🟢 Frame dumps and diagnostics

Path-traced frame dumps, counters and CSV dumps (for example, the light list of a cell), tonemap telemetry, and a probe of the centre pixel (with the own path tracer).
