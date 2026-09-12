# Quick Start Guide

This guide walks you through setting up a complete Ray-MMD ReForge scene in MikuMikuDance (MMD) from scratch.

---

## 1. Prerequisites

1. **MikuMikuDance (64-bit recommended):** MMD v9.26 or higher.
2. **MikuMikuEffect (MME):** Ensure `MMEffect_x64.dll` is installed in your MMD root directory.
3. **GPU Drivers:** Updated graphics drivers supporting DirectX 9 / Shader Model 3.0.

---

## 2. Setting Up the Base Engine

1. **Load the Main Effect (`ray.x`):**
   * Drag and drop `ray.x` from the main Ray-MMD folder into MMD, or load it via `Accessory Manipulation` -> `Load`.
   * *Note: The screen will initially appear black or flat grey until lighting and skybox are configured.*

2. **Load the Controller (`ray_controller.pmx`):**
   * Drag and drop `ray_controller.pmx` into MMD, or load it via `Model Manipulation` -> `Load`.
   * This model provides morph sliders in MMD for real-time adjustments (Bloom, Exposure, Contrast, Sun rotation, SSGI intensity, Fog, etc.).

---

## 3. Setting Up the Skybox / Environment Lighting

Ray-MMD is an image-based lighting (IBL) renderer and requires a skybox for ambient reflections.

1. Open any skybox folder inside `Skybox/` (for example, `Skybox/Helipad GoldenHour/` or `Skybox/Time of day/`).
2. Load the `.pmx` model (e.g. `Helipad GoldenHour.pmx` or `Sky with box.pmx`).
3. Open the **MMEffect** window (top right button in MMD):
   * Go to the **`EnvLightMap`** tab.
   * Right-click the skybox model and select `Set Effect`.
   * Assign the corresponding lighting shader (e.g. `Sky with box.fx` or `Time of day.fx`).

---

## 4. Assigning Materials to Models

1. Load your character or stage `.pmx` model into MMD.
2. Open the **MMEffect** window:
   * **`Main` tab:** Assign `Main/main.fx` to your model (or `Main/main_alpha.fx` if the model has transparent parts).
   * **`MaterialMap` tab:** Assign appropriate materials from the `Materials/` folder to each material subset of your model:
     * **Skin:** `Materials/Skin/material_skin.fx` (or `material_skin_beige.fx`, etc.).
     * **Hair:** `Materials/Hair/material_hair.fx`.
     * **Eyes:** `Materials/Eye/material_eye_anime.fx` or `material_eye.fx`.
     * **Clothing / Fabric:** `Materials/Cloth/material_cloth.fx`.
     * **Metals:** `Materials/Metallic/material_metal.fx`.
     * **Glass:** `Materials/Transparent/material_glass.fx`.

<p align="center">
  <img src="images/mme_setup.png" alt="MMEffect Setup Window" width="550"/>
</p>

---

## 5. Adding Sun and Additional Lights (Optional)

1. **Sun Light (Directional):**
   * Inside `Lighting/DirectionalLight/`, load `directional_light.pmx`.
   * In MME -> `LightMap` tab, assign `directional_lighting.fx`.
   * Rotate the light bone in MMD to change the sun angle.
2. **Point / Spot Lights:**
   * Load `point_light.pmx` or `spot_light.pmx` from the `Lighting/` directory.
   * Assign `point_lighting.fx` or `spot_lighting.fx` in the `LightMap` tab.

---

## 6. Adjusting Scene Parameters via Controller

Select `ray_controller` in MMD and use the facial sliders:
* **Exposure (`Exposure+` / `Exposure-`):** Adjust scene overall brightness.
* **Contrast (`Contrast+`):** Boost filmic contrast (AgX handles high contrast cleanly).
* **Bloom (`BloomThreshold`, `BloomRadius+` / `BloomRadius-`):** Control the soft glow around lights.
* **SSGI (`SSGI+` / `SSGI-`):** Increase or decrease screen-space indirect diffuse bouncing.
* **Temperature (`Temperature+` / `Temperature-`):** Warm up or cool down the color temperature.

> [!TIP]
> **Optional Controllers:**
> * **`ColorGradingController.pmx`**: Load into scene for full linear HDR 3-way split-toning (Lift/Gamma/Gain), 2D white balance, Vibrance, and cinematic presets (Teal & Orange, Bleach Bypass, etc.).
> * **`SkyVisibilityController.pmx`**: Load into scene to dynamically balance macro ambient occlusion under roofs, bridges, and covered geometry.
