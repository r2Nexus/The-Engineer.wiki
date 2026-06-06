# Rigging and Animating in Blender

This page primarily covers tricks and tips for making the Blender part of the workflow as smooth as possible.

It mainly focuses on the parts that are relevant to this specific workflow. You will still need to learn the Blender basics on your own. I will link some short guides I watched when learning this, but they might not be the best fit for everyone.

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

If you click the `Y` on the rotation gizmo in the top-right corner, it should align the view nicely. Assuming everything went right, the model should look similar to how it looked in Krita.

If you only see a bunch of grey rectangles, you probably need to change the viewport display settings. That is covered in the next section.

The reason for using `Offset Planes` is that we are faking the 2D look by using unlit materials and an orthographic camera, which will not show depth in the final render. A small offset keeps the layers separated for easier rigging and gives you some wiggle room when animating, so you do not need to deal with parts intersecting as much.

`0.05` felt like a good value for me, but you can go slightly higher if needed. It is enough to separate the planes, but not so much that the model becomes awkward to work with.

If the order is wrong, you can manually move the planes later, but getting the import order correct saves a lot of time.

## Fixing Object Preview

By default, Blender may display the image planes as grey rectangles or make them hard to see clearly.

In the top-right corner of the viewport, there are several viewport shading icons. Pick `Solid` mode, which is the full circle icon.

Then open the dropdown next to it and use these settings:

* `Lighting`: `Flat`
* `Color`: `Texture`
* `Outline`: `White`

The white outline is optional, but I found it useful because it makes the individual planes easier to see while rigging and animating.

## Fixing Materials

The imported materials usually need some cleanup before they behave nicely for this workflow.

I made a small Blender helper script called `StS2 Tool Kit` to make this less annoying. It adds a small `StS2` tab to the right side of the viewport.

The tool can:

* apply the recommended alpha/material settings,
* make image materials unlit,
* change texture filtering,
* reload textures after you update the exported images.

You can find the script here:

[Optional Helper Scripts](Optional-Helper-Scripts#sts2-tool-kit)

Enable the `Make Unlit` option and apply the settings. If you switch to rendered preview mode, the colors may look a bit washed out. This is because Blender’s default color management is set up for more realistic rendering. For this workflow, it is mostly just a Blender preview issue, and the result should look correct once exported to Godot.

## Rigging

Rigging is relatively simple process but it can be a bit tedious. Ill roughly guide you through it but id still heavily recommend watching a guide, such as this one https://www.youtube.com/watch?v=DDeB4tDVCGY

### Placing Bones

Innitially id recomend just placing your bones when looking from your Y axis and getting them positioned "close enough". It doesnt need to be perfect, you just want your joints be in places that make sense.

Your weapon or another object bone shouldnt be paranted to anything. You can later "attach" it to your hand through bone constraints. Its not mandatory but it will make your life nicer when you decide you want your character to drop their weapon whenm they die. You can fix it retroactively with a slightly hacky aproach but it kinda sucks.

### Adjusting

Now you want to adjust the bones to roughlu align with the joints along the Y axes. It doesnt need to be perfect, once again it just has to be close enough. It will most likely look slightly jank and your character will have scoliosis but it doesnt really matter.

You can also make any other adjustments now, this will be acting as your "base" pose that your animations will start from. It will be roughly tour characters idle pose.

### Inverse Kinematics

This is technically optional but it will make your life much nicer when animating. What it does is that it lets you just pose one bone and automatically resolves the remaining ones. I strongly recommend setting iy up for arms and legs as well as any other hard to animate parts such as tails or tentacles.

Once again theres a plenty of guides for this online but if you are comfortable "just sending it" id recommend watching this one www.youtube.com/watch?v=Pt3-mHBCoQk