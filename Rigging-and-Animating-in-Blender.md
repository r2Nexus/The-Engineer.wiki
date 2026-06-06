# Rigging and Animating in Blender

This page primarily covers tricks and tips for making the Blender part of the workflow as smooth as possible.

As such, it will mainly focus on the parts that are relevant to this specific workflow. You will still need to learn the Blender basics on your own. I will link some short guides I watched when learning this, but they might not be the best fit for everyone.

The goal here is not to teach all of Blender. The goal is to get your exported character parts into Blender, organize them, rig them, animate them, and avoid some of the annoying issues I ran into.

## Importing the Assets

Assuming you set up your groups in Krita correctly, this should be a very smooth process.

You should have a folder full of exported `.png` files, where each file represents one part of your character.

Take the following steps:

1. Go to `File`.
2. Select `Import`.
3. Select `Images as Planes`.
4. Find your Krita export folder.
5. Sort the files by date. This should hopefully match your layer/group order in Krita.
6. Select all the parts you want to import.
7. In the right sidebar/import settings:
   * Enable `Offset Planes`.
   * Pick `Z-`.
   * Set `Offset` to around `0.05`.
   * Set `Orientation` to `Align Y+`.

Then import the images.

If you click the "Y" on the rotation reference in top right it should perfecly align your camera and assuming everything went right it should look the same as it does in Krita. If it is bunch of grey rectangles you will need to change viewport settings, ill cover it in the next section.

The reason for using `Offset Planes` is that we will be faking the 2D look by using unshaded Material and Ortographic camera which wont show the depth. A small offset keeps the layers separated for easier rigging and gives you some wiggle room when animating so you dont need to deal with things intersecting as much.

`0.05` felt like a good value for me but you can go slightly higher if you think you need to. It is enough to separate the planes, but not so much that the model becomes awkward to work with.

If the order is wrong, you can manually move the planes, but getting the import order correct saves a lot of time.

## Fixing Object preview
In the top right theres several "circles" and a drop down menu.
Pick Solid (Full circle)
Open the drop down
Lighting: Flat
Color: Texture
Outline: White (Purely optional but makes it easier to see when animating)

## Fixing Materials
I made a script that should streamline this part quite a bit. Paste the following in the "Scipt tab" and run it
```py
bl_info = {
    "name": "StS2 Tool Kit",
    "author": "lovecMC",
    "version": (1, 0, 4),
    "blender": (3, 6, 0),
    "location": "View3D > Sidebar > StS2",
    "description": "Simple tools for 2D puppet materials and image reloading.",
    "category": "Material",
}

import bpy


class STS2ToolKitSettings(bpy.types.PropertyGroup):
    alpha_threshold: bpy.props.FloatProperty(
        name="Alpha Threshold",
        description="Lower keeps softer edges. Higher makes cleaner but sharper cutouts.",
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

    make_unlit: bpy.props.BoolProperty(
        name="Make Materials Unlit",
        description="Rebuild image materials as simple unlit materials",
        default=False,
    )


def get_materials(context, selected_only):
    found = set()
    objects = context.selected_objects if selected_only else bpy.data.objects

    for obj in objects:
        data = getattr(obj, "data", None)
        materials = getattr(data, "materials", None)

        if not materials:
            continue

        for material in materials:
            if material and material.as_pointer() not in found:
                found.add(material.as_pointer())
                yield material


def find_image_texture(material):
    if not material.use_nodes or not material.node_tree:
        return None

    for node in material.node_tree.nodes:
        if node.type == "TEX_IMAGE" and node.image:
            return node

    return None


def apply_basic_material_settings(material, settings):
    image_nodes_changed = 0

    # Alpha Clip usually exports to Godot as masked / alpha scissor transparency.
    if hasattr(material, "blend_method"):
        material.blend_method = "CLIP"

    if hasattr(material, "alpha_threshold"):
        material.alpha_threshold = settings.alpha_threshold

    # 2D puppet parts usually need to be visible from both sides.
    if hasattr(material, "use_backface_culling"):
        material.use_backface_culling = False

    if hasattr(material, "show_transparent_back"):
        material.show_transparent_back = False

    # Keep the current shader setup. Only change image filtering.
    if material.use_nodes and material.node_tree:
        for node in material.node_tree.nodes:
            if node.type == "TEX_IMAGE" and hasattr(node, "interpolation"):
                node.interpolation = settings.texture_filtering
                image_nodes_changed += 1

    return image_nodes_changed


def make_material_unlit(material, settings):
    old_image_node = find_image_texture(material)

    if old_image_node is None:
        return False

    image = old_image_node.image

    material.use_nodes = True
    material.blend_method = "CLIP"
    material.alpha_threshold = settings.alpha_threshold

    if hasattr(material, "use_backface_culling"):
        material.use_backface_culling = False

    if hasattr(material, "show_transparent_back"):
        material.show_transparent_back = False

    nodes = material.node_tree.nodes
    links = material.node_tree.links
    nodes.clear()

    image_node = nodes.new("ShaderNodeTexImage")
    image_node.location = (-400, 0)
    image_node.image = image
    image_node.interpolation = settings.texture_filtering

    transparent_node = nodes.new("ShaderNodeBsdfTransparent")
    transparent_node.location = (-150, 100)

    unlit_node = nodes.new("ShaderNodeBackground")
    unlit_node.location = (-150, -100)
    unlit_node.inputs["Strength"].default_value = 1.0

    mix_node = nodes.new("ShaderNodeMixShader")
    mix_node.location = (100, 0)

    output_node = nodes.new("ShaderNodeOutputMaterial")
    output_node.location = (350, 0)

    links.new(image_node.outputs["Alpha"], mix_node.inputs["Fac"])
    links.new(transparent_node.outputs["BSDF"], mix_node.inputs[1])
    links.new(image_node.outputs["Color"], unlit_node.inputs["Color"])
    links.new(unlit_node.outputs["Background"], mix_node.inputs[2])
    links.new(mix_node.outputs["Shader"], output_node.inputs["Surface"])

    return True


def apply_material_settings(context, settings):
    changed = 0
    skipped = 0

    for material in get_materials(context, settings.selected_only):
        if settings.make_unlit:
            if make_material_unlit(material, settings):
                changed += 1
            else:
                skipped += 1
        else:
            apply_basic_material_settings(material, settings)
            changed += 1

    return changed, skipped


def reload_images(context):
    reloaded = 0
    skipped = 0

    for image in bpy.data.images:
        is_external_file = (
            image.source == "FILE"
            and image.filepath
            and image.packed_file is None
        )

        if not is_external_file:
            skipped += 1
            continue

        # Do not overwrite unsaved image edits made inside Blender.
        if image.is_dirty:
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
    bl_idname = "sts2.apply_material_settings"
    bl_label = "Apply Material Settings"
    bl_description = "Apply alpha clip, texture filtering, and optionally make materials unlit"
    bl_options = {"REGISTER", "UNDO"}

    def execute(self, context):
        settings = context.scene.sts2_tool_kit
        changed, skipped = apply_material_settings(context, settings)

        if changed == 0:
            self.report({"WARNING"}, "No materials found.")
            return {"CANCELLED"}

        if settings.make_unlit:
            self.report(
                {"INFO"},
                f"Updated {changed} unlit material(s). Skipped {skipped}.",
            )
        else:
            self.report(
                {"INFO"},
                f"Updated {changed} material(s).",
            )

        return {"FINISHED"}


class STS2_OT_reload_images(bpy.types.Operator):
    bl_idname = "sts2.reload_images"
    bl_label = "Reload Images"
    bl_description = "Reload images and apply the current material settings"
    bl_options = {"REGISTER", "UNDO"}

    def execute(self, context):
        settings = context.scene.sts2_tool_kit

        reloaded, image_skipped = reload_images(context)
        changed, material_skipped = apply_material_settings(context, settings)

        self.report(
            {"INFO"},
            f"Reloaded {reloaded} image(s). Updated {changed} material(s).",
        )

        return {"FINISHED"}


class STS2_PT_tool_kit(bpy.types.Panel):
    bl_label = "StS2 Tool Kit"
    bl_idname = "STS2_PT_tool_kit"
    bl_space_type = "VIEW_3D"
    bl_region_type = "UI"
    bl_category = "StS2"

    def draw(self, context):
        layout = self.layout
        settings = context.scene.sts2_tool_kit

        layout.prop(settings, "alpha_threshold")
        layout.prop(settings, "texture_filtering")
        layout.prop(settings, "selected_only")
        layout.prop(settings, "make_unlit")

        layout.separator()

        layout.operator("sts2.apply_material_settings", icon="MATERIAL")
        layout.operator("sts2.reload_images", icon="FILE_REFRESH")


classes = (
    STS2ToolKitSettings,
    STS2_OT_apply_material_settings,
    STS2_OT_reload_images,
    STS2_PT_tool_kit,
)


def register():
    for cls in classes:
        bpy.utils.register_class(cls)

    bpy.types.Scene.sts2_tool_kit = bpy.props.PointerProperty(
        type=STS2ToolKitSettings,
    )


def unregister():
    del bpy.types.Scene.sts2_tool_kit

    for cls in reversed(classes):
        bpy.utils.unregister_class(cls)


if __name__ == "__main__":
    register()
```

This should add a little StS2 menu on the right side of your viewport.
What the options do:
Alpha Treshhold: Cuts transparent parts below this %
Texture Filtering: The mode used for the textures
Selected Objects only: Will only affect selected objects
Make Unlit: Replaces the material with one that is perfectly lit.

Apply Material Settints: Applies the settings
Reload textures: Reloads the textures used