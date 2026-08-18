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
* **Normal-Preserving Bilateral SSSS Filter:** Protects fine facial contours (eyelids, creases, nostrils) from cross-boundary blur bleeding.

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

### Eye Materials & `CONVEX_NORMAL` Mode (`Materials/Eye/`)
MMD anime models are typically modeled with concave (sunken) eye geometry, causing inverted reflections.
* Setting `CONVEX_NORMAL 1` in `material_eye_anime.fx` automatically inverts the mesh normal curvature:
  $$\mathbf{N}_{xy} = -\mathbf{N}_{xy}$$
* Converts the flat/concave geometry into a convex refractive corneal dome with realistic spherical skylight reflections.

| Standard Eye Shading (Concave Mesh) | ReForge Convex Normal (`CONVEX_NORMAL 1`) |
| :---: | :---: |
| ![Standard Eye](images/eye_default.png) | ![Convex Normal Eye](images/eye_convex.png) |

### Spectral Chromatic Dispersion (`SHADINGMODELID_GLASS`)
* Wavelength-separated RGB refraction indexes ($IOR_R, IOR_G, IOR_B$) create realistic rainbow color fringing along glass edges, spectacles, crystal jewelry, and lens elements.
* Ray-MMD ReForge includes dedicated presets for thick refractive glass (`material_glass.fx`) and anti-reflective optical spectacles (`material_glasses.fx`).

<p align="center">
  <img src="images/glass_dispersion.png" alt="Spectral Chromatic Dispersion Showcase" width="700"/><br/>
  <em>Rainbow chromatic aberration along refractive eyeglass lens edges and frames.</em>
</p>

---

## 3. Customizing Material Files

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
