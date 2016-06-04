## Introduction

For actually creating models, you need some sort of modeling software. Examples include 3d Studio Max, Blender, and Maya. For now, I'm trying Blender.

You need to export them into Panda3D's special "egg" file format. Blender can't do this by default, but there's an addon (YABEE) which makes it able. See:
* https://www.panda3d.org/manual/index.php/Model_Export
* https://www.panda3d.org/manual/index.php/Converting_from_Blender

## Setup (Blender)

* Install Blender
* Download YABEE from https://github.com/09th/YABEE (just download the whole thing as a .zip)
* Run Blender:
  * Go to File > User Preferences (Ctrl+Alt+U)
  * Select the Addons tab
  * Click "Install from File" (at the bottom)
  * Navigate to the YABEE zip file and double-click it
  * There should now be an "Import-Export: Panda3d EGG format" addon listed in the Addons tab.
    * If you can't find it because it's buried in a zillion other addons, click "User" on the left side under "Categories".
  * On the right side of the row for that addon, there should be 3 little icons, one of which is a checkbox. Check the box to actually activate the addon.
  * Finally, click "Save User Settings" at the bottom of the window so you don't have to re-check this box every time you restart Blender.

You should now be able to export models from Blender using File > Export > Panda3d (.egg)

## Blender Resources

* A very basic introduction that I found helpful: https://cgcookie.com/course/blender-basics/