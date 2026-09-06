# Ray-MMD "ReForge" Documentation

![Ray-MMD ReForge Hero Showcase](images/hero_showcase.png)

Welcome to the official documentation for **Ray-MMD ReForge**, the modern physical-based rendering (PBR) engine for MikuMikuDance (MMD).

Ray-MMD ReForge modernizes the classic Ray-MMD architecture with state-of-the-art rendering technology inspired by Unreal Engine 5, Blender 4.0, and modern computer graphics research while maintaining 100% backward compatibility with the existing Ray-MMD 1.5.2 material ecosystem.

---

## Key Highlights

* **SSGI 3.0 (Screen-Space Global Illumination):** Next-generation 3D cosine-weighted hemisphere raymarching engine inspired by UE5 Lumen SSRT, featuring Duff (2017) orthonormal basis, Halton stratification, IGN rotation, adaptive thickness gating, and dyadic À-Trous tangent-plane filtering.
* **Top-Down Sky Visibility (Snowdrop Engine):** Directional heightfield horizon search and cone-tracing macro ambient occlusion preventing outdoor skylight / ambient IBL leakage under canopies, roofs, bridges, and doorways with dedicated `SkyVisibilityController.pmx`.
* **McGuire 2014 2D DDA SSR:** Stable screen-space reflections with hybrid root-finding, subpixel binary search, and full LOD-0 mirror gloss resolve without contact gaps.
* **Percentage-Closer Soft Shadows (PCSS):** Real-time contact-hardening directional sun shadows with cascade continuity and soft penumbra filtering.
* **Real-Time Directional Water Caustics:** Physically inspired underwater wave curvature flux concentration with dispersion and dedicated `CausticsController.pmx`.
* **Atmospheric Volumetric Clouds:** SA_DirectX 3.0 cumulus formations with Frostbite/Nubis multi-scattering lighting and planetary Earth curvature.
* **Energy-Preserving Oren-Nayar (EON) BRDF:** Exact Portsmouth et al. (JCGT 2025) diffuse BRDF.
* **G-DLAA & Depth-Validated TAA:** Hybrid geometric/directional anti-aliasing and 5-tap Catmull-Rom bicubic TAA with depth history rejection.
* **Ultrafast Glass Refraction (Newton's Method):** Direct G-buffer refraction converging in 3-4 iterations (Mayer et al. 2026).
* **Procedural Foliage Wind Engine:** Zero-rigging vertex wind animation for trees, grass, vines, and palms — shadows, reflections, and GI bounce animate in sync.
* **Dual-Lobe Skin Specular & Multi-Spectral SSS:** MetaHuman/UE5 multi-layered microfacet specular with physical dermal reflectance clamping (10–45% albedo), intrinsic epidermal baseline wrap, and smooth $C^1$ quadratic terminator.
* **Official Blender 4.0 AgX Tonemapper:** Troy Sobotka's 16.5 EV filmic color science with hue-preserving highlight roll-off.
* **Eye Suite & Procedural Micro-Glitter:** Refractive cornea dome with iris parallax mapping and multi-layer stochastic glitter presets.
* **Panavision Flares & 35mm Film Halation:** Cinematic cyan-blue streak profile and Kodak Vision3 film emulsion bleed.

---

## Documentation Index

| Section | Description |
| :--- | :--- |
| **[Quick Start Guide](Quick-Start-Guide)** | Step-by-step setup in MikuMikuDance (Ray.x, Controller, Skybox, Materials). |
| **[Configuration Reference](Configuration-Guide-(ray.conf))** | Detailed parameter reference for all features in `ray.conf`. |
| **[Global Illumination (SSGI 3.0)](Global-Illumination-(SSGI-3.0))** | Operating modes (Accent vs Indirect), 3D hemisphere raymarching, quality presets, and tuning knobs. |
| **[Materials & PBR Shading](Materials-&-PBR-Shading)** | Guide to Skin, Hair, Eye, Glass, Metal, Cloth, and Subsurface materials. |
| **[ReForge Material Editor](ReForge-Material-Editor)** | Node-based PBR material authoring tool, PMX model studio, and batch converter. |
| **[Toon Shading](Toon-Shading)** | CEL / tone-based shading models, the Materials/Toon library, look grading knobs, and recommended config. |
| **[Lighting & Shadows](Lighting-&-Shadows)** | Directional Sun, Point, Spot, Tube, Sphere lights, PCSS, Contact Shadows, and Snowdrop Sky Visibility. |
| **[Color Grading & Tonemapping](Color-Grading-&-Tonemapping)** | AgX, ACES, Filmic operators, Bloom, Lens Flares, and Fog. |
| **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)** | Solutions for black screens, render limits, performance, and common setup errors. |
| **[Architecture & Changelog](Architecture-&-Changelog)** | Version history and technical architecture breakdown. |
