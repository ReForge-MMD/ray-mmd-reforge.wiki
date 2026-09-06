# Configuration Guide (`ray.conf`)

`ray.conf` is the master configuration file located in the root directory of Ray-MMD ReForge. It controls the engine's core features, shader compilation passes, quality presets, and default tonemappers.

---

## 1. Global Illumination (SSGI 3.0)

```hlsl
// Global Illumination (Screen-Space Raytraced GI)
// 0 : Disabled
// 1 : Accent    // Clean, focused local contact bounces & emissive glow
// 2 : Indirect  // UE5-style Multi-Bounce Global Illumination & ambient room radiance
#define GI_ENABLE 2

// GI Quality (SSGI 3.0 3D Hemisphere Raymarching Presets)
// 1 : Low       (Ray Steps: 12; Ray Count: 4)  - Fast preview, prevents geometry skipping
// 2 : Medium    (Ray Steps: 12; Ray Count: 8)  - Balanced real-time viewport performance
// 3 : High      (Ray Steps: 14; Ray Count: 12) - Rich indirect bounce for complex scenes
// 4 : Cinematic (Ray Steps: 16; Ray Count: 20) - Maximum fidelity for high-resolution renders
#define GI_QUALITY 1

// Specular GI: reuses the denoised GI radiance as a local indirect specular term (Fresnel-weighted).
// Fills colored indirect reflections on rough surfaces where mirror SSR misses and the IBL cubemap is too blurry.
// 0 : Disabled
// 1 : Enable
#define SSGI_SPECULAR_GI 1
```

* **`GI_ENABLE 1 (Accent)`:** Ideal for outdoor scenes and stylized projects where only local micro-bounces and emissive neon glow are needed.
* **`GI_ENABLE 2 (Indirect)`:** Ideal for indoor scenes, rooms, and high-fidelity cinematic rendering with wide diffuse bouncing across the environment.
* **`GI_QUALITY`:** Configures stratified 3D hemisphere ray counts and step density. Level 1–2 is recommended for interactive viewport playback; Level 3–4 is recommended for final offline video export.
* **`SSGI_SPECULAR_GI 1`:** Fills colored indirect reflections on rough surfaces where mirror SSR misses and the IBL cubemap is too blurry. Automatically disabled for skin, glass, and emissive materials.

---

## 2. Ambient Occlusion & Directional Occlusion

```hlsl
// Method for Ambient Occlusion
// 0 : SSAO / SSDO (Original Ray-MMD)
// 1 : HBSSDO (Horizon-Based Screen-Space Directional Occlusion, Reforge Edition)
// 2 : GTAO (Ground-Truth Ambient Occlusion + GTSO, Jimenez / Activision)
#define SSAO_TYPE 2

// Screen Space Directional Occlusion Samples
// 0 : None
// 1 :  8 samples
// 2 : 12 samples
// 3 : 16 samples
// 4 : 20 samples
// 5 : 24 samples
// 6 : 28 samples
#define SSDO_QUALITY 6

// Temporal Denoising for Ambient Occlusion (HBAO / SSDO / GTAO)
// Reprojects ambient occlusion history across frames to eliminate micro-shimmering
// 0 : Disabled
// 1 : Enabled (Rock-solid stabilized contact occlusion)
#define AO_TEMPORAL_DENOISE 1

// Top-Down Sky Visibility / Heightfield Ambient Occlusion (Snowdrop Engine / GDC 2016)
// Captures long-range macro ambient occlusion from large overhead structures (bridges, roofs, canopies, tunnels)
// preventing outdoor skylight / ambient IBL from leaking into covered spaces.
// 0 : Disabled
// 1 : Enabled (Fast 4-direction horizon search)
// 2 : Enabled (Cinematic 8-direction cone-tracing)
#define SKY_VISIBILITY_ENABLE 2
```

* **`SSAO_TYPE 2 (GTAO)`:** Upgraded to reference XeGTAO architecture with cosine horizon integration and Jimenez multi-bounce color approximation.
* **`AO_TEMPORAL_DENOISE 1`:** Stabilizes occlusion by accumulating temporal history across frames using view-projection reprojection and 3x3 neighborhood box clamping.
* **`SKY_VISIBILITY_ENABLE`:** Snowdrop Engine heightfield macro occlusion. Level 1 provides high-performance 4-direction horizon testing; Level 2 provides 8-direction cinematic cone tracing. Controlled dynamically in MMD via `SkyVisibilityController.pmx`.

---

## 3. Screen Space Reflections (McGuire 2D DDA SSR) & Refraction

```hlsl
// Screen Space Reflection (McGuire & Mara 2014 2D DDA Screen-Space Ray Tracing)
// 0 : Disabled
// 1 : Low (64 steps, optimized for near objects / performance)
// 2 : Medium (128 steps, balanced general quality)
// 3 : High (256 steps, long distance precision)
// 4 : Ultra (384 steps, cinematic long-distance precision)
#define SSR_QUALITY 4

// Screen-Space Refraction for glass & water materials (SHADINGMODELID_GLASS).
// Traces the refracted ray using Newton's root-finding method (Mayer et al. 2026)
// to find the true 3D background intersection instead of a flat screen offset.
// 0 : Disabled (flat screen-offset refraction)
// 1 : Enable (Newton's Method)
#define GLASS_REFRACTION 1
```

* **`SSR_QUALITY`:** McGuire & Mara 2D DDA ray traversal with hybrid bisection & secant root-finding and subpixel binary refinement. Resolves mirror and glossy reflections at full LOD 0 without contact gaps or jitter grain.
* **`GLASS_REFRACTION 1`:** Traces refracted rays directly against native G-buffer depth using Mayer et al. (2026) Newton's method root-finding in 3–4 iterations with wavelength chromatic dispersion.

---

## 4. Diffuse BRDF Model & Subsurface Scattering

```hlsl
// Diffuse BRDF Model
// 0 : Disney / Burley (Empirical diffuse retroreflection)
// 1 : EON (Energy-preserving Oren-Nayar, Portsmouth et al. JCGT 2025)
#define DIFFUSE_BRDF_TYPE 1

// Screen Space Subsurface Scattering
// 0 : None
// 1 : Enable
#define SSSS_QUALITY 1
```

* **`DIFFUSE_BRDF_TYPE 1 (EON)`:** Portsmouth, Kutz & Hill (JCGT 2025) energy-preserving diffuse BRDF preserving bounce energy across high roughness angles.
* **`SSSS_QUALITY 1`:** Multi-spectral separable subsurface scattering with Henyey-Greenstein forward transmission and dermal chromatic dispersion.

---

## 5. Shadow Quality, PCSS Soft Shadows & Water Caustics

```hlsl
// Sun Shadow Quality (Cascaded Shadow Maps)
// 0 : None
// 1 : Low    ( 512 * 4)
// 2 : Medium (1024 * 4)  (Default)
// 3 : High   (2048 * 4)
// 4 : boom!  (4096 * 4)
// 5 : boom!! (8192 * 4)
#define SUN_SHADOW_QUALITY 2

// Percentage-Closer Soft Shadows (PCSS) for Sun Light
// Contact-hardening soft shadows: sharp contact at caster base, smoothly diffusing into soft penumbra.
// 0 : Disabled (Standard uniform PCF)
// 1 : Low    (12 Blocker / 16 PCF)
// 2 : Medium (16 Blocker / 25 PCF)
// 3 : High   (25 Blocker / 32 PCF)
// 4 : Ultra  (32 Blocker / 48 PCF)
#define SUN_SHADOW_PCSS_ENABLE 4

// Contact Shadows (Screen-Space Contact Shadows)
// 0 : Disabled
// 1 : Enabled ( 8 steps)
// 2 : Enabled (12 steps)
// 3 : Enabled (16 steps)
#define CONTACT_SHADOW_QUALITY 3

// Screen-Space Global Shadows (SSGS)
// 0 : Disabled
// 1 : Enabled (16 steps, ~3m range)
// 2 : Enabled (24 steps, ~8m range)
// 3 : Enabled (32 steps, ~15m range)
#define SSGS_QUALITY 3

// Screen-Space Directional Water Caustics
// 0 : Disabled
// 1 : Enabled
#define WATER_CAUSTICS_ENABLE 1
```

* **`SUN_SHADOW_PCSS_ENABLE`:** Real-time contact-hardening soft shadows with world-space cascade continuity.
* **`WATER_CAUSTICS_ENABLE`:** Directional wave curvature caustics on submerged surfaces with `CausticsController.pmx`.

---

## 6. HDR Tonemapping Operators

```hlsl
// Tonemap Operator
// 0 : Linear (None)
// 1 : Reinhard
// 2 : Hable (Uncharted 2)
// 3 : Uncharted2
// 4 : Hejl2015
// 5 : ACES-sRGB
// 6 : NaughtyDog
// 7 : ACES-Fitted
// 8 : AgX (Troy Sobotka / Blender 4.0 - Default)
#define HDR_TONEMAP_OPERATOR 8
```

---

## 7. Camera Optics & Post-Processing

```hlsl
// Spectral / Chromatic Dispersion Bloom
// 0 : None
// 1 : Subtle Cinematic Fringe
// 2 : Anamorphic Spectral Fringe
// 3 : Strong Sci-Fi Prism Bloom
#define HDR_BLOOM_SPECTRAL_MODE 1

// Filmic Halation (Film Emulsion Red-Orange Highlight Bleed)
// 0 : None
// 1 : Subtle 35mm Cine Halation // warm Kodak Vision3 emulsion glow
// 2 : Rich Vintage Film Halation
#define FILMIC_HALATION_MODE 1

// Anamorphic Lens Flare
// 0 : None
// 1 : Panavision Anamorphic Flare Profile (Default)
// 2 : Multi-Streak Star Flare
#define HDR_STAR_MODE 1

// Camera Motion Blur (Screen-Space Velocity Blur)
// 0 : Disabled
// 1 : Camera Velocity Only
// 2 : Camera + Object Velocity (VelocityMap)
#define POST_MOTION_BLUR_ENABLE 0

// Anti-Aliasing Mode
// 0 : None
// 1 : FXAA
// 2 : SMAAx1-medium
// 3 : SMAAx1-high  (Default)
// 4 : SMAAx2-medium
// 5 : SMAAx2-high
// 6 : TAA (Temporal Anti-Aliasing)
// 7 : G-DLAA (Hybrid Geometric & Directional AA)
#define AA_QUALITY 3
```

