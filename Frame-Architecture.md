# How a Frame Is Built

This page explains what happens between the moment Skyrim starts drawing a new frame and the moment that frame appears on the screen. It is an overview of the machinery that sits behind the mod, written for curious players rather than for developers.

## The short version

1. Skyrim draws the world with its old DirectX 11 renderer: geometry, materials, lights.
2. At the moment the world is drawn — but particles, water surfaces and interface are not yet — my own renderer steps in.
3. That renderer draws the same scene, from the same camera, with path tracing on a DirectX 12 device: light, shadows, reflections, sky and clouds.
4. The traced picture is brought to a displayable range (exposure and tonemapping) and placed into the game's own frame. The same pass writes the ray-traced depth, so everything Skyrim draws afterwards knows what is hidden behind what.
5. Skyrim draws its particles, fire, water and interface on top and shows the finished frame.

From the player's point of view nothing of this is visible: no separate window, no overlay, no "renderer" to switch to. The game simply starts looking like a ray-traced game.

## Why at this exact moment

Skyrim assembles a frame from many passes, and they are not equally easy to replace. The world geometry, the shadows and the light are exactly what path tracing is good at — so they are replaced entirely. But fire, smoke, water surfaces and the interface are made of thousands of small engine-drawn pieces that the game itself handles best and most reliably; those are left to Skyrim.

So there is only one sensible place to hand the frame over: after the world is complete and before the transparent extras and the UI are drawn. At that point I hook into the game, take the camera and the scene, render the frame my way and put it back, so that Skyrim can continue drawing the rest on top.

## What the path tracer draws

Rays leave the camera, hit surfaces, bounce and collect real light — including the light that bounced off a wall or came in through a window. Materials decide how much light bounces back and in which direction, foliage lets light pass through, the sky and clouds are computed by my own atmosphere model, and lamps, candles, windows and the two moons take part in lighting the scene like real light sources.

A ray-traced frame with few samples per pixel is noisy, so a denoiser (NVIDIA NRD) smooths it out, and a radiance cache (SHaRC) helps indirect light look stable from frame to frame. Because the picture is now fully authoritative, the old screen-space effects — SSAO, SSR, TAA, depth of field and the rest — are switched off: they would only contradict the traced image and leave "ghosts" behind the camera.

## How the result gets back into the game

Skyrim only knows how to work with DirectX 11, while the new renderer lives in DirectX 12. A small compatibility layer keeps both worlds in step: it wraps the game's device over the DirectX 12 one, lets the engine draw as usual, and between passes hands the frame to my renderer.

The traced image is combined into the game's main frame in one composite pass. That pass is the only place where tonemapping and exposure happen, and it also clears stale upscaling and shadow masks left in the game's buffers. Ray-traced depth is written into the game's depth buffer, which is what makes vanilla particles disappear behind walls correctly instead of glowing through them. After that the engine draws its particles and interface, presents the frame, and a proxy swaps it onto the screen.

## Diagram

```
Skyrim draws the world (D3D11)
        │  "world ready, particles and UI not yet"
        ▼
My path tracer (D3D12)
        │  light, materials, sky, clouds, denoise
        ▼
Tonemap and composite into the game's frame
        │  exposure, colour conversion, ray-traced depth
        ▼
Skyrim draws particles and UI ──► screen
```

## Why it is built this way

- **Tonemapping happens in exactly one place.** Converting linear light to a monitor picture twice, or with the wrong colour matrix, turns the image green or washed out — so only the composite pass does it.
- **The camera comes from one source.** Mixing position from one place and rotation from another makes the picture shiver and makes the view drift away while the character stands idle.
- **UI and particles stay native.** The game draws its own interface and effects, without transparency tricks or replacements, so mods that touch the HUD keep working.
- **Ray-traced depth drives occlusion.** Fire, smoke and water look right behind walls and edges because the game's own depth now comes from the traced image.
- **No old effects in the background.** Leaving vanilla screen-space passes enabled would keep stale data from previous frames on screen.
- **Shaders are compiled once and cached.** The most important ones are prepared before the main menu, the rest in the background, so the game does not stutter later.

## Where the pieces live

- `src/` — the plugin itself: host layer, render passes, scene, materials, geometry, weather and remake features.
- `shaders/` — my shaders: path tracer, atmosphere, weather; `shaders/old/` keeps the original CERT shaders for reference only.
- `interop/` — data structures shared between the plugin and the shaders.
- `docs/` — project documents: audit, plans, file map.
- `extern/` — third-party libraries.
