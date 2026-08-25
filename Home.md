# Ray-MMD "ReForge" Documentation

![Ray-MMD ReForge Hero Showcase](images/hero_showcase.png)

Welcome to the official documentation for **Ray-MMD ReForge**, the modern physical-based rendering (PBR) engine for MikuMikuDance (MMD).

Ray-MMD ReForge modernizes the classic Ray-MMD architecture with state-of-the-art rendering technology inspired by Unreal Engine 5, Blender 4.0, and modern computer graphics research while maintaining 100% backward compatibility with the existing Ray-MMD 1.5.2 material ecosystem.

---

## Key Highlights

* **SSGI 2.0 (Screen-Space Global Illumination):** Dual-mode real-time global illumination with multi-bounce room radiance, 75m world reach, outdoor sky radiance gather, and rough specular GI (`SSGI_SPECULAR_GI`).
* **Hi-Z Traced Glass Refraction & Tinted Presets:** Refracted rays traced through the Hi-Z pyramid to the true background point, plus `_color` glass/plastic presets inheriting MMD diffuse tint.
* **Depth-Validated TAA:** 5-tap Catmull-Rom bicubic reconstruction with Karis weighting and per-frame depth validation that kills ghosting on moving models.
* **Procedural Foliage Wind Engine:** Zero-rigging vertex wind animation for trees, grass, vines, and palms — shadows, reflections, and GI bounce animate in sync.
* **Dual-Lobe Skin Specular:** MetaHuman/UE5 multi-layered microfacet specular with physical dermal reflectance clamping (10–45% albedo) and bounded SSS/GI energy budget.
* **Kajiya-Kay / Scheuermann Hair Shading:** Anisotropic highlight model with shifted tangent lobes and transmission color bleed.
* **Official Blender 4.0 AgX Tonemapper:** Troy Sobotka's 16.5 EV filmic color science with hue-preserving highlight roll-off.
* **Clean-Room Hi-Z SSR:** 10-level conservative hierarchical depth pyramid raymarching with roughness-aware pyramid filtering.
* **Eye Material Suite & `CONVEX_NORMAL`:** Specialized refractive cornea dome correction for anime eye meshes.
* **Panavision Anamorphic Lens Flares:** Cinematic cyan-blue streak profile.

---

## Documentation Index

| Section | Description |
| :--- | :--- |
| **[Quick Start Guide](Quick-Start-Guide)** | Step-by-step setup in MikuMikuDance (Ray.x, Controller, Skybox, Materials). |
| **[Configuration Reference](Configuration-Guide-(ray.conf))** | Detailed parameter reference for all features in `ray.conf`. |
| **[Global Illumination (SSGI 2.0)](Global-Illumination-(SSGI-2.0))** | Operating modes (Accent vs Indirect), tuning intensity, and best practices. |
| **[Materials & PBR Shading](Materials-&-PBR-Shading)** | Guide to Skin, Hair, Eye, Glass, Metal, Cloth, and Subsurface materials. |
| **[Toon Shading](Toon-Shading)** | CEL / tone-based shading models, the Materials/Toon library, look grading knobs, and recommended config. |
| **[Lighting & Shadows](Lighting-&-Shadows)** | Directional Sun, Point, Spot, Tube, Sphere lights, and Contact Shadows. |
| **[Color Grading & Tonemapping](Color-Grading-&-Tonemapping)** | AgX, ACES, Filmic operators, Bloom, Lens Flares, and Fog. |
| **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)** | Solutions for black screens, render limits, performance, and common setup errors. |
| **[Architecture & Changelog](Architecture-&-Changelog)** | Version history and technical architecture breakdown. |
