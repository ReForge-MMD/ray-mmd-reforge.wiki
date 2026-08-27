# Configuration Guide (`ray.conf`)

`ray.conf` is the master configuration file located in the root directory of Ray-MMD ReForge. It controls the engine's core features, shader compilation passes, quality presets, and default tonemappers.

---

## 1. Global Illumination (SSGI 2.0)

```hlsl
// Global Illumination (Screen-Space Raytraced GI)
// 0 : Disabled
// 1 : Accent    // Clean, focused local contact bounces & emissive glow
// 2 : Indirect  // UE5-style Multi-Bounce Global Illumination & ambient room radiance
#define GI_ENABLE 2

// GI Quality (Ray-LAB SSGI Presets)
// 1 : 4 directions * 4 samples
// 2 : 6 directions * 4 samples
// 3 : 8 directions * 4 samples   (Default / Recommended)
// 4 : 6 directions * 8 samples
// 5 : 8 directions * 8 samples
// 6 : 12 directions * 12 samples
// 7 : 16 directions * 16 samples
#define GI_QUALITY 3

// Specular GI (Fresnel-weighted indirect specular from denoised GI radiance)
// 0 : Disabled
// 1 : Enable
#define SSGI_SPECULAR_GI 1
```

* **`GI_ENABLE 1 (Accent)`:** Ideal for outdoor scenes and stylized projects where only local micro-bounces and emissive neon glow are needed.
* **`GI_ENABLE 2 (Indirect)`:** Ideal for indoor scenes, rooms, and high-fidelity cinematic rendering with wide diffuse bouncing across the environment.
* **`GI_QUALITY`:** Controls angular direction count and radial step count. Quality 3 offers a sweet spot between performance and fidelity.
* **`SSGI_SPECULAR_GI 1`:** Fills colored indirect reflections on rough surfaces where mirror SSR misses and the IBL cubemap is too blurry. Automatically disabled for skin, glass, and emissive materials.

---

## 2. Ambient Occlusion & Directional Occlusion

```hlsl
// Method for Ambient Occlusion
// 0 : SSAO / SSDO (Original Ray-MMD)
// 1 : HBSSDO (Horizon-Based Screen-Space Directional Occlusion, Reforge Edition)
#define SSAO_TYPE 1

// Screen Space Directional Occlusion Samples
// 0 : None
// 1 :  8 samples
// 2 : 12 samples
// 3 : 16 samples   (Default)
// 4 : 20 samples
// 5 : 24 samples
// 6 : 28 samples
#define SSDO_QUALITY 3

// Temporal Denoising for HBAO / SSDO
// 0 : Disabled
// 1 : Enabled (Default - Rock-solid stabilized contact occlusion)
#define HBAO_TEMPORAL_DENOISE 1
```

* **`SSAO_TYPE 1 (HBSSDO)`:** Evaluates continuous horizon angles in screen space, computing directional occlusion with soft bent normals. Eliminates haloing artifacts common to classic SSAO.
* **`HBAO_TEMPORAL_DENOISE 1`:** Stabilizes horizon-based occlusion by accumulating temporal history across frames using view-projection matrix reprojection and neighborhood box clamping. Eliminates shimmering on fine clothing folds and hair strands.

---

## 3. Screen Space Reflections (Hi-Z SSR) & Glass Refraction

```hlsl
// Screen Space Reflection (Hi-Z Screen-Space Reflections)
// Experimental: suitable for local, rough reflections only. Screen-space data
// cannot reflect off-screen or hidden geometry; a mirror floor may show gaps
// and distortions. Disabled by default for stable rendering.
// 0 : Disabled
// 1 : 8 samples
// 2 : 16 samples
// 3 : 32 samples
#define SSR_QUALITY 0

// Screen-Space Refraction for glass materials (SHADINGMODELID_GLASS).
// 0 : Disabled (flat screen-offset refraction)
// 1 : Enable
#define GLASS_REFRACTION 1
```

* Ray-MMD ReForge uses a 10-level conservative hierarchical depth pyramid. `SSR_QUALITY 3` enables 32 Hi-Z raymarch iterations with 5-tap Gaussian roughness pyramid filtering.
* **`GLASS_REFRACTION 1`:** Traces the refracted ray through the Hi-Z depth pyramid to find the true background point instead of a flat screen-space offset, falling back to the flat path on miss. Fully independent of GI/SSR — it builds its own Hi-Z pyramid when neither `GI_ENABLE` nor `SSR_QUALITY` is active.

---

## 4. Subsurface Scattering (SSSS)

```hlsl
// Screen Space Subsurface Scattering
// 0 : None
// 1 : Enable
#define SSSS_QUALITY 1
```

* Enables separable screen-space subsurface scattering for skin, wax, marble, and organic materials.

---

## 5. Shadow Quality & Contact Shadows

```hlsl
// Sun Shadow Quality (Cascaded Shadow Maps)
// 0 : None
// 1 : Low    ( 512 * 4)
// 2 : Medium (1024 * 4)  (Default)
// 3 : High   (2048 * 4)
// 4 : boom!  (4096 * 4)
// 5 : boom!! (8192 * 4)
#define SUN_SHADOW_QUALITY 2

// Contact Shadows (Screen-Space Contact Shadows)
// 0 : Disabled
// 1 : Enabled ( 8 steps)
// 2 : Enabled (12 steps)
// 3 : Enabled (16 steps)  (Default)
#define CONTACT_SHADOW_QUALITY 3

// Screen-Space Global Shadows (SSGS)
// 0 : Disabled
// 1 : Enabled (16 steps, ~3m range)
// 2 : Enabled (24 steps, ~8m range)
// 3 : Enabled (32 steps, ~15m range)
#define SSGS_QUALITY 3
```

* **`SUN_SHADOW_QUALITY`:** Configures cascaded depth maps with optimized PCF gradients to eliminate staircasing on distant geometry.
* **`CONTACT_SHADOW_QUALITY`:** Casts short screen-space micro-shadows directly towards the sun to fix peter-panning under eyelashes, hair strands, and shoes.
* **`SSGS_QUALITY`:** Long-range screen-space shadow raymarching with distance-adaptive soft penumbra expansion, filling in soft contact and silhouette shadows across the scene without relying on shadow maps.

---

## 6. HDR Tonemapping Operators

```hlsl
// Tonemap Operator
// 0 : Linear (None)
// 1 : Reinhard
// 2 : Hable (Uncharted 2)
// 3 : Hejl2015
// 4 : ACES (Nannestad fit)
// 5 : Naughty Dog
// 6 : Unreal Engine 4
// 7 : Gran Turismo 6
// 8 : AgX (Troy Sobotka / Blender 4.0 - Default)
#define HDR_TONEMAP_OPERATOR 8
```

* **Operator 8 (AgX - Default):** Uses official 6th-order polynomial S-curve with 16.5 EV dynamic range. Preserves pigment and avoids hue-shifting (yellow/cyan burns) at high exposures.

---

## 7. Camera Optics & Post-Processing

```hlsl
// Spectral / Chromatic Dispersion Bloom
// 0 : None
// 1 : Subtle Cinematic Fringe (Default)
// 2 : Anamorphic Spectral Fringe
// 3 : Strong Sci-Fi Prism Bloom
#define HDR_BLOOM_SPECTRAL_MODE 1

// Anamorphic Lens Flare
// 0 : None
// 1 : Panavision Anamorphic Flare Profile (Default)
// 2 : Multi-Streak Star Flare
#define HDR_STAR_MODE 1

// Camera Motion Blur (Screen-Space Velocity Blur)
// 0 : Disabled
// 1 : Enabled (Works across all AA modes)
#define POST_MOTION_BLUR_ENABLE 0

// Anti-Aliasing Mode
// 0 : None
// 1 : FXAA
// 2 : SMAAx1-medium
// 3 : SMAAx1-high  (Default)
// 4 : SMAAx2-medium
// 5 : SMAAx2-high
// 6 : TAA (Temporal Anti-Aliasing)
#define AA_QUALITY 3
```

* **`HDR_BLOOM_SPECTRAL_MODE`:** Applies physical optical wavelength dispersion across bloom tiers, producing realistic chromatic lens fringing around bright emissive sources.
* **`POST_MOTION_BLUR_ENABLE`:** Reconstructs screen-space pixel velocity from camera view-projection matrices and animated skinned mesh velocity maps with 12-tap linear accumulation and shutter angle control. Works universally with all anti-aliasing modes.
* **`AA_QUALITY 6 (TAA)`:** 5-tap Catmull-Rom bicubic history reconstruction with Karis luma weighting, depth validation, and temporal phase jittering.

---

## 8. AMD FidelityFX Super Resolution (FSR 1.0) & Post-Sharpening

```hlsl
// AMD FidelityFX Super Resolution (FSR 1.0 Upscaling)
// 0 : Native 1.0x (Disabled)
// 1 : Ultra Quality (0.77x render scale, +35-45% FPS)
// 2 : Quality       (0.67x render scale, +60-80% FPS)
// 3 : Balanced      (0.59x render scale, +90-120% FPS)
// 4 : Performance   (0.50x render scale, +150-200% FPS)
#define FSR_UPSCALING_QUALITY 0

// Post Sharpen & FidelityFX Filter
// 0 : Disabled
// 1 : AMD FidelityFX CAS (Contrast Adaptive Sharpening)
// 2 : AMD FidelityFX FSR 1.0 (EASU Edge-Adaptive Reconstruction + RCAS Sharpening)
#define POST_SHARPEN_ENABLE 1
```

* **`FSR_UPSCALING_QUALITY`:** Scales the internal deferred pipeline down to sub-native resolution while the final pass uses a 12-tap directional Lanczos EASU filter to upscale directly to the full viewport target, delivering massive frame rate gains.
* **`POST_SHARPEN_ENABLE 2 (FSR 1.0 EASU + RCAS)`:** Executes directional edge reconstruction and robust contrast-adaptive sharpening, preserving micro-details on hair strands, clothing textures, and skin without haloing.
