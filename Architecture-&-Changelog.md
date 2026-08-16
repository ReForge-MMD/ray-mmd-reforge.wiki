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
