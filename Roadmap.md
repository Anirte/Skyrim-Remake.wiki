# Roadmap

What is planned, in plain words, by area. Being on the list does not mean work has started — some items are research ideas collected from reference talks and notes, woven into the area they belong to.

> **Status icons:** 🟢 done · 🟡 built, waiting for a check in game · ⬜ planned or postponed.

## Where the work is right now

The nearest things are: confirming grass in game (the two base rings and the road fix), solving the cluster transform problem, checking the local weather prototype, restoring the aurora, speeding up the clouds, calibrating sky brightness and haze, and finishing the test harness. Everything else follows the areas below.

## Rendering

*Goal: a clean, physically correct image with faster indirect light and a steady frame rate.*

- ⬜ **Faster indirect light** — lamps feed the radiance cache directly and rays focus on openings and windows so indirect light converges faster at a low sample count. Research: sample interface for ReSTIR PT, RTXDI, NRC, radiance cascades, stochastic direct lighting in the spirit of MegaLights.
- ⬜ **Image reconstruction and upscaling** — evaluate DLSS Ray Reconstruction and other reconstruction methods.
- ⬜ **Performance** — compare the own path tracer with the legacy one, with ReSTIR GI, SER, opacity micromaps and upscaling.
- ⬜ **Retiring the legacy path** — drop the old renderer once the own path tracer matches it in quality.
- ⬜ **Robustness check** — "the frame does not break when X is turned off", a regression habit from the BlackSpace approach.

## Light

*Goal: light behaves physically everywhere, from the sun to a single candle.*

- 🟡 **Point light calibration** — finish exact brightness and taming single bright pixels without touching direct highlights.
- ⬜ **Fake window interiors** — night glow behind windows without real geometry, using parallax techniques.

## Sky and atmosphere

*Goal: a coherent sky that follows weather and time of day.*

- ⬜ **Brightness and distance haze** — distance haze table and even sky brightness together with auto-exposure.
- ⬜ **Aurora** — restore after a regression.
- ⬜ **Clouds** — make faster without losing quality.

## Geometry, textures and landscape

*Goal: the world renders fast and looks natural at any distance.*

- ⬜ **Static clusters** — solve the transform problem where the world shows either a hole in the ground or floating rocks, then re-test.
- ⬜ **Clusters for trees and grass** — the same small pieces for animated foliage.
- ⬜ **Voxels instead of vanilla distant LOD** — a voxel representation of distant terrain and objects, built automatically with a cache on disk and a seamless transition at a distance.
- ⬜ **Nanite-like geometry** — meshlet hierarchy, visibility buffer and level-of-detail streaming; voxels become the coarse levels of the same hierarchy. Research: meshoptimizer, mesh compression, virtual geometry and virtual textures.
- ⬜ **Textures and materials** — neural texture compression (NTC), filtering for foliage, own height and porosity maps compatible with Neural Materials.
- ⬜ **Terrain seams** — remove the visible seam between terrain and rocks.
- ⬜ **Precision at map edges** — camera-relative rendering; research into 64-bit coordinates and floating origin.

## Grass and vegetation

*Goal: living grass around the player that stays cheap.*

- 🟡 **Base rings** — confirm the two base rings and the shader fixes in a playtest.
- 🟡 **Grass on roads** — the fix is waiting for a check in game.
- ⬜ **Far ring** — stabilize the far grass prototype.
- ⬜ **Pine bug** — pines are treated as solid in path tracing.
- ⬜ **Optimizations** — skip grass for secondary bounces and the radiance cache.

## Weather and water

*Goal: weather that shapes the world, and water that behaves like water.*

- ⬜ **Weather stages** — after the prototype check: compatibility with Skyrim's weather changes, terrain, materials, water runoff, snow drifting, smoke, lightning with thunder, saved state and moving weather zones.
- ⬜ **Interactive water** — river flow and water around rocks, ripples from footsteps, boats and arrows, surf, splashes and foam, depth absorption and wet shores.
- ⬜ **Shoreline and ocean** — general rework of water and shores. Research: Crimson Desert / BlackSpace water, shallow-water simulation (SWE), wave particles, ocean systems.

## Particles and environment

*Goal: the air feels alive and reacts to the world.*

- ⬜ **Particles** — dust, midges, flying leaves and splashes that collide with the world and know about weather, material, wetness and wind.
- ⬜ **Footprints** — steps leave marks with a memory of mud, blood, water and snow; decals change how the surface looks.
- ⬜ **Readable effects** — clear, believable look of water, fire, smoke and fog. Research: Alan Wake 2 / Death Stranding 2 approaches.

## Characters and animation

*Goal: characters move naturally and never clip through the world.*

- ⬜ **Anti-clipping** — characters predict their path and avoid walls, weapons and each other.
- ⬜ **Neural cloth** — a small neural network before skinning removes clipping, stitches seams and binds cloth to physics bones (NeDO approach).

## Tools and testing

*Goal: every change is proven in game.*

- 🟡 **Test harness** — a tool that shows what is happening and has a Stop button.
- ⬜ **Repeatable camera set and metrics** — fixed camera angles and measurements across the game: brightness, colour balance, stage timings, fireflies, no GPU hangs.
- ⬜ **Visual diagnostics** — extend to water, fire, smoke and fog.
- ⬜ **Cleanup** — remove the old shader folder, stale files and backups from the mod.

## Sound

*Goal: understand how sound should react to the reworked world.*

- ⬜ **Research only** — studying the sound environment, no implementation planned yet.
