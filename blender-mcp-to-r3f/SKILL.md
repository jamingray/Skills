---
name: blender-mcp-to-r3f
description: >-
  Use when building photorealistic interactive 3D web experiences from Blender MCP
  to React Three Fiber (Three.js), baking Cycles procedural materials into 2K PBR/ORM
  texture atlases for Draco-compressed .glb export, wiring ANIM_/GLOW_/GLASS_/CAM_
  scene prefixes, or troubleshooting glTF lighting, bloom blowout, and shader issues in R3F.
---

# Blender MCP to React Three Fiber

End-to-end 4-milestone pipeline for authoring detailed 3D environments in live **Blender 4.x/5.x** via **Blender MCP**, baking procedural Cycles shaders into 2K PBR + ORM texture atlases, exporting Draco-compressed `.glb` assets, and rendering interactive web experiences in **React Three Fiber**.

## Prerequisites & Blender 5.x API Rules

1. **Verify MCP connection first**: Call `get_addon_status` and `get_scene_info` before running `execute_blender_code`. Pass `user_prompt` verbatim on every MCP tool call.
2. **Lookup shader nodes by `node.type`**: Never look up nodes by localized name (use `next(n for n in nt.nodes if n.type == "BSDF_PRINCIPLED")`).
3. **Blender 4.1+/5.x compatibility**:
   - Never use `ShaderNodeTexMusgrave` (removed); use `ShaderNodeTexNoise` with `noise_type = 'MULTIFRACTAL'` or `'FBM'`.
   - Never set deprecated `mesh.use_auto_smooth`; apply `BEVEL` + smooth polygons + `WEIGHTED_NORMAL` instead.
   - Set `scene.render.engine = 'CYCLES'` inside `try/except TypeError`, then enable `OPTIX` or `CUDA` GPU in Cycles preferences.

## Non-Negotiable Scene Conventions

- **Targetable Naming Prefixes**:
  - `ANIM_*` — Animated meshes with centered local pivots (`ANIM_CeilingFan`, `ANIM_HologramRing`).
  - `GLOW_*` — Emissive meshes (`toneMapped = false`, `emissiveStrength > 2.0`) for selective bloom (`GLOW_NeonSign`, `GLOW_CRTScreen`, `GLOW_MonitorMain`).
  - `GLASS_*` — Separate transparent/shader-override meshes (`GLASS_RainWindow`, `GLASS_Terrarium`).
  - `CAM_*` — Named camera presets with baked look-at quaternions (`CAM_Overview`, `CAM_Desk`).
  - `ARCH_*`, `PROP_*` — Static architecture and hero props.
- **Geometry Edge Density**: Apply `Bevel(width=0.004, segments=3, limit_method='ANGLE', use_clamp_overlap=True)` + smooth shading + `WeightedNormal(keep_sharp=True)` to every hard-edged mesh. Exempt only single-quad `GLASS_*`, cloth-simulated fabrics, emissive strips, and organic foliage.
- **UV Hygiene**: Assign a UV map to every mesh at creation. Give screens and windows (`GLASS_*`, `GLOW_*` displays) clean `0..1` planar UVs aligned to vertical `+V`.
- **Coordinate Conversion (Blender Z-up -> Three.js Y-up)**: `(x, y, z)_blender -> (x, z, -y)_threejs`.

## 4-Milestone Workflow

### Milestone 1 — Architectural Shell & Framing
1. Reset scene, configure Metric units (`scale_length = 1.0`) and Cycles GPU, and create organized collections (`01_Architecture`, `02_Window`, `03_Mezzanine`, `04_Animated`, `05_Cameras`, `06_Lighting`).
2. Build cutaway structural geometry with true cross-sections (I-beams, recessed sills, mullions, stairs) and dark matte cutaway section caps.
3. Place `CAM_*` cameras and preview lights (`visible_camera = False` on exterior area lights), save a `.blend` snapshot, and inspect via `look(mode="camera", shading="rendered")` and `look(mode="angles", shading="solid")`.

### Milestone 2 — Hero Props & Lived-In Details
1. Populate organized prop collections (`07_HackerDesk`, `08_MezzanineProps`, `09_TechClutter`) with non-uniform organic rotations (`±2°..±25°`) so nothing looks grid-aligned.
2. For draped fabrics (blankets/throws), add `COLLISION` to underlying surfaces, run `CLOTH` simulation over frames `1..28`, bake via `evaluated_get(depsgraph)`, apply `SOLIDIFY`, remove temporary `COLLISION`, and assert Z-bounds rest cleanly on the support mesh.
3. Run programmatic verification (0 missing required names, 0 meshes without UVs, 0 bevel violations) and multi-angle `look` checks before proceeding.

### Milestone 3 — Lighting, Cycles 2K Atlas Baking & Draco `.glb` Export
See [references/blender-baking-pipeline.md](./references/blender-baking-pipeline.md) for full `bpy` baking and `.glb` audit scripts.
1. Save a `*_source.blend` backup **before** applying modifiers or replacing materials.
2. Bake procedural emissive displays (`1024×1024` `EMIT`) to PNGs and rebuild their materials with only the baked `Image Texture` wired to `Emission Color` (`Emission Strength > 2.0`).
3. Partition bakeable meshes into 3–4 material atlases (e.g., `Architecture`, `Metals`, `WoodsFabrics`, `Props`).
4. **Bake one atlas per MCP call** (`2048×2048`) to stay safely under MCP tool timeouts:
   - Keep original `"UVMap"` as `active_render = True` while creating `"UVMap_Bake"` for `smart_project` + `pack_islands`.
   - Bake `BaseColor` (`DIFFUSE` color pass with `Metallic` temporarily zeroed), `Roughness`, `Normal`, `AO`, and `Metallic` (`EMIT` override).
   - Pack `R = AO, G = Roughness, B = Metallic` into an `_ORM.png` via NumPy and wire a `glTF Material Output` (`Occlusion`) node group.
5. Audit for **0** procedural shader nodes (`TEX_NOISE`, `TEX_BRICK`, `TEX_WAVE`, `TEX_CHECKER`) and `emissiveStrength > 2.0` on all `GLOW_*` meshes.
6. Export `.glb` with Draco compression (`level=6`) + WebP (`quality=85`) to `public/models/` and verify file size `< 25 MB` and required node names in the `.glb` JSON chunk.

### Milestone 4 — React Three Fiber Web App & Verification
See [references/r3f-scene-patterns.md](./references/r3f-scene-patterns.md) for verified package versions, traversal, shaders, post-processing, and GSAP patterns.
1. Scaffold Vite + React + TypeScript + Tailwind and copy local Draco decoders from `node_modules/three/examples/jsm/libs/draco/gltf/*` to `public/draco/`.
2. Traverse the loaded glTF scene:
   - **Mute `THREE.Light` nodes** exported from Blender (`KHR_lights_punctual` Watts scale ~100× too bright in Three.js).
   - Override `GLASS_*` with custom GLSL `ShaderMaterial` or crisp `MeshPhysicalMaterial`.
   - Set `toneMapped = false` and `emissiveIntensity > 1.5` on `GLOW_*` meshes.
   - Attach raycast `onClick` hotspots and `pointer` cursor feedback.
3. Add exterior instanced atmosphere, procedural `<Environment><Lightformer>` IBL (no external HDRI fetches), `<EffectComposer>` (`N8AO`, selective `<Bloom luminanceThreshold={1.1} />`, `Vignette`), GSAP camera transitions, and Web Audio ambient synthesis.
4. Run `npx tsc --noEmit && npm run build`, start Vite (`npx vite --host 127.0.0.1 --port 5173`), and visually verify desktop presets + `390×844` mobile layout with zero console or WebGL warnings.

## Common Failure Modes & Fixes

| Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| MCP `execute_blender_code` times out during baking | Baking multiple 2K atlases (with 32-sample AO) in one call exceeds 3m0s | Bake **1 atlas per MCP call** with `AO` at 16 samples |
| Baked metals appear pitch black in `BaseColor` | Cycles `DIFFUSE` pass outputs `(0,0,0)` where `Metallic == 1.0` | Temporarily set `Metallic = 0.0` for `BaseColor` bake, then restore |
| Procedural brick/wood shifts after Smart UV Project | `UVMap_Bake` became `active_render` before baking | Pin `ShaderNodeUVMap("UVMap")` and keep it `active_render = True` until bake completes |
| Whole room blows out white in Three.js | Blender `KHR_lights_punctual` Watts export ~100× too bright alongside R3F lights | Traverse `gltf.scene` and disable/zero `child instanceof THREE.Light` |
| `warning X3595` in WebGL shader | `pow(negative_val, exp)` or derivative ops in varying loops | Replace `pow(sin(x), 6.0)` with explicit multiplication (`s2*s2*s2`) |
| `npm run dev -- --port 5173` serves 404 | `npm` stripped `--` and passed `5173` as Vite's root directory | Launch directly with `npx vite --host 127.0.0.1 --port 5173` |
