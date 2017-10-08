## Overview
This section will be completed later.

## Changelog
There are no official releases yet.

## Roadmap
- Include design decisions and how to add content to developer wiki. Create user documentation.
- Option to encrypt the file and decrypt it using a password. The encrypted contents will be prefixed with a legible version number and bool indicating it's encrypted.
- Consider export functionality for exporting a collection.
- Right-click context menu for template fields that includes rename, delete, add new.
- Right-click context menu for images to have image size and animation speed set.
- Right-click context menu for treeview items to rename, delete, duplicate, etc.
- Have mute and loop options for the movie media.

## Code Refactoring
- Verify all naming patterns between files is maintained, e.g. "project" not "proj", "gui" not "_gui". Spacing should be consistent and comments should be meaningful / relevant.
- Hover mouse over every function and make sure that all exceptions are handled with correct verbage for each one. Log all exceptions in full. Visit existing exceptions to ensure they are logged correctly.
- Add methods to the project to set the data for a given dataitem of the proper type.
- Move all lambda code into applicable function calls.
- Include lazy loading, perhaps by adding functions to start/stop drawing.
- Abstract the data formats for each field into its own struct so you can get/set the values and the data type to be stored in the project. Include a .Empty() method.
- Have error handling whenever casting from GetData(""). Use Console.Log for it.