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
```

* **`GI_ENABLE 1 (Accent)`:** Ideal for outdoor scenes and stylized projects where only local micro-bounces and emissive neon glow are needed.
* **`GI_ENABLE 2 (Indirect)`:** Ideal for indoor scenes, rooms, and high-fidelity cinematic rendering with wide diffuse bouncing across the environment.
* **`GI_QUALITY`:** Controls angular direction count and radial step count. Quality 3 offers a sweet spot between performance and fidelity.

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
```

* **`SSAO_TYPE 1 (HBSSDO)`:** Evaluates continuous horizon angles in screen space, computing directional occlusion with soft bent normals. Eliminates haloing artifacts common to classic SSAO.

---

## 3. Screen Space Reflections (Hi-Z SSR)

```hlsl
// Screen Space Reflection (Hi-Z Screen-Space Reflections)
// 0 : None
// 1 : 8 samples
// 2 : 16 samples
// 3 : 32 samples   (Default)
#define SSR_QUALITY 3
```

* Ray-MMD ReForge uses a 10-level conservative hierarchical depth pyramid. `SSR_QUALITY 3` enables 64 DDA raymarch iterations with 5-tap Gaussian roughness pyramid filtering.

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
// 1 : 1024x1024 * 1 (Low)
// 2 : 2048x2048 * 2 (Medium)
// 3 : 2048x2048 * 3 (High - Default)
// 4 : 2048x2048 * 4 (Ultra)
#define SUN_SHADOW_QUALITY 3

// Contact Shadows
// 0 : None
// 1 : 8 samples
// 2 : 16 samples   (Default)
// 3 : 32 samples
#define CONTACT_SHADOW_QUALITY 2
```

* **`SUN_SHADOW_QUALITY 3`:** Configures 3 depth cascades with optimized PCF gradients to eliminate staircasing on distant geometry.
* **`CONTACT_SHADOW_QUALITY`:** Casts short screen-space micro-shadows directly towards the sun to fix peter-panning under eyelashes, hair strands, and shoes.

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
// Anamorphic Lens Flare
// 0 : None
// 1 : Panavision Anamorphic Flare Profile (Default)
// 2 : Multi-Streak Star Flare
#define HDR_STAR_MODE 1

// Bokeh Depth of Field
// 0 : None
// 1 : Low
// 2 : Medium
// 3 : High
#define BOKEH_QUALITY 0

// Anti-Aliasing Mode
// 0 : None
// 1 : FXAA
// 2 : SMAA
// 3 : TAA (Temporal Anti-Aliasing)
#define AA_QUALITY 3
```
