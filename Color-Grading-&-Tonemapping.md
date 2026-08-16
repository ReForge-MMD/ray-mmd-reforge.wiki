# Color Grading & Tonemapping

Ray-MMD ReForge processes the entire lighting and composite pipeline in High Dynamic Range (HDR) linear color space before applying tonemapping and color grading.

---

## 1. Tonemap Operators Overview

Configured via `HDR_TONEMAP_OPERATOR` in `ray.conf`:

| Operator ID | Name | Description | Best For |
| :--- | :--- | :--- | :--- |
| **8 (Default)** | **AgX (Blender 4.0)** | Troy Sobotka's 6th-order polynomial S-curve (16.5 EV). Hue-preserving highlight roll-off. | General production, cinematic, high contrast. |
| **4** | **ACES (Nannestad)** | Film industry standard ACES RRT/ODT fit. High vibrancy. | Punchy, stylized projects. |
| **2** | **Hable (Uncharted 2)** | Filmic curve developed by John Hable for Naughty Dog. | Gritty realism, game cinematics. |
| **1** | **Reinhard** | Simple luminance-based hyperbolic compression. | Low-contrast soft looks. |
| **0** | **Linear** | Uncompressed raw linear color (requires external LUT). | Custom post-grading workflows. |

---

## 2. Visual Tonemapper Comparison (+50% Contrast)

| Reinhard (`HDR_TONEMAP_OPERATOR 1`) | ACES (`HDR_TONEMAP_OPERATOR 4` / `5`) | AgX (`HDR_TONEMAP_OPERATOR 8` - Default) |
| :---: | :---: | :---: |
| ![Reinhard](images/tonemap_reinhard.png) | ![ACES](images/tonemap_aces.png) | ![AgX](images/tonemap_agx.png) |

*\*All previews rendered with `Contrast+` elevated to ~50% on `ray_controller`. Notice how ACES suffers from severe hue-skewing (skin burning into yellow/orange), whereas AgX cleanly preserves authentic skin tones and cinematic dynamic range.*

---

## 3. Why AgX is the Default Standard in ReForge

* **Highlight Roll-off Without Hue-Skew:** In older tonemappers (like ACES or Reinhard), pushing exposure or contrast causes bright skin to burn into harsh yellow/orange and skies into cyan. AgX gracefully desaturates intense highlights towards white while maintaining exact color hues.
* **Extreme Contrast Tolerance:** You can push `Contrast+` on `ray_controller` up to 50%+ without crushing shadow details or burning skin highlights.

---

## 4. Post-Processing Features on `ray_controller`

| Morph Slider | Description |
| :--- | :--- |
| **`Exposure+` / `Exposure-`** | Linear exposure compensation in EV stops. |
| **`Contrast+` / `Contrast-`** | S-curve contrast adjustment. |
| **`Saturation+` / `Saturation-`** | Color saturation scaling. |
| **`BloomThreshold` / `BloomIntensity`** | Controls the brightness threshold and radiance of the lens bloom glow. |
| **`StarIntensity`** | Controls Panavision anamorphic flare streak brightness. |
| **`Temperature+` / `Temperature-`** | Adjusts white balance between warm sunset and cool daylight. |
| **`Vignette`** | Optical lens edge darkening. |
| **`FogEnable` / `FogDensity`** | Volumetric atmospheric depth haze. |
