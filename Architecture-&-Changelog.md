# Architecture & Changelog

Technical breakdown of the Ray-MMD ReForge rendering pipeline and version history.

---

## 1. Pipeline Architecture

Ray-MMD ReForge utilizes a High Dynamic Range (HDR) Deferred Rendering pipeline:

```mermaid
graph TD
    A[Geometry & Material Passes] --> B[G-Buffer MRT Generation]
    B --> C[Octahedral Normal Encoding & Math Core]
    B --> D[Shadow Cascades, PCSS & Contact Shadows]
    B --> E[Screen-Space Global Illumination SSGI 3.0]
    B --> F[McGuire 2D DDA Screen-Space Reflections SSR]
    B --> G[GTAO / HBSSDO Ambient Occlusion & Temporal Denoise]
    B --> H[Directional Water Caustics]
    B --> SV[Snowdrop Top-Down Sky Visibility & Heightfield AO]
    SV --> I[HDR Deferred Lighting & EON / Dual-Lobe Shading]
    E --> I
    F --> I
    G --> I
    D --> I
    H --> I
    I --> J[Separable SSSS Scattering & Subsurface]
    J --> K[Volumetric Clouds & Atmospheric Fog]
    J --> L[AgX Filmic HDR Tonemapping]
    L --> M[Bloom, Spectral Dispersion & Film Halation]
    M --> N[SMAA / TAA / G-DLAA Anti-Aliasing]
    N --> O[Final LDR Output to Viewport]
```

---

## 2. G-Buffer Layout

| Render Target | Format | Channel Data |
| :--- | :--- | :--- |
| **GBuffer 5** | `A8R8G8B8` | RGB: Albedo, A: Material Type / Alpha |
| **GBuffer 6** | `A8R8G8B8` | RGB: View-Space Normal (Octahedral Decoded), A: Smoothness |
| **GBuffer 7** | `A8R8G8B8` | RGB: Specular / F0, A: Custom Data A |
| **GBuffer 8** | `A16B16G16R16F` | R: Linear Depth, G: Metalness, B: Custom Data B, A: Shading Model ID |

---

## 3. Version History

### v1.20.4
* **SkyVisibility Neutral Baseline & Bidirectional Controller Scaling:**
  - Re-calibrated default baseline occlusion intensity from 1.0 down to **0.60** (`mSkyVisibilityIntensity`), preventing automatic saturation/clipping under covered geometry.
  - Re-mapped `Intensity+` / `SkyVis+` morph to scale up to **1.35×**, allowing artists to dramatically deepen macro overhead shadows when desired.
  - Re-mapped `Intensity-` / `SkyVis-` morph to smoothly scale down to **0.0**, enabling full attenuation and disabling of overhead occlusion.
  - Fixed downward normal penalty in `Shader/SkyVisibility.fxsub` so it exclusively activates on downward-tilted undersides ($N_y < 0$) without falsely inflating occlusion on upright geometry or open outdoor walls.
  - Raised default ambient floor to 0.08 to prevent pitch-black artifacts in deeply covered spaces.
* **Separable SSSS Miniature Scale-Invariance & Normal Preservation:**
  - Restored scale-invariant bilateral depth tolerance (`max(linearDepth * 0.035f, 1e-4f)` + tap span), removing the hardcoded `0.08` floor that leaked blur across tiny/doll-size characters.
  - Clamped blur kernel footprint to 24px (`maxStep = 24.0f * ViewportOffset2`), preventing close-up macro shots from swallowing miniature models into mush.
  - Upgraded normal rejection to power-law metric (`pow(saturate(dot(N1, N)), 1.25)`), preserving smooth blur across organic limb curves while strictly rejecting backfaces and perpendicular geometry ($N_1 \cdot N \le 0$) across nostrils, eyelids, and fingers.

### v1.20.3
* **Top-Down Sky Visibility & Macro Heightfield AO (Snowdrop Engine / GDC 2016):**
  - Implemented directional horizon search and cone-tracing ambient occlusion (`Shader/SkyVisibility.fxsub`, `Shader/SkyVisibilityPass.fxsub`).
  - Solves the longstanding ambient light leaking problem where outdoor skylight / ambient IBL illuminated covered spaces under canopies, bridges, roofs, porches, and open doorways.
  - Dedicated controller [SkyVisibilityController.pmx](file:///e:/Projects/Github/ray-mmd/SkyVisibilityController.pmx) with morphs for fine-tuning intensity (`Intensity+`/`-`), search radius (`Radius+`/`-`), ambient floor (`Floor+`/`-`), contrast curve (`Contrast+`/`-`), and center bone positioning.
  - Eliminated boundary clipping line and expanded occluder search footprint to 400 world units with distance falloff, fixing false overhead planar darkening.
  - Correct pipeline pass ordering in [ray.fx](file:///e:/Projects/Github/ray-mmd/ray.fx): evaluated strictly before SSGI to ensure physically grounded indirect bounce light.

### v1.20.2
* **Skin Shading & Subsurface Diffusion (SSSS) Refinements:**
  * **Intrinsic Epidermal Baseline Wrap:** Added wavelength-dependent baseline wrap (`baseWrap = float3(0.45, 0.22, 0.08)`) in `Shader/BRDF.fxsub` (`SubsurfaceShadingPreIntegratedSkin`), allowing red spectrum light to bleed 45% past the terminator into deep shadow on flat and cylindrical geometry (arms, torso, neck), eliminating harsh cutoffs.
  * **Continuous $C^1$ Quadratic Terminator Envelope:** Replaced non-differentiable tent falloff with smooth quadratic curve `saturate(1 - (N.L)^2)`, eliminating micro-artifacts and intensity ridges along shadow edges.
  * **Hardware Bilinear SSSS Convolution:** Converted `SSSSBlurX` and `SSSSBlurY` in `ray.fx` from point sampling to hardware bilinear filtering, eliminating subpixel stepping and dither noise.
  * **Relaxed Bilateral Filter Weights (`Shader/PostProcessScattering.fxsub`):** Converted normal rejection weights to Half-Lambert metric (`saturate(dot * 0.5 + 0.5)`), increased scale-invariant depth tolerance, expanded close-up kernel clamp to 48px, and removed unblurred shadow blendback on skin.
  * **Curvature Regularization & Shadow Clip Protection:** Clamped finite-difference denominator (`max(deltaP_sq, 1e-3f)`) in material subroutines and bypassed early-out `clip(shadow - 1e-5)` on skin materials.

### v1.20.1
* **Next-Gen SSGI 3.0 Architectural Overhaul:**
  * Ground-up redesign of Screen-Space Global Illumination inspired by Unreal Engine 5 Lumen SSRT (`Shader/SSGI/SSGI_Trace.fxsub`, `Shader/SSGI/SSGI_Filter.fxsub`, `Shader/SSGI/SSGI_Resolve.fxsub`).
  * **Tom Duff et al. (2017) Orthonormal Tangent Basis:** Branchless 8-instruction coordinate frame construction around surface normals without trigonometric functions.
  * **Stratified Halton (2, 3) Cosine Hemisphere Rays:** Focused ray density where radiative transfer is mathematically greatest.
  * **Per-Pixel IGN Rotation:** Full $[0, 2\pi)$ direction set rotation via Interleaved Gradient Noise with decoupled elevation and step jitter, eliminating radial banding and grazing self-intersections.
  * **Analytical Screen-Edge Clipping (`ClipRayToScreenEdge`):** Analytical ray step scaling to viewport boundaries with smooth vignetting and seamless IBL environment fallback.
  * **Adaptive Depth Thickness Gating:** Dynamic depth threshold test with backface rejection to prevent light leaks through fingers, ears, and thin walls.
  * **Dyadic À-Trous Cross-Bilateral Reconstruction:** 5x5 Karis luminance outlier rejection, dyadic stride $1.0 \to 2.0$, and tangent-plane distance edge-stopping (`BilateralPlaneWeight`) preserving gradients across tilted surfaces and character curves.
  * **Calibrated Quality Presets:** Low (4/12), Medium (8/12), High (12/14), and Cinematic (20/16).
  * **Multi-Bounce Fix:** Corrected visibility term handling to prevent double attenuation when combining SSAO/SSDO with diffuse indirect light.
  * **Repository Governance:** Added GitHub Issue forms (`.github/ISSUE_TEMPLATE/`), PR checklist, and `CONTRIBUTING.md`.

### v1.20.0
* **Practical Real-Time Hex-Tiling (Mikkelsen 2022):**
  * Integrated Morten S. Mikkelsen's stochastic hex-tiling algorithm (`Shader/HexTiling.fxsub`) into `Materials/material_common_2.0.fxsub`.
  * Eliminates repetitive tiling patterns on large surfaces (terrain, grass, asphalt, rock, concrete, fabrics) using equilateral triangle decomposition and Dave Hoskins polynomial hashing without trigonometric precision bugs.
  * Features luminance contrast blending for color maps and heightfield partial derivative ($dH/duv$) slope blending for tangent normal maps.
  * Shared `HexTilingContext` evaluates UV coordinates, barycentric weights, rotations, and partial derivatives once per pixel across Albedo, Normal, Sub-Normal, Smoothness, Metalness, and Occlusion channels.
  * Added **Distance-Adaptive LOD Fade** (`HEX_TILING_DISTANCE_LOD 1`) to smoothly collapse to 1 texture sample at distance, saving GPU memory bandwidth.
  * Added **Height-Blended Displacement** (`HEX_TILING_HEIGHT_BLEND 1`) using Frostbite/Unreal height-lerp for sharp, natural crevices.
* **Hashed Alpha Testing (Wyman & McGuire, I3D 2017):**
  * Replaced hard binary alpha cutout (`clip(alpha - threshold)`) with scale-invariant stochastic spatial hashing (`HASHED_ALPHA_TEST_ENABLE 1`).
  * Combined with TAA history reconstruction, produces silky-smooth, soft anti-aliased transparency for anime hair tips, eyelashes, foliage, and lace while maintaining full deferred G-buffer depth, SSAO/GTAO, and shadow reception.
* **Detail Normal Maps & Micro-Surface Layering:**
* **Multi-Spectral Pre-Integrated Skin Curvature SSS (Penner / Jimenez):**
  * Integrated multi-spectral wavelength wrap ($w_r = 0.40, w_g = 0.18, w_b = 0.06$) directly into direct BRDF lighting, smoothly extending light into the shadow terminator up to $N \cdot L \le -0.35$.
  * Added saturated chromatic blood-fringe dispersion along the shadow boundary, giving character faces, hands, and noses natural organic warmth and translucency.
  * Preserved full energy conservation and separated forward skin diffusion from backward ear/thin feature transmission (`SubsurfaceTranslucency`).
* **Volumetric Clouds 2.0 with Adaptive Empty Space Skipping:**
  * Implemented coarse adaptive stepping ($\times 2.25$ stride) in empty air, reducing primary ray noise samples by more than 50% across open sky regions.
  * Added precision boundary refinement ($0.75\times$ backstep) upon entering cloud density, preserving 100% of fine fractal wisps, multi-scattering, and Silver Lining without edge slicing.
  * Added early ray termination on exiting the 4.5 km atmospheric boundary.
* **CineStill 800T Multi-Scale Film Halation:**
  * Upgraded filmic halation into a multi-octave diffusion model (blending 2nd and 3rd bloom tiers) simulating physical red wavelength back-scattering from the film polyester base.
  * Added non-linear highlight overexposure response and silhouette edge contrast bleeding (`smoothstep(0.20, 1.10)`).
  * Defaulted to `FILMIC_HALATION_MODE 2` for the iconic warm crimson-amber glow on practical lights, neon, and specular glints.
* **Expanded 48-Preset Material Library (PBR & Toon):**
  * Added 24 brand-new material presets fully mirrored in `Materials/` and `Materials/Toon/` (48 files total):
    * **Architecture:** Brick, Concrete, Asphalt, Wet Asphalt, Parquet, Rough Wood, Ceramic Tiles, Polished Marble.
    * **Cloth:** Leather Black, Latex, Denim, Wool, Stockings (Hashed Alpha), Lace (Hashed Alpha).
    * **Nature:** Ground Dirt, Ground Mud, Snow (SSS + Micro-Glitter), Ice, Sand (Micro-Glitter), Tree Bark.
    * **Sci-Fi:** Carbon Fiber (Anisotropic), Hologram (Emissive + Hashed Alpha), Cyber Grid, Diamond.
  * All materials feature native Hex-Tiling, Hashed Alpha testing, and auto-albedo adaptation.
* **Core Engine Performance Optimizations:**
  * **Contact Shadows:** Hoisted view-projection matrix multiplications out of raymarching loops into clip-space homogeneous lerp.
  * **XeGTAO:** Replaced costly trigonometric `cos/acos` evaluations with square-root horizon identities and distance-squared early culling.
  * **Point & Spot Lights:** Added early range clipping `clip(LightRange^2 - distSq)`.
  * **Directional Lighting:** Pre-scaled Vogel-disk PCF rotation vector outside the sample loop.
  * **EON Diffuse BRDF:** Hoisted reciprocal calculations out of `E_FON_approx`.
  * **SSGI Raymarching:** Replaced vector normalization divides with reciprocal square roots (`rsqrt`).
  * **Hexagonal Bokeh DoF:** Precomputed blur distance and inverse margin factors outside the sample loop.
  * **Water Caustics:** Statically precomputed Gerstner wave Hessian constants.
  * **G-Buffer Normal Mapping:** Eliminated redundant texture fetches for HQ and Ultra normal modes.

### v1.19.0
* **McGuire 2014 2D DDA SSR Engine:** Complete re-architecture of Screen-Space Reflections using Morgan McGuire & Michael Mara (2014) 2D digital differential analyzer (DDA) ray traversal. Integrated hybrid bisection and secant method root-finding with subpixel binary refinement search (`SSR_QUALITY 1..4`). Removed jitter grain and contact gap under feet; glossy and mirror reflections resolve sharply at full LOD 0.
* **Complete Removal of Legacy Hi-Z Subsystem:** Fully eliminated all remaining hierarchical depth pyramid files (`HiZ_Traversal.fxsub`, `HiZ_Build.fxsub`, `HiZ_Common.fxsub`, `HiZ_Main.fxsub`). Refraction and SSR now evaluate directly against native G-buffer depth.
* **Overhaul of Volumetric Clouds & Skybox:**
  * Ported SA_DirectX 3.0 cumulus cloud model with Frostbite / Nubis multi-scattering lighting and dual Beer-Powder attenuation.
  * Implemented spherical planetary Earth curvature and natural horizon projection for 60+ FPS unrolled raymarching.
  * Added anti-tiling domain warping with golden-angle rotation octaves to eliminate repetitive cloud patterns across wide horizons.
  * Calibrated MMD controller morphs (`Cloud+` / `Cloud-`) to smoothly ramp from completely clear skies to lush cumulus formations without solid overcast artifacts.
  * Synchronized cloud top/bottom bounds with atmospheric fog godray transmission passes.
* **Percentage-Closer Soft Shadows (PCSS):** Real-time contact-hardening soft shadows for cascaded directional sun maps (`SUN_SHADOW_PCSS_ENABLE 1..4`). Evaluates adaptive blocker search and penumbra filtering with world-space continuity across cascade splits, eliminating cascade seams and light bleeding.
* **Real-Time Directional Water Caustics:** Implemented analytic wave curvature back-projection along sun direction (`WATER_CAUSTICS_ENABLE 1`) with chromatic dispersion and dedicated `CausticsController.pmx` (WaterHeight, Caustics intensity, and wave speed morphs).
* **Energy-Preserving Oren-Nayar (EON) Diffuse BRDF:** Exact implementation of the Portsmouth, Kutz & Hill (JCGT 2025) diffuse model (`DIFFUSE_BRDF_TYPE 1`), preserving diffuse energy across high roughness angles.
* **G-DLAA Anti-Aliasing (`AA_QUALITY 7`):** Hybrid geometric and directionally adaptive anti-aliasing preserving sharp silhouette lines and geometric details without temporal history lag. Fixed SMAA 1x routing.
* **Cornea Parallax & Micro-Glitter Material Suite:**
  * Added true refractive cornea depth with iris parallax offset mapping (`ComputeCorneaIrisParallax`).
  * Procedural multi-layer micro-glitter sparkle presets (`material_glitter.fx`, `material_glitter_gold.fx`) with stochastic specular glint response.
  * Upgraded Charlie Sheen BRDF for microfiber and velvet cloth shading.
* **Octahedral Normal Encoding:** Precision octahedral encoding/decoding for unit normal vectors in math core and G-buffer.
* **FidelityFX CAS & Dithering Polish:** Eliminated diagonal moiré patterns in CAS sharpening and normalized temporal bent normals in GTAO.

### v1.18.0
* **Ground-Truth Ambient Occlusion (GTAO & GTSO):** Upgraded to reference XeGTAO architecture with cosine horizon integration, Jimenez multi-bounce color approximation, and material-level `SSAOMap` visibility masking. Eliminated background shadow halos and NaN singularities.
* **Disney Christensen-Burley 11-Tap BSSRDF:** Multi-spectral subsurface scattering profile with strict incident energy budgeting and dermal chromatic dispersion along the shadow terminator.
* **Parallax Occlusion Mapping (POM) Self-Shadowing:** Self-shadow raymarching for deep relief displacement textures.
* **Unified Heitz/Burley Anisotropic GGX Microfacet BRDF:** Physical anisotropic reflection distribution for metals, hair, and brushed surfaces.
* **Triangular Blue-Noise Dithering & DoF Early-Exit:** Subpixel noise decorrelation to eliminate banding and optimization for in-focus DoF regions.
* **Volumetric Light Shaft Occlusion:** Depth-aware shadow occlusion integrated into atmospheric fog godrays.
* **SSGI 1:1 Resolution & Hi-Z Decoupling:** Completely rewrote the SSGI trace algorithm to use hybrid linear-quadratic raymarching at full 1:1 screen resolution, removing all Hi-Z dependencies and fixing the 10x10 fractional grid artifacts.
* **Expanded Room-Scale Emissive Bounce:** Doubled the maximum screen-space trace radius (up to 150m world radius), relaxed the quadratic falloff for emissive materials, and added a ray-progress fade to ensure smooth light boundaries without sharp screen-space cutoff rings.
* **Camera & Object Motion Blur:** High-performance screen-space velocity motion blur supporting both camera view-projection history (Mode 1) and animated per-object skinned mesh vertex tracking via offscreen `VelocityMap` (Mode 2), with 12-tap linear accumulation and shutter speed control. Fully decoupled from TAA with custom multi-stage render target pass routing (`ShadingMapTemp2`) so it operates smoothly across all anti-aliasing modes (FXAA, SMAA x1/x2, TAA, or disabled).
* **Screen-Space Global Shadows (SSGS):** Long-range screen-space directional shadow raymarching with distance-adaptive penumbra dilation (up to 15m range). Casts soft proximity shadows between nearby characters and objects independently of shadow map resolution.
* **Spectral / Chromatic Dispersion Bloom:** Physically-grounded wavelength separation (Cauchy lens dispersion approximation) applied across downsampled bloom tiers, producing subtle to anamorphic chromatic rainbow fringes on high-intensity specular highlights and emissive sources.
* **Temporal HBAO Denoising:** Temporal history accumulation with depth validation and 3x3 neighborhood box clamping for ambient occlusion (`HBAO_TEMPORAL_DENOISE`), providing rock-solid contact shading in motion without shimmering.
* **Volumetric Fog & God Rays 2.0:** Upgraded atmospheric fog and sun rays with Henyey-Greenstein forward phase scattering and dynamic per-frame temporal interleaved gradient noise.
* **Cinematic Cat's Eye Bokeh (DoF 2.0):** Optical mechanical vignetting simulation for depth of field (`DOF_BOKEH_CATS_EYE`), smoothly deforming circular bokeh discs into oval cat-eye shapes toward image edges.
* **Filmic Halation (Film Emulsion Bleed):** Physically-modeled 35mm photographic film light bleed (`FILMIC_HALATION_MODE`), generating a subtle warm Kodak Vision3 red-orange halo specifically along high-contrast silhouette edges.

### v1.16.0
* **Community Toon Shadow Grading:** A single `ToonShadowGrade` pipeline in the BRDF grades every CEL/TONEBASED shadow color, with `ray.conf` knobs ported from the community toon shaders — multiply/add grade and YIQ hue rotation (PAToon2/M4Toon2), low-saturation auto-tint so shadows over white clothes and skin read as tinted rather than gray dirt (M4Toon2), a `pow(albedo, n)` self-power fallback for materials that define no shadow color (Jashin), a luminance-preserving warm push for anime skin shadows (T_ToonShader), and a silhouette rim light folded into the terminator before banding so it inherits the cel bands (Jashin). Float knobs gate through runtime ternaries with `#ifndef` defaults — the HLSL preprocessor `#if` is integer-only.
* **Crisp Cel Ramp:** Band transition widths tightened (0.035/0.025 → 0.02/0.015), cast-shadow hardening sharpened to `smoothstep(0.35, 0.65)`, the deep-shadow band now `lerp(c, c*c, 0.5)` instead of `c*c` (full squaring doubles chroma and reads burnt), and IBL ambient for toon materials quantized to 2 luma steps so the shadow fill stays flat.
* **`Materials/Toon` Library:** The entire material tree duplicated as ready-made cel-shaded presets — `CUSTOM_ENABLE 8` with per-category shadow colors (skin, hair including procedural presets, eyes, cloth, foliage, default lavender) — plus base cel and tone-based templates and a README. `Editor/` skipped; `Programmable/Water` and `Wetness` copied verbatim; all `MAP_FROM 1/2` texture references resolve inside the tree. See [Toon Shading](Toon-Shading).
* **Fixed SSGI On Toon Receivers:** The 4-step luma ladder in the GI combine zeroed bounced GI darker than 0.125 luma — which is essentially all bounce light — so CEL/TONEBASED materials received no SSGI at all. Toon receivers now take the generic Reinhard×albedo path; the double bilateral blur already keeps GI low-frequency enough not to smear the bands.

### v1.15.0
* **Strengthened Contact Shadows:** Decoupled from the Hi-Z traversal into a flat jittered linear march over a dual depth surface (freeing ps_3_0 temp registers in every lighting pass that inlines it); the trace range was lengthened 3× (up to 1.5 view-space units) with high-exponent visibility so micro-occlusion reads near sun-shadow darkness at typical camera distances, and occlusion now scales continuously with ray penetration — giving shadow edges a real penumbra instead of a frozen diagonal dither line.
* **Calibrated Skin GI Bounce:** Skin's emitter contribution is clamped to a gain-invariant reference level (`SKIN_GI_EMISSION_SCALE 0.04`) — boosting SSGI fills the room without amplifying skin into a light source, while skin-to-skin bounce still scales — and skin reception dropped its extra Reinhard compression, so SSGI+ lights skin as linearly as every other surface.
* **Sane SSS Defaults & Grounded Skin:** Fixed the swapped `mSSSSIntensityMin/Max` controller defaults (restored Min 0.04 / Max 0.02, matching upstream) so `SSSS+`/`SSSS-` widen/narrow the kernel as documented, and raised `SKIN_AO_STRENGTH` to 0.75 so figures no longer glow in cast shadows and stay attached to contact occlusion.
* **HDR Sky Fallback for SSGI:** Sky radiance gathered at ray termination now samples the `EnvLightMap` HDR environment projection (instead of the LDR tonemapped scene background) via 4 jittered taps with a stronger, `SSGISkyLight`-scaled weight — a small bright keyhole such as a window now fills the room instead of collapsing into a single streak.
* **Removed Legacy Matcap Layer:** The optional matcap highlight — the last remaining feature of the upstream forward layer — was redundant under deferred PBR specular + IBL and has been dropped; the Main pass is now purely the alpha cutout into the scene buffer.
* **Deferred-Lighting Optimization Pass:** Removed a duplicated contact-shadow trace in the directional-light pass that ran the 16-step ray twice per lit pixel and squared its darkening; replaced the sun-shadow 5×5 PCF grid (25 taps) with a rotated 12-tap Vogel disk at the same footprint — the previously discarded IGN rotation now actually decorrelates the pattern between pixels; LOD-0 gather steps read G-buffer depth and shading model in a single tap; `DecodeNormal` lost its per-decode branch in favor of a clamp.
* **Removed Dead PCSS Code:** The never-enabled `PCSS_SHADOW_ENABLE` branches (spot blocker search + penumbra filter, directional min/multiply selection) and their helpers (`SearchRegionRadius`, `PenumbraRadius`, `ProjectToLight`) are deleted — no behavior change, they never compiled in. Recoverable from git history if percentage-closer soft shadows ever get wired up for real.
* **Stability:** Initialized diffuse/specular outputs in the area-light shadowless passes, preventing undefined values on the alpha path.

### v1.14.0
* **Forced-Transparency Presets:** `Materials/Transparent/material_force_transparent.fx` and `material_force_glass.fx` force the deferred transparent path on materials regardless of their source alpha — for models authored with opaque flags on see-through parts.
* **Hardened Cel Shading:** CEL/Toon materials now evaluate through the terminator (deep-shadow band instead of a black back side with a hard line at nl = 0), take their band edges from geometry shadow only, harden incoming soft PCF/contact-shadow gradients, gate speculars into a crisp band keyed to the cel threshold, and luma-quantize IBL ambient to 1/4 steps so smooth ambient no longer breaks the bands.
* **Suppression Presets Win Over Exclusion Clips:** SSGI/SSAO/SSR visibility presets ≤ 0 now take effect on additive-blended and sub-0.01-alpha pixels that the exclusion clips previously skipped — suppressed materials no longer receive GI or act as GI emitters (e.g. emissive eyes glowing in dark scenes).
* **SSS Energy Budget Raised to 1.4:** Artistic glow headroom for the additive scatter term.
* **Compiler & Stability Fixes:** Split the directional-light G-buffer decode into two stages to bring `LightSourcePS` back under the ps_3_0 temp-register budget (X4505), repaired Hi-Z includes broken by MME main-fx-relative paths, `[flatten]`-guarded `ShadingMaterial` for gradient legality, and initialized diffuse outputs in shadowless light passes.

### v1.13.0
* **Tinted Glass Presets:** `material_glass_color.fx`, `material_glasses_color.fx`, and `material_plastic_color.fx` inherit the MMD material diffuse color into transmission (`ALBEDO_MAP_APPLY_DIFFUSE`), with hue-preserving `GLASS_TINT_EXPONENT` compression (0.25) so colored glass stays strongly transparent.
* **Unified Alpha Cutout Threshold (0.5):** All deferred passes (`main_ex_alpha`, `main_ex_mask`, `main_ex_noalpha`, `main_ex_with_sphmap`) now use one `ALPHA_THRESHOLD 0.5` — pixels with alpha ≥ 0.5 render as opaque cutouts through the full deferred path (SSR, GI, and shadows apply to them) instead of falling into the forward-blended pass with its sorting artifacts.
* **Wetness Ordered-Dither Alpha Clipping:** The Wetness subsystem modulates its cutout threshold per pixel with Interleaved Gradient Noise (`AlphaDither` over VPOS) — semi-transparent texels near the threshold dissolve into a stochastic screen-door pattern instead of clipping along hard geometry edges.

### v1.12.0
* **Rough Specular GI (`SSGI_SPECULAR_GI`):** Reuses the denoised GI radiance as a Fresnel(F0)-weighted indirect specular term, filling colored indirect reflections on rough surfaces where mirror SSR misses and the IBL cubemap is too blurry. Automatically off for skin, glass, and emissive materials.
* **Hi-Z Traced Glass Refraction (`GLASS_REFRACTION`):** Refracted rays are traced through the Hi-Z depth pyramid to the true background point, falling back to the flat screen-offset path on miss. Fully independent of GI/SSR — it builds its own Hi-Z pyramid when neither feature is active.
* **Depth-Validated TAA History (`AA_QUALITY 6`):** Stores per-frame linear depth in a second render target and rejects stale history when the reprojected point mismatches what was visible last frame, killing ghosting on moving models and disocclusions.
* **Outdoor Sky Radiance Gather:** SSGI rays escaping towards the background gather skybox radiance at ray termination for smooth ambient fill; temporal phase dither activates only under TAA, static spatial dither keeps SMAA/FXAA modes stable.
* **Multi-Bounce Quadratic AO Attenuation:** AO² curve applied to multi-bounce GI diffuse irradiance — HBAO contact shadows can darken corners deeply without GI wash-out.
* **Banding & Self-Illumination Fixes:** White-noise hash jitter replaces IGN (whose fixed diagonal gradient survived the bilateral filter as banding without temporal accumulation), positive hemisphere cosine threshold eliminates coplanar floor self-sampling rings, jitters sky-fallback tap distances, samples MMD background via `ScnSamp` on sky pixels, and widens the indirect-mode denoiser.
* **Optimized Hi-Z SSR & BRDF Energy Conservation:** View-space near-plane ray clipping, roughness-adaptive initial mip level, temporal dither for contact reflections, cross-bilateral geometry-aware (depth/normal) roughness pre-filtering, and analytical multi-scattering energy compensation in `SpecularBRDF_GGX`.
* **Scale-Invariant Separable SSSS:** Kernel-relative world-space tolerance and a 16px blur kernel clamp keep subsurface scattering correct on macro-shot miniatures; guards `normalize()` NaN and marches translucency thickness probes past sky holes.
* **Physical Dermal Reflectance & Bounded Skin GI Emission:** Skin albedo clamped to real dermal reflectance (10–45%) once in `DecodeGbuffer` so every consumer (direct, IBL, SSS, GI) stays physical; additive SSS capped to incident irradiance (`SKIN_SSS_ENERGY_BUDGET`), IBL cavity light-bleed bounded (5.5x → 0.8x), skin bounce emission suppressed to 12% (`SKIN_GI_EMISSION_SCALE`), and scattered skin AO unified under `SKIN_AO_STRENGTH`.
* **New Debug Controller Morphs:** `SSGIEmissiveBoost`, `SSGIModeGain`, and `SSGISkyLight` tuning knobs (stock at 0) in the Other panel, plus the previously dormant SSGI cone angle now wired to the gather radius.
* **Hair Whorl Fix:** Anisotropic tangent degeneracy at the hair crown resolved.

### v1.11.1
* **Hi-Z SSR Stabilization:** Near-plane ray endpoint clamping (Z ≥ 0.05) eliminates negative-W projective inversions; adaptive mip-texel DDA stepping removes cell boundary oscillation and horizontal scanline noise; symmetric 2×2 box reduction offsets stop cumulative spatial drift across mip levels; smooth Hermite confidence weighting preserves grazing and downward-tilted floor reflections; blur kernel scale guarded against division by zero.
* **Decoupled Occlusion:** SSAO/HBAO no longer depend on the Hi-Z buffer, resolving reflection banding and specular occlusion cutouts.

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
