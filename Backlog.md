This page catalogues the items that need to be implemented in the BoneJ2 project

## Project
* Add to Readme.md
* Complete GitHub [community steps](https://github.com/bonej-org/BoneJ2/community)

## Enhancements
* Credits to authors of Skeletonize / AnalyzeSkeleton / Thickness in the wrappers? BoneJ not responsible, just wrapping in ImageJ2
* Implement dynamic setup dialogs by extending `DynamicCommand`?
* Change `uiService.showDialog` to `statusService.showStatus` in case of warnings? Latter doesn't interrupt the plugin, but can that behaviour be relied on?
* When messages for [contingency checks](http://javadoc.imagej.net/ImageJ/net/imagej/ops/Contingent.html) become possible, add explanations to Ops why matchings fail
* List in POM description, which plugins BoneJ2 populates to the ImageJ menus.
* Take in `ImgPlus / Dataset`, split to 3D and then convert to `ImagePlus` (solves input resolving issues without legacy UI)
* Add unit tests for LocalThickness from legacy BoneJ to sc.fiji.LocalThickness_

## Fixes
* `@Parameter ImagePlus` doesn't work without the legacy UI (because autoconversion / legacy input harvester is not activated..?)
* Investigate persistence issues (parameters stop remembering their changed values)

## New features
* `MetadataViewer` tool for SCIFIO formats such as Kontron IMG (or wait ImageJ2/Fiji to implement support)
* Add goodness of fit measure to evaluate results from `SolveQuadricEq`
* An additional step to filter outlier points before calling `SolveQuadricEq`

## Refactoring
* Add URL as a `@Parameter` in the `Help` plugin. Remove the static `openHelpPage` method.
* Throw exceptions in a consistent manner