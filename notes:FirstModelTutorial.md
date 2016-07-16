## Tutorial: creating, texturing, and exporting a model

**Note:** This tutorial is not quite right. I seem to have missed a step; if you follow the steps below, it won't work quite right. In particular, for me, the cube and sphere each comes out monochromatic (with a color that seems vaguely related to the colors in its texture -- possibly the average of the 4 corner pixels?)

* I just tried diffing a working egg with a monochromatic egg, and playing around with what I could change to make the monochromatic one have real textures. It turns out that if you delete every instance of the string `"UV coord" ` (_including_ the quotes; as in: run `%s/"UV coord" //g` in vim), that makes the textures work. Not sure why yet. -- Greg

First, look at the basic introduction to Blender (the cgcookie one) to learn
enough to handle simple navigation.

For this tutorial, I'll create the cube-sphere obelisk that I originally put
into our scene as a test.

Two disclaimers. First, some of my Blender terminology is probably painfully
wrong. And second, I don't know what half of these steps actually do, so some
of the more magical-looking ones might not actually be necessary. Ye be warned.

Start a new Blender project.

First, create the objects:

*   Probably there's already a cube in your project, but if not, you can create
    one using Add > Mesh > Cube.
    *   Move it into position, if it's not already. You can do this by either
        clicking and dragging the RGB arrows, or using the Translate tool
        ("G"). I put mine at the origin; I'm not sure if this is important.
*   Create a sphere, using Add > Mesh > UV Sphere.
    *   Move it into position. I placed it on top of the cube and slightly
        overlapping it.

Next, we'll add the textures. You should create a couple image files first, one
of which will serve as the texture for the cube and one of which will serve as
the texture for the sphere.

Adding the texture to the cube:

*   Select the cube (by default you do this by right clicking on it, though you
    may have changed this setting).
*   In the Properties panel, select the "Material" tab by clicking on the
    corresponding icon at the top of the Properties panel.

    I don't feel like creating screenshots to go with this tutorial, so here
    goes:

    *   At least in my Blender, under the Default screen layout, the right side
        of the window is taken up by the Outliner (top, small) and the
        Properties panel (bottom and middle).
    *   Immediately below the interface between them (at the top of the
        Properties panel), there's a row of icons that probably mean nothing
        to you. For me, there are 12 of them (and then to the left of them, the
        little doohickey that lets you change that panel into a different thing
        entirely, like another 3D view -- you probably don't want to mess with
        this one). You may have to widen the Outliner-and-Properties region to
        see them all -- do this by clicking and dragging on the division
        between it and the 3D view/timeline region.
    *   The "Materials" one is the little sphere-looking one near the right --
        if you hover over it, you should get a tooltip that says "Material"
        (among other things).

*   If this tab looks populated (with a sphere in a checkered room, for
    example), then the cube already has a material. I'm not sure if this is
    harmful (since we're about to create one anyway), but just to be safe,
    we're going to remove it: click the little "X" button under the list of
    materials (near the top of the Materials tab).  This should result in most
    of the Properties panel being grey and devoid of UI elements.
*   Now add a new material to the cube by clicking the "+ New" button.
*   Now switch over to the "Texture" tab, which is the icon immediately to the
    right of the "Materials" tab.
    *   If this tab looks completely blank, try scrolling up. Blender seems to
        be not always intelligent about removing scrollbars when they're
        unnecessary.
*   Click the "+ New" button to add a new texture.
*   Right under where that button was, click the "Type" selector (which
    probably defaulted to "Clouds") and choose "Image or Movie".
*   Somewhere farther down (under "Image"), there should be an "Open" button.
    Click it and browse to the image you want to use as the cube texture.
*   Now scroll farther down and under "Mapping", change the Coordinates to
    "UV".
*   Change the screen layout to "UV Editing", using the drop-down at the top of
    the screen (just to the right of the File/Help/etc. menus; _not_ in the
    Properties panel).
*   You should now have the object on the right side of the screen and a sorta
    grid-looking thing on the left.
*   On the right side, make sure the cube is selected, then change from "Object
    Mode" to "Edit Mode" (there's a dropdown at the bottom of the screen, or
    you can hit Tab).
*   Make sure all the faces are selected; you should be able to do this by
    hitting "A" twice.
*   Now on the left side of the screen, at the bottom, click the "Browse Image
    to be linked" selector. (It's an icon that I won't try to describe; just
    hover the mouse over things until you find the one whose mouseover text
    says "Browse Image to be linked".) Select the image you want to use for the
    cube texture.
*   Now go back to the right half of the window. The bar on its left should
    have a dropdown under "UV Mapping"; make sure it's on "Unwrap". If you
    can't find it, you can also hover the mouse over the right half of the
    screen, hit "U", and then select "Unwrap".
*   Finally, go back to the left side of the screen, look at the controls on
    the left, find the "Display" section, and make sure the "Normalized"
    checkbox under "Coordinates" is checked.
    *   Unlike a lot of these instructions, I'm actually pretty sure this one
        is necessary. If you don't do this, then the exported model will just
        be monochromatic, with a color that seems to be the average of the
        four corner pixels (texels?) of the texture image. I think this has to
        do with the model's UV coordinate system not matching up with the
        actual coordinates of the pixels in the image.
    *   Okay, update: I'm not sure this actually helps. I just followed these
        directions myself and I'm still getting monochromatic objects, so I'm
        not sure anymore how I fixed it before. Once I figure it out, I'll
        update the instructions. -- Greg

In theory, the cube should now be textured. Change the screen layout back to
"Default" (top of the window), change back to object mode (bottom of the 3D
view), and change the "viewport shading" (immediately to the right of the
object mode/edit mode control) to "texture". The cube should now be displayed
with the texture you applied to it. If not, then something's gone wrong.

Now do the same thing with the sphere, to give it a texture as well.

Now to export:

*   First, **make sure both objects are selected.** YABEE will only export the
    objects you have selected. An easy way to do this is to hit "A" (probably
    twice) to select all.
*   Now go to File > Export > Panda3D (.egg). Navigate to wherever you want it
    exported, choose a name, and click "Export to Panda3D EGG".
*   If you've done everything correctly, there should now be an .egg file in
    that directory and a subdirectory named "tex", which should contain the two
    images you used as textures. You need to copy both of these into the WaRTS
    "models" directory if you want to use the model. But before you do that...
*   You can preview the exported model by running 'pview' on the egg file.