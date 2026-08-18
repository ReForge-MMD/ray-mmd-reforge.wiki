# Lighting & Shadows

Ray-MMD ReForge combines physically based analytic light sources with cascaded shadow mapping and screen-space contact shadows.

---

## 1. Light Types

| Light Type | PMX Path | Shader FX Path | Use Case |
| :--- | :--- | :--- | :--- |
| **Directional (Sun)** | `Lighting/DirectionalLight/directional_light.pmx` | `directional_lighting.fx` | Sun, moon, outdoor key light. |
| **Point Light** | `Lighting/PointLight/point_light.pmx` | `point_lighting.fx` | Bulbs, fire, small omnidirectional sources. |
| **Spot Light** | `Lighting/SpotLight/spot_light.pmx` | `spot_lighting.fx` | Flashlights, stage spotlights, lamps. |
| **Tube Light** | `Lighting/TubeLight/tube_light.pmx` | `tube_lighting.fx` | Fluorescent tubes, neon rods, laser swords. |
| **Sphere Light** | `Lighting/SphereLight/sphere_light.pmx` | `sphere_lighting.fx` | Large area diffuse lights, softboxes. |

---

## 2. Setting Up Lights in MMD

1. Load the respective `.pmx` from the `Lighting/` directory.
2. Open the **MMEffect** window -> **`LightMap`** tab:
   * Right-click the light model and assign the matching `.fx` shader.
3. Position and rotate the light bone in MMD:
   * **Bones:** Control position and orientation.
   * **Morph Sliders on Light Model:** Adjust color (R/G/B), intensity (Range, Attenuation), and shadow softness.

---

## 3. Shadow Systems

### Cascaded Shadow Maps (CSM)
* Configured via `SUN_SHADOW_QUALITY` in `ray.conf`.
* Splits the camera frustum into up to 4 depth cascades, maintaining high shadow resolution near the camera while covering distant landscapes.
* ReForge features softened PCF (Percentage-Closer Filtering) gradients to eliminate staircasing artifacts on 1024px and 2048px cascade maps.

### Screen-Space Contact Shadows
* Configured via `CONTACT_SHADOW_QUALITY` in `ray.conf`.
* Solves shadow detachment (*peter-panning*) using **Hi-Z hierarchical screen-space raymarching** (`HiZ_TraceRayDetailed`).
* **Key Features:**
  * **Hierarchical Depth Stepping:** Rapidly traverses empty screen space and refines steps near contact geometry.
  * **Dual-Hemisphere Terminator Fade:** Eliminates false wall / silhouette shadow detachment artifacts on curved surfaces.
  * **Slope-Scaled Normal Bias:** Completely prevents self-shadow acne on thin geometry.
* Grounds characters and creates sharp micro-shadows under eyelashes, nostrils, hair strands over the forehead, and shoes on the ground.

| Disabled (`CONTACT_SHADOW_QUALITY 0`) | Enabled (`CONTACT_SHADOW_QUALITY 2`) | Debug Raymarch Buffer |
| :---: | :---: | :---: |
| ![Contact Shadows Off](images/contact_shadows_off.png) | ![Contact Shadows On](images/contact_shadows_on.png) | ![Contact Shadows Debug](images/contact_shadows_on_debug.png) |
