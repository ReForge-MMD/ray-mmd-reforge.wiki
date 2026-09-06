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

### Cascaded Shadow Maps (CSM) & PCSS Soft Shadows
* Configured via `SUN_SHADOW_QUALITY` and `SUN_SHADOW_PCSS_ENABLE` in `ray.conf`.
* Splits the camera frustum into up to 4 depth cascades, maintaining high shadow resolution near the camera while covering distant landscapes.
* **Percentage-Closer Soft Shadows (PCSS):**
  * Evaluates contact-hardening penumbra: shadows cast near the contact base (e.g. feet touching ground) are razor-sharp, while distant occluder shadows (e.g. tree crowns, raised arms) naturally diffuse into realistic soft penumbras.
  * Preserves world-space radius continuity across cascade splits to prevent jarring seams or popping when the camera moves.
  * Quality presets (`SUN_SHADOW_PCSS_ENABLE 1..4`): from 12 blocker / 16 PCF taps up to Ultra 32 blocker / 48 PCF taps.

### Screen-Space Contact Shadows
* Configured via `CONTACT_SHADOW_QUALITY` in `ray.conf`.
* Solves shadow detachment (*peter-panning*) with a short screen-space ray marched towards the light source.
* **Key Features:**
  * **Flat Linear March:** A short, budget-friendly ray tuned for the lighting passes it inlines into.
  * **Dual-Hemisphere Terminator Fade:** Eliminates false wall / silhouette shadow detachment artifacts on curved surfaces.
  * **Slope-Scaled Normal Bias:** Completely prevents self-shadow acne on thin geometry.
  * **Penetration-Based Penumbra:** Occlusion scales continuously with ray penetration, giving shadow edges a soft, dither-free falloff.
* Grounds characters and creates sharp micro-shadows under eyelashes, nostrils, hair strands over the forehead, and shoes on the ground.

### Screen-Space Global Shadows (SSGS)
* Configured via `SSGS_QUALITY` in `ray.conf` (16 to 32 steps, up to 15m world range).
* Long-range directional raymarched shadows toward the sun with distance-adaptive soft penumbra expansion, grounding characters and geometry independently of shadow map resolution.

---

## 4. Directional Water Caustics (`CausticsController.pmx`)

Ray-MMD ReForge features real-time screen-space directional water caustics (`WATER_CAUSTICS_ENABLE 1` in `ray.conf`):
* Back-projects scene depth points along the directional sun ray to the analytical water plane ($Y = \text{WATER\_CAUSTICS\_SURFACE\_Y}$).
* Computes analytical wave curvature and Jacobian flux concentration, creating sharp dynamic light ribbons on submerged surfaces, pool bottoms, and character skin underwater.
* Includes chromatic dispersion across wave refraction wavelengths for iridescent caustic edges.
* **`CausticsController.pmx` Controls:**
  * `WaterHeight+` / `WaterHeight-`: Adjusts world-space water plane elevation ($Y$).
  * `Caustics+` / `Caustics-`: Fine-tunes underwater light focus and brightness.
  * `Speed+` / `Speed-` / `Scale+`: Modulates wave ripple frequency and scale.

---

## 5. Top-Down Sky Visibility & Macro Heightfield AO (Snowdrop Engine)

Ray-MMD ReForge introduces real-time directional sky visibility and heightfield macro ambient occlusion inspired by Ubisoft's **Snowdrop Engine** (GDC 2016):

### The Problem It Solves
In standard MMD / Ray-MMD setups, environment IBL and ambient skylight diffuse uniformly illuminate all surfaces regardless of overhead geometry. Characters standing under canopies, roofs, bridges, porches, or inside open doorways suffer from severe **ambient light leaking**, glowing unnaturally in covered spaces.

* **The Crude Hack (`EnvDiffLight-`):** Often attempted in the community, this morph acts as a global dimmer that kills sky diffuse lighting everywhere across the entire scene, plunging distant open-sky buildings and roads into flat, pitch-black darkness.
* **The Snowdrop Solution (`SkyVisibility`):** Evaluates spatial overhead occlusion directly from scene depth using directional horizon search and cone tracing. Surfaces with clear sky exposure retain full vibrant daylight, while surfaces under overhead geometry receive realistic macro ambient shadowing.

### Configuration (`ray.conf`)
```hlsl
// Top-Down Sky Visibility / Heightfield Ambient Occlusion (Snowdrop Engine / GDC 2016)
// 0 : Disabled
// 1 : Enabled (Fast 4-direction horizon search)
// 2 : Enabled (Cinematic 8-direction cone-tracing)
#define SKY_VISIBILITY_ENABLE 2
```

### Dedicated Controller (`SkyVisibilityController.pmx`)
Load `SkyVisibilityController.pmx` into your scene to dynamically balance sky occlusion:
* **`Intensity+` / `Intensity-`** (alias: `SkyVis+` / `SkyVis-`): Amplifies macro sky occlusion up to 3× or attenuates it down to 0.
* **`Radius+` / `Radius-`:** Modulates the overhead occluder search footprint (up to 2.5× wider or 0.25× narrower; coverage extends up to 400 world units with seamless distance falloff).
* **`Floor+` / `Floor-`:** Raises minimum ambient floor up to 0.6 or drops it to 0.0 to allow pitch-black occlusion in deep tunnels and interior rooms.
* **`Contrast+` / `Contrast-`:** Adjusts the occlusion power curve exponent (up to 2.5× sharper or 0.4× softer).
* **`Position` (Center Bone):** World-space bone allowing you to explicitly anchor the 400-unit heightfield map center over any character, vehicle, or point of interest.

---

| Disabled (`CONTACT_SHADOW_QUALITY 0`) | Enabled (`CONTACT_SHADOW_QUALITY 2`) | Debug Raymarch Buffer |
| :---: | :---: | :---: |
| ![Contact Shadows Off](images/contact_shadows_off.png) | ![Contact Shadows On](images/contact_shadows_on.png) | ![Contact Shadows Debug](images/contact_shadows_on_debug.png) |
