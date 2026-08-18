# Global Illumination (SSGI 2.0)

Ray-MMD ReForge introduces **SSGI 2.0**, a real-time Screen-Space Global Illumination pipeline designed to replace legacy voxel systems with stable, artifact-free indirect lighting.

---

## Visual Comparison

| Disabled (`GI_ENABLE 0`) | Mode 1: Accent (`GI_ENABLE 1`)* | Mode 2: Indirect (`GI_ENABLE 2`) |
| :---: | :---: | :---: |
| ![GI Disabled](images/gi_off.png) | ![GI Accent](images/gi_accent.png) | ![GI Indirect](images/gi_indirect.png) |

*\*Note: In the Accent mode preview above, the `SSGI+` controller slider was set to maximum to clearly demonstrate local bounce distribution.*

---

## Operating Modes

Configured via `GI_ENABLE` in `ray.conf`:

### Mode 1: Accent (`GI_ENABLE 1`)
* **Focus:** Crisp, focused local contact bounces and vibrant emissive lighting.
* **Characteristics:** Short world radius, strict ray angle validation, and zero background light bleed.
* **Best Used For:** Bright daytime outdoor scenes, high-action dance animations, and stylized anime visuals where clean local contrast is preferred over full room diffuse ambient wash.

### Mode 2: Indirect / UE5 Multi-Bounce (`GI_ENABLE 2` - Default)
* **Focus:** Cinematic, room-filling diffuse indirect illumination inspired by Unreal Engine 5 Lumen.
* **Key Mechanisms:**
  1. **75-Meter World Radius:** Rays travel across rooms to gather light from large distant walls, floors, and ceilings.
  2. **180-Degree Lambertian Emission Lobe:** Samples surfaces across the full upper hemisphere rather than narrow point-to-point vectors.
  3. **Jimenez Multi-Bounce Approximation:** Compensates for secondary and tertiary light bounces between colored surfaces, deeply enriching shadows with colored bounce.
  4. **Photometric Soft-Knee Compression:** Uses a non-linear highlight curve:
     $$\text{GI}_{\text{final}} = \frac{\text{GI}}{1.0 + \text{GI} \cdot 0.65}$$
     This boosts dark shadows by $2.0\times$ while rolling off high-intensity hotspots, eliminating skin burnouts and over-exposure.

---

## Real-Time Control via `ray_controller.pmx`

You can control Global Illumination dynamically in MMD without modifying code:

| Morph Slider | Description |
| :--- | :--- |
| **`SSGI+`** | Boosts global illumination radiance multiplier (up to $3.0\times$). |
| **`SSGI-`** | Decreases global illumination strength down to zero. |

---

## Noise & Artifact Mitigation

SSGI 2.0 eliminates classic screen-space GI artifacts through three architectural techniques:

1. **Interleaved Gradient Noise (IGN):** Replaces pseudo-random white noise with screen-space blue-noise dithering for clean spatial distribution.
2. **Staggered Step Jitter:** Every ray along a direction samples depth at quadratic staggered intervals, completely dissolving concentric ring banding.
3. **Bilateral Depth-Plane & Normal Filtering:** The 2-pass spatial blur filter weights samples by plane distance ($|\mathbf{N} \cdot (\mathbf{P} - \mathbf{P}_0)|$) and normal cosine, preventing color bleeding across geometric edges and character silhouettes.

---

## SSGI Visibility Masking (`SSGIVisibilityMap`)

When `GI_ENABLE > 0`, Ray-MMD ReForge exposes a dedicated **`SSGIVisibilityMap`** tab in the MMD MMEffect mapping window (identical to `SSAO` and `SSR` visibility controls).

### Purpose
* **Prevent Unwanted Emitter Bleed:** Anime eyes and stylized models often use slight emissive properties (`emissiveIntensity = 0.15`) so pupils don't go pitch black in cast shadows. The SSGI visibility mask stops these emissive elements from acting as giant light bulbs that bleed bright bounce light onto the surrounding face.
* **Prevent Receiver Over-Brightening:** Masked objects do not receive ambient indirect room illumination, preserving stylized anime color palettes.

### How to Use
1. Open the **MMEffect** window in MMD.
2. Switch to the **`SSGIVisibilityMap`** tab.
3. Select your model's eye or accessory subsets.
4. Right-click and assign **`Shadow/SSGI visibility 0.0.fx`** (or partial visibility presets `0.1.fx` to `0.9.fx`).

