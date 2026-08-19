# Architecture & Changelog

Technical breakdown of the Ray-MMD ReForge rendering pipeline and version history.

---

## 1. Pipeline Architecture

Ray-MMD ReForge utilizes a High Dynamic Range (HDR) Deferred Rendering pipeline:

```mermaid
graph TD
    A[Geometry & Material Passes] --> B[G-Buffer MRT Generation]
    B --> C[Hi-Z Depth Pyramid Construction]
    B --> D[Shadow Cascades & Contact Shadows]
    C --> E[Screen-Space Global Illumination SSGI 2.0]
    C --> F[Hierarchical Screen-Space Reflections SSR]
    B --> G[HBSSDO Ambient Occlusion]
    E --> H[HDR Deferred Lighting & Material Shading]
    F --> H
    G --> H
    D --> H
    H --> I[Separable SSSS Scattering & Subsurface]
    I --> J[Atmospheric Volumetric Fog]
    J --> K[AgX Filmic HDR Tonemapping]
    K --> L[Bloom & Panavision Lens Flares]
    L --> M[SMAA / TAA Anti-Aliasing]
    M --> N[Final LDR Output to Viewport]
```

---

## 2. G-Buffer Layout

| Render Target | Format | Channel Data |
| :--- | :--- | :--- |
| **GBuffer 5** | `A8R8G8B8` | RGB: Albedo, A: Material Type / Alpha |
| **GBuffer 6** | `A8R8G8B8` | RGB: View-Space Normal, A: Smoothness |
| **GBuffer 7** | `A8R8G8B8` | RGB: Specular / F0, A: Custom Data A |
| **GBuffer 8** | `A16B16G16R16F` | R: Linear Depth, G: Metalness, B: Custom Data B, A: Shading Model ID |

---

## 3. Version History

### v1.11.0
* **Procedural Vegetation & Foliage Wind Engine:** Real-time World Position Offset (WPO) vertex wind animation system built directly into `material_common_2.0.fxsub` with zero rigging/physics requirements. Includes 4 specialized presets in `Materials/Foliage/` (`material_leaves_tree.fx`, `material_grass.fx`, `material_vines.fx`, `material_palm.fx`). All shadows, depth, reflections, and SSGI light bounces animate synchronously.
* **Geometric Normal Variance Specular Anti-Aliasing:** Toksvig / Kaplanyan microfacet filtering via screen-space normal derivatives (`ddx`/`ddy`), eliminating specular flickering and pixel crawling on hair, jewelry, and detailed meshes.
* **Directional Bent-Normal Specular Occlusion:** Cone-traced directional ambient occlusion (Lagarde/Frostbite 2014) for IBL/SSR, preventing sky reflections from glowing inside crevices and clothing folds.
* **Thin-Film Wave Interference & Iridescence:** Airy multi-spectral optical phase shift for `ClearCoat` materials (`material_carpaint.fx`), creating realistic rainbow pearlescence and soap bubble/oil sheen effects.
* **Hi-Z Hierarchical Contact Shadows:** Complete rewrite using hierarchical depth traversal (`HiZ_TraceRayDetailed`), slope-scaled normal bias, and dual-hemisphere terminator fade (zero false wall artifacts).
* **Modular SSGI & Progressive Hi-Z LOD Gather:** Decoupled trace, filter, and resolve passes with multi-scale Hi-Z pyramid raymarching, up to 75m world radius, and Jimenez multi-bounce indirect illumination.
* **SSGI Visibility Masking Pass:** Dedicated `SSGIVisibilityMap` offscreen target with 11 mask presets (`Shadow/SSGI visibility 0.0.fx` ... `1.0.fx`) to eliminate unwanted bounce light from emissive/anime eyes.
* **Physically Based Dermal Absorption Profile:** Calibrated skin albedo reflectance and soft-knee photometric compression to eliminate unnatural fluorescent skin glow in bright GI scenarios.
* **Calibrated Eye Emissive & Socket Occlusion Isolation:** Restored expressive 0.85 eye iris self-illumination while exempting eye materials from deep orbital cavity SSDO darkening.
* **Multi-Scale Hi-Z HBAO & SSDO:** Direct MIP sampling from Hi-Z depth targets with sequential temporary register accumulation (<10 registers, resolving SM 3.0 X4505 limit).
* **Physical SSSS Translucency & Geometric Depth-Thickness:** Henyey-Greenstein forward transmission lobe, multi-spectral flesh absorption, and screen-space geometric thickness measurement along light rays.
* **Normal-Preserving Bilateral SSSS Filter:** Protects fine facial features (creases, eyelids, nostrils) from cross-boundary skin blur.
* **5-Tap Catmull-Rom Bicubic TAA:** Unreal Engine 5 standard temporal anti-aliasing reconstruction with Karis HDR anti-firefly luma weighting.
* **Karis 13-Tap Anti-Firefly Bloom Downsampling:** 5 overlapping bilinear box filter groups eliminating specular shimmering and sparkling on metal and jewelry.
* **Atmospheric & Volumetric IGN Dithering:** Interleaved Gradient Noise anti-banding jitter across all godrays, sky fogs, and volumetric cube/sphere haze.
* **Debug Controller Refactoring:** Moved `DebugController.fx` to project root for seamless native MME include path resolution.

### v1.10.1
* **Hi-Z Pyramid Integration:** Consolidated conservative min-depth pyramid generation for screen-space effects.
* **Hair & Skin BRDF Refinements:** Minor energy conservation fixes and stability tuning.

### v1.10.0
* **Modular Hi-Z Traversal Engine:** Clean-room hierarchical depth ray traversal architecture.
* **Optimized G-Buffer Packing:** Channel remapping and precision upgrades for SM 3.0 compatibility.

### v1.9.0
* **SSGI 2.0:** Dual-mode Global Illumination with 75m world reach, 180-degree Lambertian wrap, and photometric soft-knee compression.
* **Dual-Lobe Skin Specular:** MetaHuman/UE5 dual-specular lobe model.
* **Kajiya-Kay Hair BRDF:** Anisotropic hair highlights with tangent shifts and transmission color bleed.
* **AgX Tonemapping:** Official Blender 4.0 6th-order polynomial color science (16.5 EV).
* **Clean-Room Hi-Z SSR:** 100% independent hierarchical depth pyramid raymarching.
* **CONVEX_NORMAL Mode:** Refractive corneal dome correction for anime eye meshes.
* **Spectral Dispersion:** Wavelength-separated RGB chromatic aberration for glass.
* **Panavision Flares:** Anamorphic blue streak profile with exponential falloff.

### v1.8.0
* HBSSDO integration and Contact Shadow enhancements.
* Subsurface scattering performance pass.
* Shadow cascade filter radius tuning.
