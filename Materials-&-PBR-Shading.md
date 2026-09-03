# Materials & PBR Shading

Ray-MMD ReForge is a Physically Based Rendering (PBR) engine utilizing metallic-roughness workflow and custom shading models.

---

## 1. Shading Models Overview

| Shading Model | ID | Material Preset Path | Description |
| :--- | :--- | :--- | :--- |
| **Standard (Default)** | 0 | `Materials/material.fx` | Standard metallic/roughness PBR (Cook-Torrance GGX). |
| **ClearCoat** | 6 | `Materials/ClearCoat/` | Car paint, polished wood, lacquered surfaces, and eyes. |
| **Skin (Dual-Lobe)** | 2 | `Materials/Skin/` | MetaHuman/UE5 dual-specular lobe with SSSS scattering. |
| **Subsurface (Marble/Wax)** | 1 | `Materials/Subsurface/` | Organic translucent materials with deep scatter profile. |
| **Hair (Anisotropic)** | 4 | `Materials/Hair/` | Kajiya-Kay anisotropic highlights with shifted tangents. |
| **Cloth (Sheen)** | 5 | `Materials/Cloth/` | Velvet, denim, cotton with grazing-angle rim sheen. |
| **Glass (Chromatic)** | 3 | `Materials/Transparent/` | Physical RGB chromatic dispersion refraction. |
| **Emissive** | 0 | `Materials/Emissive/` | Self-illuminating neon, screens, and light sources. |

---

## 2. Specialized Shading Features

### Dual-Lobe Skin Specular & Physical SSSS (`SHADINGMODELID_SKIN`)
Ray-MMD ReForge replaces standard single-specular skin with a dual-layer GGX model and physical subsurface scattering:
* **Dermis Lobe (85% energy):** Broad roughness distribution simulating subcutaneous scatter.
* **Epidermis Moisture Lobe (15% energy):** Sharp microfacet sheen simulating surface oil and moisture.
* **Henyey-Greenstein Forward Transmission:** Simulates translucent backlight bleed through ears, nostrils, and fingers.
* **Multi-Spectral Flesh Absorption Profile:** Wavelength-separated attenuation (`float3(1.0, 0.36, 0.10)`) mimics red light penetration through hemoglobin and deep dermis.
* **Screen-Space Depth-Thickness Measurement:** Samples the screen-space depth buffer along incoming light rays to measure actual mesh thickness, naturally blocking translucency on thick bone/tissue while letting thin cartilage glow.
* **Scale-Invariant Scattering:** The SSSS blur kernel is clamped (16px) with kernel-relative world-space tolerance, so macro shots of miniature models keep correct scatter radius; translucency probes march past sky holes and NaN guards protect view-facing normals.
* **Normal-Preserving Bilateral SSSS Filter:** Protects fine facial contours (eyelids, creases, nostrils) from cross-boundary blur bleeding.
* **Physical Energy Budget:** Skin albedo is clamped to real dermal reflectance (10–45%) so direct light, IBL, SSS, and GI all stay physical; additive SSS is capped to incident irradiance (`SKIN_SSS_ENERGY_BUDGET`), IBL cavity light-bleed is bounded, skin bounce emission is clamped to a gain-invariant reference level (`SKIN_GI_EMISSION_SCALE 0.04`) so boosted SSGI never turns skin into a light source, and scattered skin AO is unified under `SKIN_AO_STRENGTH` (0.75 since v1.15.0).

<p align="center">
  <img src="images/skin_dual_lobe.png" alt="Dual-Lobe Skin Specular Showcase" width="700"/>
</p>

### Kajiya-Kay Anisotropic Hair (`SHADINGMODELID_HAIR`)
* Implements dual-highlight tangent-shifted specular:
  * **Primary Lobe (R):** Sharp specular shifted towards the root.
  * **Secondary Lobe (TRT):** Broader transmission highlight shifted towards the tip, tinted by hair albedo.

<p align="center">
  <img src="images/hair_aniso.png" alt="Kajiya-Kay Anisotropic Hair Showcase" width="700"/><br/>
  <em>Preview rendered using a procedural silky semi-matte hair material configuration.</em>
</p>

### Eye Materials, `CONVEX_NORMAL` & Cornea Iris Parallax (`Materials/Eye/`)
MMD anime models are typically modeled with concave (sunken) eye geometry, causing inverted reflections.
* Setting `CONVEX_NORMAL 1` in `material_eye_anime.fx` automatically inverts the mesh normal curvature:
  $$\mathbf{N}_{xy} = -\mathbf{N}_{xy}$$
* Converts flat/concave geometry into a convex refractive corneal dome with realistic spherical skylight reflections.
* **Cornea Iris Parallax Mapping (`ComputeCorneaIrisParallax`):** Traces view-dependent refraction rays into the eye interior, giving anime and realistic eyes physical iris depth and pupil immersion without modifying mesh geometry.

| Standard Eye Shading (Concave Mesh) | ReForge Convex Normal (`CONVEX_NORMAL 1`) |
| :---: | :---: |
| ![Standard Eye](images/eye_default.png) | ![Convex Normal Eye](images/eye_convex.png) |

### Procedural Micro-Glitter Materials (`Materials/Glitter/`)
* Multi-layer stochastic glint simulation for cosmetic makeup, shimmering dresses, and metallic flake car coatings (`material_glitter.fx`, `material_glitter_gold.fx`).
* Simulates micro-facet orientation noise with view-dependent sparkling highlights that catch direct sun, area lights, and IBL.

### Energy-Preserving Oren-Nayar (EON) BRDF
* Enabled via `DIFFUSE_BRDF_TYPE 1` in `ray.conf` (Portsmouth, Kutz & Hill, JCGT 2025).
* Replaces empirical Disney/Burley retroreflection with an analytical energy-preserving model that prevents loss of diffuse bounce energy on rough surfaces (cloth, matte plastics, stone, skin).

### Spectral Chromatic Dispersion & Newton's Method Refraction (`SHADINGMODELID_GLASS`)
* Wavelength-separated RGB refraction indexes ($IOR_R, IOR_G, IOR_B$) create realistic rainbow color fringing along glass edges, spectacles, crystal jewelry, and lens elements.
* **Ultrafast Newton's Method Refraction (`GLASS_REFRACTION 1`):** Traces refracted rays directly against native G-buffer depth using Mayer, Assarsson & Sintorn (JCGT 2026) 3D root-finding. Converges to subpixel accuracy in 3–4 iterations without requiring heavy depth pyramids.
* Ray-MMD ReForge includes dedicated presets for thick refractive glass (`material_glass.fx`) and anti-reflective optical spectacles (`material_glasses.fx`).
* **Tinted presets** inherit the MMD material diffuse color into transmission: `material_glass_color.fx`, `material_glasses_color.fx`, and `material_plastic_color.fx`. `GLASS_TINT_EXPONENT` (0.25) compresses the tint towards white with hue preserved, so colored glass stays strongly transparent.

### Unified Alpha Cutout (0.5)
All passes share a single alpha cutout threshold of 0.5: pixels with alpha ≥ 0.5 render as opaque cutouts through the full deferred path — so SSR, GI, and shadows apply to them correctly instead of pushing them into the forward-blended pass with its sorting artifacts. In the Wetness subsystem the threshold is additionally modulated per pixel by Interleaved Gradient Noise, dissolving semi-transparent texels into a stochastic screen-door pattern rather than clipping along hard geometry edges.

<p align="center">
  <img src="images/glass_dispersion.png" alt="Spectral Chromatic Dispersion Showcase" width="700"/><br/>
  <em>Rainbow chromatic aberration along refractive eyeglass lens edges and frames.</em>
</p>

### Thin-Film Wave Interference (`SHADINGMODELID_CLEAR_COAT` Iridescence)
* Implements multi-spectral Airy wave interference equations inside ClearCoat materials.
* Ideal for pearlescent automotive paints, soap bubbles, beetle shells, and crystal coatings:
  * `customA`: ClearCoat coat smoothness ($0.95 - 0.98$).
  * `customB.r`: Film optical thickness (nm).
  * `customB.g`: Film layer index of refraction (IOR).
  * `customB.b`: Spectral interference blend factor.

### Geometric Specular AA (Toksvig / Kaplanyan / LEAN-CLEAN)
* Calculates screen-space geometric normal variance ($\sigma^2 = \|\nabla N\|^2$) using hardware `ddx(N)` and `ddy(N)`.
* Filters microfacet roughness values at distance, completely eliminating high-frequency specular aliasing and shimmering on hair strands, chainmail, and jewelry.

---

## 3. 🍃 Procedural Vegetation & Foliage Wind Engine (`Materials/Foliage/`)

Ray-MMD ReForge includes a built-in **World Position Offset (WPO) Procedural Wind Engine** inside the vertex shader (`Materials/material_common_2.0.fxsub`). It breathes life into static backgrounds without requiring physical bones or PMX rigging:

| Material Preset | Wind Type ID | Behavior & Use Case |
| :--- | :---: | :--- |
| **`material_leaves_tree.fx`** | `0` | **Tree Foliage & Canopy:** Multi-octave primary branch sway combined with rapid high-frequency UV leaf flutter. |
| **`material_grass.fx`** | `1` | **Grass & Meadows:** Base anchored at ground level ($y=0$), quadratic flexible deflection towards blade tips. |
| **`material_vines.fx`** | `2` | **Vines & Hanging Ivy:** Top anchored to arches/columns, lower tendrils swing smoothly like a pendulum. |
| **`material_palm.fx`** | `3` | **Palm & Broad Fronds:** Undulating stem flexing with aerodynamic normal-based edge flapping. |

### Configuring Wind Parameters
Every foliage material exposes intuitive physical controls:
```hlsl
#define WIND_ENABLE 1
#define WIND_TYPE 0 // 0: Trees, 1: Grass, 2: Vines, 3: Palm

const float  windSpeed = 1.3;                       // Overall breeze/gust speed
const float  windStrength = 0.18;                   // Sway amplitude
const float  windFrequency = 0.45;                  // Spatial wavelength across world space
const float3 windDirection = float3(1.0, 0.15, 0.4);// Wind vector (X, Y, Z)
const float  windTurbulence = 0.35;                 // High-frequency micro leaf flutter
```

> [!TIP]
> Because Ray-MMD ReForge is a Deferred Renderer, **sun shadows, screen-space contact shadows, reflections, and SSGI light bounces automatically animate in real-time** together with the moving leaves!

---

## 4. Customizing Material Files

Every material `.fx` file exposes clean parameters:

```hlsl
// Base Color / Texture Map
#define ALBEDO_MAP_ENABLE 1
#define ALBEDO_MAP_FILE "texture.png"

// Roughness (0.0 = mirror smooth, 1.0 = completely rough)
#define SMOOTHNESS 0.85

// Metalness (0.0 = dielectric/plastic/skin, 1.0 = pure metal)
#define METALNESS 0.0

// Normal Map
#define NORMAL_MAP_ENABLE 1
#define NORMAL_MAP_FILE "normal.png"
#define NORMAL_MAP_SCALE 1.0
```
