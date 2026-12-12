Converts normal images into WoW-ready .tga files for the PlayerFramePics addon and keeps Pictures.lua up to date automatically.

SETUP
1. Put this folder (or just these files) next to the PlayerFramePics
   addon folder, e.g.  ...\Interface\AddOns\
2. Double-click PFPConverter.bat
   (If it can't find the addon, click Browse and pick the PlayerFramePics folder.)

USE
- Click "Add images..." or drag image files onto the window.
- Pick the size (128 is a good default) and the shape:
    Fill    crops the image to a square
    Fit     keeps the whole image, adds transparent padding
    Stretch squashes the image to a square
- Each image is saved as a .tga in PlayerFramePics\Pictures and
  PlayerFramePics\Pictures.lua is rewritten with the full list.
- "Remove selected" deletes a picture and updates the list.
- "Re-sync list" rebuilds Pictures.lua from whatever is in the Pictures folder
  (handy if you copied .tga or .blp files in by hand).
- In game, type /reload and then /pfp.

Supported inputs: PNG, JPG, BMP, GIF, TIFF.
File names are cleaned up to letters, numbers, _ and -.
