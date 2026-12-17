# Skyrim Remake — Wiki

**Skyrim Remake** is a remake of Skyrim SE (AE 1.7.104) systems built on the [CreationEngineRaytracing](https://github.com/Gistix/CreationEngineRaytracing) renderer — **without Community Shaders**. Light is computed physically (path tracing), and the finished frame is handed back to Skyrim so the game still draws its particles and interface.

> **In short:** Windows, Skyrim SE (AE 1.7.104) and an NVIDIA RTX GPU with hardware ray tracing. The mod is in active development.

> **Status icons:** 🟢 works and confirmed in game · 🟡 built, but still needs a check in game · ⬜ planned.
> "In the code" does not mean "accepted": a feature is marked 🟢 only after it has been seen working in the game.

## Sections

| Page | What it is about |
|---|---|
| [Project Overview](Project-Overview) | What the project is, what it aims for, on what hardware it runs |
| [Current Features](Current-Features) | What already works today, in plain words |
| [Roadmap](Roadmap) | What is planned next, by area |
| [Frame Architecture](Frame-Architecture) | How one frame is drawn, from the game to the screen |
| [Glossary](Glossary) | What the abbreviations mean |

## What already works

- 🟢 **Path tracing in the game** — old screen-space effects are switched off; the picture is rendered by my own path tracer. Community Shaders is not needed.
- 🟢 **Light and sky** — physically plausible light, sun that follows the seasons, two moons with phases, candles and windows as light sources, clouds, aurora, light shafts.
- 🟡 **Modern geometry** — static objects are split into small pieces for faster ray tracing, foliage uses opacity micromaps. Still being checked in game.
- 🟡 **Grass** — generated around the player in three rings (up to ~107,000 blades); the far ring is experimental.
- 🟡 **Local weather** — prototype: it stays dry under a roof, puddles and snow build up, rain and wind particles.
- 🟢 **In-game tools** — `End` menu with a performance overlay, a frame inspector, and a shader cache that speeds up start-up.

## What is planned

- Geometry: clusters for trees and grass, no vanilla distant LOD, modern texture compression (NTC).
- Weather stages, interactive water (waves, surf, splashes), dust and flying leaves, footprints.
- Animation: characters no longer clip through walls, neural cloth movement.
- Faster indirect light, higher frame rate, DLSS Ray Reconstruction.
- Sound — research only for now.

## Project areas

| Area | What it is about |
|---|---|
| Game testing and optimization | Full play sessions, measurements, finding and fixing problems |
| Sky and atmosphere | Brightness, distance haze, time of day |
| Clouds | Quality in motion and speed |
| Landscape, geometry and textures | Making the world render faster and look better |
| Grass and trees | Grass, trees, wind |
| Weather | Local weather |
| Water | Rivers, lakes, shores |
| Particles | Dust, leaves, footprints, splashes |
| Character animation | How characters move and render |
| Sound | Research only |

## Where to find more

- Source code and documents: the `CreationEngineRaytracing/docs` folder of this repository.
