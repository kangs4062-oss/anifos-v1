Auto-skinning & Retargeter — Blender pipeline (overview)
=======================================================

Goal:
- Automatically rig/skin an uploaded animal mesh and retarget animations from a source rig.

Options:
1) Use Blender + Rigify + Auto-Rig Pro (paid) — easiest for high quality.
2) Use open-source approach (Rigify + custom scripts) — free, more setup.

Basic steps (Blender Python script outline):
- Import mesh (obj, glb)
- Add Armature and position bones using key landmarks (head, spine, hips, legs)
- Use automatic weight painting (bpy.ops.object.vertex_group_assign/weight_paint)
- Optionally use Blender's 'Rigify' to generate a procedurally controllable rig.
- Export as GLB/FBX.

Example command (run inside Blender):
blender --background --python auto_rig.py -- input_model.glb output_rigged.glb

Limitations & notes:
- Automatic rigging may require manual cleanup for complex topology.
- For large scale, build a small human-in-the-loop tool to fix 10-20% failed cases.

