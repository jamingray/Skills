# Blender 4.x/5.x Cycles Baking & Draco glTF Reference

## 1. Hard-Edge Geometry & Box UV Helpers

```python
import bpy, bmesh, math
from mathutils import Vector

def apply_hard_edge_finish(obj, width=0.004, segments=3):
    if obj.type != 'MESH':
        return
    for poly in obj.data.polygons:
        poly.use_smooth = True
    for m in list(obj.modifiers):
        if m.type in ('BEVEL', 'WEIGHTED_NORMAL'):
            obj.modifiers.remove(m)
    bev = obj.modifiers.new(name="Bevel", type='BEVEL')
    bev.width = width
    bev.segments = segments
    bev.limit_method = 'ANGLE'
    bev.angle_limit = math.radians(30.0)
    bev.use_clamp_overlap = True
    wn = obj.modifiers.new(name="WeightedNormal", type='WEIGHTED_NORMAL')
    wn.keep_sharp = True

def box_uv_project(bm, scale=1.0):
    uv_layer = bm.loops.layers.uv.verify()
    for face in bm.faces:
        n = face.normal
        ax, ay, az = abs(n.x), abs(n.y), abs(n.z)
        for loop in face.loops:
            co = loop.vert.co
            if az >= ax and az >= ay:
                u, v = co.x * scale, co.y * scale
            elif ax >= ay and ax >= az:
                u, v = co.y * scale, co.z * scale
            else:
                u, v = co.x * scale, co.z * scale
            loop[uv_layer].uv = (u, v)
```

## 2. Cycles GPU 2K Atlas Baking + NumPy ORM Packing

Run **one atlas group per MCP call** (`res=2048`, `AO` at 16 samples) so execution stays well under the 3-minute MCP timeout:

```python
import bpy, math, os
import numpy as np

def get_gltf_output_group():
    grp = bpy.data.node_groups.get("glTF Material Output")
    if grp:
        return grp
    grp = bpy.data.node_groups.new("glTF Material Output", "ShaderNodeTree")
    grp.interface.new_socket(name="Occlusion", in_out='INPUT', socket_type='NodeSocketFloat')
    return grp

def bake_atlas_group(atlas_name, obj_names, tex_dir, res=2048):
    scene = bpy.context.scene
    objs = [bpy.data.objects[n] for n in obj_names if n in bpy.data.objects and bpy.data.objects[n].type == 'MESH']
    if not objs:
        return

    # 1. Apply modifiers & add UVMap_Bake while keeping original UVMap active_render=True
    for obj in objs:
        bpy.ops.object.select_all(action='DESELECT')
        obj.select_set(True)
        bpy.context.view_layer.objects.active = obj
        for m in list(obj.modifiers):
            bpy.ops.object.modifier_apply(modifier=m.name)
        uv_bake = obj.data.uv_layers.get("UVMap_Bake") or obj.data.uv_layers.new(name="UVMap_Bake")
        obj.data.uv_layers.active = uv_bake
        for uvl in obj.data.uv_layers:
            if uvl.name != "UVMap_Bake":
                uvl.active_render = True
                break

    # 2. Multi-object Smart UV Project & Pack
    bpy.ops.object.select_all(action='DESELECT')
    for obj in objs:
        obj.select_set(True)
    bpy.context.view_layer.objects.active = objs[0]
    bpy.ops.object.mode_set(mode='EDIT')
    bpy.ops.mesh.select_all(action='SELECT')
    bpy.ops.uv.smart_project(angle_limit=math.radians(66.0), island_margin=0.003)
    bpy.ops.uv.pack_islands(margin=0.003)
    bpy.ops.object.mode_set(mode='OBJECT')

    src_mats = list({s.material for o in objs for s in o.material_slots if s.material})
    scene.render.engine = 'CYCLES'
    scene.cycles.device = 'GPU'
    scene.cycles.use_denoising = False
    scene.render.bake.margin = 8
    scene.render.bake.use_clear = True

    def run_bake(suffix, bake_type, colorspace, samples, pass_filter=None):
        img = bpy.data.images.new(f"Atlas_{atlas_name}_{suffix}", width=res, height=res, alpha=False)
        img.colorspace_settings.name = colorspace
        added = []
        for mat in src_mats:
            if not mat.use_nodes:
                continue
            nt = mat.node_tree
            node = nt.nodes.new("ShaderNodeTexImage")
            node.image = img
            nt.nodes.active = node
            added.append((nt, node))
        scene.cycles.samples = samples
        kw = {"type": bake_type}
        if pass_filter is not None:
            kw["pass_filter"] = pass_filter
        bpy.ops.object.bake(**kw)
        for nt, node in added:
            nt.nodes.remove(node)
        img.filepath_raw = os.path.join(tex_dir, f"Atlas_{atlas_name}_{suffix}.png")
        img.file_format = 'PNG'
        img.save()
        return img

    # BaseColor (temporarily zero Metallic so metals bake true albedo)
    saved_met = {}
    for mat in src_mats:
        bsdf = next((n for n in mat.node_tree.nodes if n.type == "BSDF_PRINCIPLED"), None)
        if bsdf and not bsdf.inputs["Metallic"].is_linked:
            saved_met[mat.name] = bsdf.inputs["Metallic"].default_value
            bsdf.inputs["Metallic"].default_value = 0.0
    img_base = run_bake("BaseColor", 'DIFFUSE', 'sRGB', 6, pass_filter={'COLOR'})
    for mname, val in saved_met.items():
        next(n for n in bpy.data.materials[mname].node_tree.nodes if n.type == "BSDF_PRINCIPLED").inputs["Metallic"].default_value = val

    img_rough = run_bake("Roughness", 'ROUGHNESS', 'Non-Color', 6)
    img_norm  = run_bake("Normal",    'NORMAL',    'Non-Color', 6)
    img_ao    = run_bake("AO",        'AO',        'Non-Color', 16)

    # Metallic via EMIT override
    saved_emit = {}
    for mat in src_mats:
        bsdf = next((n for n in mat.node_tree.nodes if n.type == "BSDF_PRINCIPLED"), None)
        if bsdf:
            m_val = bsdf.inputs["Metallic"].default_value
            saved_emit[mat.name] = (tuple(bsdf.inputs["Emission Color"].default_value), bsdf.inputs["Emission Strength"].default_value)
            bsdf.inputs["Emission Color"].default_value = (m_val, m_val, m_val, 1.0)
            bsdf.inputs["Emission Strength"].default_value = 1.0
    img_met = run_bake("Metallic", 'EMIT', 'Non-Color', 4)
    for mname, (ec, es) in saved_emit.items():
        bsdf = next(n for n in bpy.data.materials[mname].node_tree.nodes if n.type == "BSDF_PRINCIPLED")
        bsdf.inputs["Emission Color"].default_value = ec
        bsdf.inputs["Emission Strength"].default_value = es

    # Pack ORM (R=AO, G=Roughness, B=Metallic)
    px_ao = np.array(img_ao.pixels[:], dtype=np.float32).reshape(res, res, 4)[:, :, 0]
    px_rg = np.array(img_rough.pixels[:], dtype=np.float32).reshape(res, res, 4)[:, :, 0]
    px_mt = np.array(img_met.pixels[:], dtype=np.float32).reshape(res, res, 4)[:, :, 0]
    orm = np.ones((res, res, 4), dtype=np.float32)
    orm[:, :, 0], orm[:, :, 1], orm[:, :, 2] = px_ao, px_rg, px_mt
    img_orm = bpy.data.images.new(f"Atlas_{atlas_name}_ORM", width=res, height=res, alpha=False)
    img_orm.colorspace_settings.name = 'Non-Color'
    img_orm.pixels.foreach_set(orm.ravel())
    img_orm.filepath_raw = os.path.join(tex_dir, f"Atlas_{atlas_name}_ORM.png")
    img_orm.file_format = 'PNG'
    img_orm.save()

    # Build clean glTF-native material
    bmat = bpy.data.materials.new(name=f"MAT_Baked_{atlas_name}")
    bmat.use_nodes = True
    nt = bmat.node_tree
    bsdf = next(n for n in nt.nodes if n.type == "BSDF_PRINCIPLED")
    tex_c = nt.nodes.new("ShaderNodeTexImage"); tex_c.image = img_base
    nt.links.new(tex_c.outputs["Color"], bsdf.inputs["Base Color"])

    tex_orm = nt.nodes.new("ShaderNodeTexImage"); tex_orm.image = img_orm
    sep = nt.nodes.new("ShaderNodeSeparateColor")
    nt.links.new(tex_orm.outputs["Color"], sep.inputs["Color"])
    nt.links.new(sep.outputs["Green"], bsdf.inputs["Roughness"])
    nt.links.new(sep.outputs["Blue"], bsdf.inputs["Metallic"])

    gltf_out = nt.nodes.new("ShaderNodeGroup"); gltf_out.node_tree = get_gltf_output_group()
    nt.links.new(sep.outputs["Red"], gltf_out.inputs["Occlusion"])

    tex_n = nt.nodes.new("ShaderNodeTexImage"); tex_n.image = img_norm
    nmap = nt.nodes.new("ShaderNodeNormalMap")
    nt.links.new(tex_n.outputs["Color"], nmap.inputs["Color"])
    nt.links.new(nmap.outputs["Normal"], bsdf.inputs["Normal"])

    for obj in objs:
        obj.data.materials.clear()
        obj.data.materials.append(bmat)
        for uvl in list(obj.data.uv_layers):
            if uvl.name != "UVMap_Bake":
                obj.data.uv_layers.remove(uvl)
        obj.data.uv_layers["UVMap_Bake"].active = True
        obj.data.uv_layers["UVMap_Bake"].active_render = True
```

## 3. Proxy-Quad Baking (>20 Objects) & Poly Haven Cleanup

- **Large scenes (>20 objects per atlas)**: Bake remaining procedural surface materials onto a single temporary `2m × 2m` proxy quad (`~1.5s/material`) and assign the resulting baked PBR/ORM textures to the target materials, avoiding 3m0s MCP timeouts on 100+ objects.
- **Poly Haven materials**: Strip any procedural/displacement nodes (`TEX_NOISE`, `DISPLACEMENT`) before glTF export, and preserve `Alpha` cutouts with `mat.blend_method = 'CLIP'`.

## 4. Draco `.glb` Export & Binary JSON Audit

```python
import bpy, json, os, struct

bpy.ops.export_scene.gltf(
    filepath=glb_path,
    export_format='GLB',
    export_draco_mesh_compression_enable=True,
    export_draco_mesh_compression_level=6,
    export_image_format='WEBP',
    export_image_quality=85,
    export_cameras=True,
    export_lights=True,
    export_apply=True,
)

with open(glb_path, "rb") as f:
    f.read(12)
    chunk_len, _ = struct.unpack("<II", f.read(8))
    gltf_json = json.loads(f.read(chunk_len).decode("utf-8"))

print("Size MB:", os.path.getsize(glb_path) / (1024 * 1024))
print("Extensions:", gltf_json.get("extensionsUsed", []))
```

## 4. Placement, Forward-Axis & World-AABB Overlap Audit

Run before baking/export to verify every chair/sofa faces its intended target and no furniture or props clip into each other (`> 2 cm`):

```python
import bpy
from mathutils import Vector

def world_bbox(obj):
    pts = [obj.matrix_world @ Vector(c) for c in obj.bound_box]
    return (
        min(p.x for p in pts), max(p.x for p in pts),
        min(p.y for p in pts), max(p.y for p in pts),
        min(p.z for p in pts), max(p.z for p in pts),
    )

def inspect_chair_forward(obj_name):
    obj = bpy.data.objects.get(obj_name)
    if not obj or obj.type != 'MESH':
        return
    vs = obj.data.vertices
    back = [v.co for v in vs if v.co.z > 0.65]
    seat = [v.co for v in vs if 0.35 < v.co.z < 0.55]
    if back and seat:
        bx, by = sum(v.x for v in back)/len(back), sum(v.y for v in back)/len(back)
        sx, sy = sum(v.x for v in seat)/len(seat), sum(v.y for v in seat)/len(seat)
        print(f"{obj_name} local forward ~= ({sx - bx:.3f}, {sy - by:.3f})")

def assert_zero_overlaps(obj_names, exempt_pairs=None, tol=0.02):
    exempt_pairs = exempt_pairs or set()
    bbs = {n: world_bbox(bpy.data.objects[n]) for n in obj_names if n in bpy.data.objects}
    overlaps = []
    keys = list(bbs.keys())
    for i in range(len(keys)):
        for j in range(i + 1, len(keys)):
            a, b = keys[i], keys[j]
            if frozenset((a, b)) in exempt_pairs:
                continue
            ba, bb = bbs[a], bbs[b]
            ox = min(ba[1], bb[1]) - max(ba[0], bb[0])
            oy = min(ba[3], bb[3]) - max(ba[2], bb[2])
            oz = min(ba[5], bb[5]) - max(ba[4], bb[4])
            if ox > tol and oy > tol and oz > tol:
                overlaps.append((a, b, round(ox, 3), round(oy, 3), round(oz, 3)))
    assert not overlaps, f"Unintended world-AABB overlaps (>{tol}m): {overlaps}"
```
