# Glossary

Short explanations of the terms that appear on the other pages.

## Rendering

- **CERT (CreationEngineRaytracing)** — the ray tracing renderer the project is built on.
- **Community Shaders (CS)** — the well-known Skyrim graphics framework; this mod does not need it.
- **Path tracing (PT)** — drawing a frame by shooting rays from the camera that bounce off surfaces and collect real light.
- **Samples per pixel (SPP) / bounces** — how many rays are shot per pixel per frame and how many times a ray may bounce.
- **Radiance cache (SHaRC)** — remembers indirect light around a point so it does not have to be traced again.
- **NRD (NVIDIA Real-time Denoiser)** — removes noise from a ray-traced image; the mod uses its ReBLUR and Relax modes.
- **ReSTIR GI / ReSTIR PT** — techniques that reuse light samples from other pixels for smoother indirect light.
- **SER (Shader Execution Reordering)** — a DirectX 12 / NVIDIA feature that groups similar ray work to run faster.
- **Tonemap** — turning a high-range linear image into a picture a monitor can show (ACES Filmic, AgX, Reinhard, Raw).
- **ACEScg** — a wide colour space used while light is still linear.
- **Linear Lighting** — computing light in physical units instead of vanilla brightness tweaks.
- **Auto-exposure** — adapting brightness to the frame automatically, so dark scenes get lighter and bright ones darker.
- **Firefly** — a single bright pixel glitch in a noisy traced image.
- **Distance haze (aerial perspective)** — far objects fading into the air colour.
- **OMM (Opacity Micromap)** — a compact opacity map that lets rays skip the transparent parts of foliage.
- **NTC (Neural Texture Compression)** — RTX Kit neural texture compression (planned).
- **Neural Materials** — RTX Kit neural shaders that compute how a material looks (planned).
- **DLSS Ray Reconstruction (DLSS RR)** — NVIDIA neural image reconstruction for ray tracing (planned).
- **RTXDI, NRC, radiance cascades, MegaLights** — research directions for faster direct and indirect lighting.

## Geometry and world

- **Clusters (cluster BLAS)** — small pieces of a mesh that are ray traced separately instead of one huge mesh.
- **Nanite-like geometry (meshlet hierarchy / visibility buffer)** — a way to keep huge, detailed worlds fast and detailed at any distance.
- **Voxels (Voxel-Nanite)** — a voxel representation of distant terrain and objects, used instead of vanilla distant LOD.
- **HLOD** — simplified models for the far distance.
- **Floating origin / 64-bit coordinates** — research into keeping positions precise far from the map centre.
- **Fake lights** — vanilla "fill" lights that light nothing; the mod filters them out.
- **GrassCover** — procedural grass spawned around the camera in rings.
- **SWE** — shallow water equations, the basis of the planned interactive water.
- **NeDO** — a neural approach to cloth deformation, planned for character animation.
