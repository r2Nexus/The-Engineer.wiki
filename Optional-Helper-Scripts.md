# Optional Helper Scripts

This page contains optional helper scripts/tools that make the Blender part of the workflow less annoying.

None of this is strictly required. You can set up the materials and reload textures manually if you want to. The helper script just adds a small panel inside Blender so you do not need to keep re-running random script snippets every time you open the file.

## StS2 Tool Kit

The `StS2 Tool Kit` is a small Blender add-on that adds a panel to the right side of the 3D viewport.

It can:

* Apply recommended material settings for 2D puppet-style image planes.
* Make materials unlit.
* Change texture filtering.
* Reload external images after you update/export them again from Krita.
* Optionally only affect selected objects.

This is mainly meant for the Krita → Blender → Godot workflow described in this guide.

## How to Install

The script is provided as plain source code so you can inspect it before using it.

1. Copy the script below.
2. Save it as `sts2_tool_kit.py`.
3. Open Blender.
4. Go to `Edit`.
5. Open `Preferences`.
6. Go to `Add-ons`.
7. Click `Install...`.
8. Select `sts2_tool_kit.py`.
9. Enable the add-on.
10. In the 3D viewport, press `N` to open the right sidebar.
11. Open the `StS2` tab.

You should now see a panel called `StS2 Tool Kit`.

## What the Options Do

### Alpha Threshold

Controls how much transparency gets cut off.

Lower values keep softer edges. Higher values make cleaner but sharper cutouts.

For this workflow, values around `0.45` worked reasonably well for me, but you may need to adjust it depending on your art.

### Texture Filtering

Controls how Blender displays image textures.

Options:

* `Linear` - smooth texture filtering
* `Closest` - pixelated texture filtering
* `Cubic` - smoother texture filtering
* `Smart` - lets Blender decide automatically

For most painted character art, `Linear` is probably fine.

### Selected Objects Only

If enabled, the tool only changes materials used by selected objects.

If disabled, the tool searches through all objects in the file and changes any materials it can find.

This is useful if you only want to test settings on a few parts before applying them everywhere.

### Make Materials Unlit

Rebuilds the image materials as simple unlit materials.

This is useful because the final character should look like flat 2D art, not like a shaded 3D model.

If this is disabled, the tool keeps the current material node setup and only changes the basic transparency/filtering settings.

## Buttons

### Apply Material Settings

Applies the current material settings.

Use this after importing your image planes, or after changing options like `Alpha Threshold`, `Texture Filtering`, or `Make Materials Unlit`.

### Reload Images

Reloads external image files and then reapplies the current material settings.

This is useful when you update/export your character parts from Krita and want Blender to refresh them without manually reloading every texture.

## Script

<details>
<summary>Click to expand the script</summary>

```py

bl_info = {
    "name": "StS2 Tool Kit",
    "author": "lovecMC",
    "version": (1, 0, 7),
    "blender": (5, 2, 0),
    "location": "View3D > Sidebar > StS2",
    "description": "Simple tools for 2D puppet materials and image reloading.",
    "category": "Material",
}

import bpy


class STS2ToolKitSettings(bpy.types.PropertyGroup):
    alpha_threshold: bpy.props.FloatProperty(
        name="Alpha Threshold",
        description="Alpha cutoff for transparent puppet parts",
        default=0.45,
        min=0.0,
        max=1.0,
    )

    texture_filtering: bpy.props.EnumProperty(
        name="Texture Filtering",
        description="How Blender displays image textures",
        items=[
            ("Linear", "Linear", "Smooth texture filtering"),
            ("Closest", "Closest", "Pixelated texture filtering"),
            ("Cubic", "Cubic", "Smoother texture filtering"),
            ("Smart", "Smart", "Blender decides automatically"),
        ],
        default="Linear",
    )

    selected_only: bpy.props.BoolProperty(
        name="Selected Objects Only",
        description="Only edit materials used by selected objects",
        default=False,
    )


def get_materials(context, selected_only):
    found = set()
    objects = context.selected_objects if selected_only else bpy.data.objects

    for obj in objects:
        for slot in obj.material_slots:
            material = slot.material

            if material and material.as_pointer() not in found:
                found.add(material.as_pointer())
                yield material


def find_image_texture(material):
    if not material.node_tree:
        return None

    return next(
        (
            node for node in material.node_tree.nodes
            if node.type == 'TEX_IMAGE' and node.image
        ),
        None,
    )


def rebuild_material(material, settings):
    old_image_node = find_image_texture(material)

    if old_image_node is None:
        return False

    image = old_image_node.image
    extension = old_image_node.extension

    # Preserve explicitly assigned UV maps.
    uv_map = None
    vector_input = old_image_node.inputs['Vector']

    if vector_input.is_linked:
        uv_node = vector_input.links[0].from_node

        if uv_node.type == 'UVMAP':
            uv_map = uv_node.uv_map

    material.surface_render_method = 'DITHERED'
    material.use_backface_culling = False

    nodes = material.node_tree.nodes
    links = material.node_tree.links

    nodes.clear()

    # Image texture
    image_node = nodes.new('ShaderNodeTexImage')
    image_node.location = (-850, 100)
    image_node.image = image
    image_node.extension = extension
    image_node.interpolation = settings.texture_filtering

    if uv_map is not None:
        uv_node = nodes.new('ShaderNodeUVMap')
        uv_node.uv_map = uv_map
        uv_node.location = (-1100, 100)

        links.new(
            uv_node.outputs['UV'],
            image_node.inputs['Vector'],
        )

    # Emission shader
    emission_node = nodes.new('ShaderNodeEmission')
    emission_node.location = (-550, 100)
    emission_node.inputs['Strength'].default_value = 1.0

    links.new(
        image_node.outputs['Color'],
        emission_node.inputs['Color'],
    )

    # Light Path for glTF unlit material detection
    light_path_node = nodes.new('ShaderNodeLightPath')
    light_path_node.location = (-850, 450)

    camera_mix = nodes.new('ShaderNodeMixShader')
    camera_mix.location = (-300, 100)
    camera_mix.label = 'StS2 Unlit'

    links.new(
        light_path_node.outputs['Is Camera Ray'],
        camera_mix.inputs[0],
    )

    links.new(
        emission_node.outputs['Emission'],
        camera_mix.inputs[2],
    )

    # Alpha cutoff: alpha < threshold
    cutoff_node = nodes.new('ShaderNodeMath')
    cutoff_node.operation = 'LESS_THAN'
    cutoff_node.label = 'StS2 Alpha Cutoff'
    cutoff_node.location = (-550, -300)
    cutoff_node.inputs[1].default_value = settings.alpha_threshold

    links.new(
        image_node.outputs['Alpha'],
        cutoff_node.inputs[0],
    )

    # Invert cutoff: 1 - (alpha < threshold)
    invert_node = nodes.new('ShaderNodeMath')
    invert_node.operation = 'SUBTRACT'
    invert_node.label = 'StS2 Alpha Invert'
    invert_node.location = (-300, -300)
    invert_node.inputs[0].default_value = 1.0

    links.new(
        cutoff_node.outputs[0],
        invert_node.inputs[1],
    )

    # Transparent shader
    transparent_node = nodes.new('ShaderNodeBsdfTransparent')
    transparent_node.location = (-300, 350)

    # Combine unlit color and transparency
    alpha_mix = nodes.new('ShaderNodeMixShader')
    alpha_mix.location = (0, 100)
    alpha_mix.label = 'StS2 Transparency'

    links.new(
        invert_node.outputs[0],
        alpha_mix.inputs[0],
    )

    links.new(
        transparent_node.outputs['BSDF'],
        alpha_mix.inputs[1],
    )

    links.new(
        camera_mix.outputs['Shader'],
        alpha_mix.inputs[2],
    )

    # Material output
    output_node = nodes.new('ShaderNodeOutputMaterial')
    output_node.location = (250, 100)
    output_node.is_active_output = True

    links.new(
        alpha_mix.outputs['Shader'],
        output_node.inputs['Surface'],
    )

    return True


def apply_material_settings(context, settings):
    changed = 0
    skipped = 0

    materials = list(
        get_materials(context, settings.selected_only)
    )

    for material in materials:
        print(f"StS2: Rebuilding {material.name}", flush=True)

        if rebuild_material(material, settings):
            changed += 1
        else:
            skipped += 1

        print(f"StS2: Finished {material.name}", flush=True)

    return changed, skipped


def reload_images(context):
    reloaded = 0
    skipped = 0

    for image in bpy.data.images:
        if (
            image.source != 'FILE'
            or not image.filepath
            or image.packed_file is not None
            or image.is_dirty
        ):
            skipped += 1
            continue

        try:
            image.reload()
            reloaded += 1
        except RuntimeError:
            skipped += 1

    if context.screen:
        for area in context.screen.areas:
            area.tag_redraw()

    return reloaded, skipped


class STS2_OT_apply_material_settings(bpy.types.Operator):
    bl_idname = 'sts2.apply_material_settings'
    bl_label = 'Apply Material Settings'
    bl_description = (
        'Rebuild textured materials with glTF-compatible '
        'unlit shading and alpha clipping'
    )
    bl_options = {'REGISTER', 'UNDO'}

    def execute(self, context):
        settings = context.scene.sts2_tool_kit

        changed, skipped = apply_material_settings(
            context,
            settings,
        )

        self.report(
            {'INFO'} if changed else {'WARNING'},
            f'Updated {changed} material(s). Skipped {skipped}.',
        )

        return {'FINISHED'} if changed else {'CANCELLED'}


class STS2_OT_reload_images(bpy.types.Operator):
    bl_idname = 'sts2.reload_images'
    bl_label = 'Reload Images'
    bl_description = 'Reload images and rebuild materials'
    bl_options = {'REGISTER', 'UNDO'}

    def execute(self, context):
        settings = context.scene.sts2_tool_kit

        reloaded, image_skipped = reload_images(context)

        changed, material_skipped = apply_material_settings(
            context,
            settings,
        )

        self.report(
            {'INFO'},
            f'Reloaded {reloaded} image(s), skipped {image_skipped}. '
            f'Updated {changed} material(s), skipped {material_skipped}.',
        )

        return {'FINISHED'}


class STS2_PT_tool_kit(bpy.types.Panel):
    bl_label = 'StS2 Tool Kit'
    bl_idname = 'STS2_PT_tool_kit'
    bl_space_type = 'VIEW_3D'
    bl_region_type = 'UI'
    bl_category = 'StS2'

    def draw(self, context):
        layout = self.layout
        settings = context.scene.sts2_tool_kit

        layout.prop(settings, 'alpha_threshold')
        layout.prop(settings, 'texture_filtering')
        layout.prop(settings, 'selected_only')

        layout.separator()

        layout.operator(
            'sts2.apply_material_settings',
            icon='MATERIAL',
        )

        layout.operator(
            'sts2.reload_images',
            icon='FILE_REFRESH',
        )


classes = (
    STS2ToolKitSettings,
    STS2_OT_apply_material_settings,
    STS2_OT_reload_images,
    STS2_PT_tool_kit,
)


def register():
    # Allow repeated execution from Blender's Text Editor.
    if hasattr(bpy.types.Scene, 'sts2_tool_kit'):
        del bpy.types.Scene.sts2_tool_kit

    for cls in reversed(classes):
        old_class = getattr(bpy.types, cls.__name__, None)

        if old_class is not None:
            bpy.utils.unregister_class(old_class)

    for cls in classes:
        bpy.utils.register_class(cls)

    bpy.types.Scene.sts2_tool_kit = bpy.props.PointerProperty(
        type=STS2ToolKitSettings,
    )


def unregister():
    if hasattr(bpy.types.Scene, 'sts2_tool_kit'):
        del bpy.types.Scene.sts2_tool_kit

    for cls in reversed(classes):
        bpy.utils.unregister_class(cls)


if __name__ == '__main__':
    register()
```

</details>