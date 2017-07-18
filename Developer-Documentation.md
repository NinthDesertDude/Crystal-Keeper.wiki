## Overview
This section will be completed later.

## Changelog
There are no official releases yet.

## Features to Add
- Support printing.
- Be able to associate .mdat files with the program and open them via command line / dbl-clicking.
- Swapping the DlgImgDisplay with the pan and zoom version from ImageDraw thing.
- Include design decisions and how to add content to developer wiki. Create user documentation.
- Provide rich-text functionality to textboxes.
- Consider export functionality for exporting a collection.

## Features to Consider
- Consider adding tools to analyze all data.
- Consider implementing embedded web browsing.
- Implement caching pages for embedded pages (the database option "Store internet data for offline access").
- Option to encrypt the file and decrypt it using a password. The encrypted contents will be prefixed with a legible version number and bool indicating it's encrypted.
- Consider undo and redo support.

## Improvements to Make
- Merge the mineral names from mindat's A-Z listing to get common names. Other mineral information will be left blank.
- Create field types for the mineral groupings and localities.
- Make mineral property lists display mineral names, but input the associated property instead of searching for that property directly (searching mineral formulas is not fun).
- Be able to delete templates.
- Implement auto-adding minerals to groups. The property is already added to groups automatically when created, but verify that it's saved and loaded as well.
- Add tooltips for everything. This means having a public method for the display gui to set the tooltip.
- Ensure image sizes are set to a standard amount. Currently, taller-than-wide images are made larger by animated images. Thumbnails are handled fine.
- Right-click context menu for template fields that includes rename, delete, add new.
- Right-click context menu for images to have image size and animation speed set.
- Create a registry entry so you can have open recent... files (up to 10).
- Add the ability to view entries by image in the collections, groupings, and then treeview.
- Implement displaying X extra images, and whether they are displayed right, under, left, or above the current image. If left, make left-aligned, etc.
- When the right column is disabled, have it completely disabled. That is, the ability to move things to/from the right column should be wholly impossible and the right arrow should be disabled.
- Unretrieved data is currently ignored silently, but maybe displaying a little icon to indicate a broken link would work better. An icon for empty / new images would be nice to display.
- Filter by should default to the first data type found. If clicking on a collection, group, or entry and the previous data type exists in this list too, then keep it. Otherwise, clear and default to the first data type found. Possibly keep track of the chosen filter for each collection and group.
- Right-click context menu for treeview items to rename, delete, duplicate, etc.
- Support the option to embed image data.
- Have mute and loop options for the movie media.
- Add all mineral preferences. Autosaving every X minutes and keeping up to Y auto saves, as well as giving the entry name mineral name suggestions.

## Code Refactoring
- Move all English text into globalization strings to localize in other languages.
- Verify all naming patterns between files is maintained, e.g. "project" not "proj", "gui" not "_gui". Spacing should be consistent and comments should be meaningful / relevant.
- Hover mouse over every function and make sure that all exceptions are handled with correct verbage for each one. Log all exceptions in full. Visit existing exceptions to ensure they are logged correctly.
- Add methods to the project to set the data for a given dataitem of the proper type.
- Move all lambda code into applicable function calls.
- Include lazy loading, perhaps by adding functions to start/stop drawing.
- Abstract the data formats for each field into its own struct so you can get/set the values and the data type to be stored in the project. Include a .Empty() method.
- Have error handling whenever casting from GetData(""). Use Console.Log for it.