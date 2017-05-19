This page catalogues the items that need to be implemented in the BoneJ2 project

## Enhancements
* Credits to authors of Skeletonize / AnalyzeSkeleton / Thickness in the wrappers? BoneJ not responsible, just wrapping in ImageJ2
* Implement dynamic setup dialogs by extending `DynamicCommand`?
* Change `uiService.showDialog` to `statusService.showStatus` in case of warnings? Latter doesn't interrupt the plugin, but can that behaviour be relied on?

## Fixes
* `@Parameter ImagePlus` don't work without the legacy UI (because autoconversion / legacy input harvester is not activated..?). 

## New features
* `MetadataViewer` tool for SCIFIO formats such as Kontron IMG (or wait ImageJ2/Fiji to implement support)
* Tools to control the shared BoneJ result table, e.g. _BoneJ>Results>Clear_

## Refactoring
* Add URL as a `@Parameter` in the `Help` plugin. Remove the static `openHelpPage` method.