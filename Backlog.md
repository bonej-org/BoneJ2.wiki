This page catalogues ideas for future enhancements and fixes to BoneJ code. The idea is that the team creates issues and project notes from these, after they've decided which go to the next release. Some items are here, because they're waiting for technology to mature, e.g. SciView. Some items also need discussion before we decide to work on them.

## Project
* Complete GitHub [recommended community standards](https://github.com/bonej-org/BoneJ2/community)
  + PR template could be useful, but do we really need a code of conduct?

## General enhancements
* Credit the authors of Skeletonize / AnalyzeSkeleton / Thickness in the wrappers. We should make clear that we're calling other peoples' code, even if we provide support on the forum.
* Implement dynamic setup dialogs by extending `DynamicCommand`
  - Having callBacks, verifiers and persistent @Parameters makes this difficult. You can use `AbstractModule.initialize()` to setup your saved values correctly, when they depend on each other. However this creates problems when your plug-in gets called through `CommandService.run`, i.e. inputs are ignored / overridden. See this [forum post](https://forum.image.sc/t/callbacks-and-parameter-persistence/5486) for more details.
* Change `uiService.showDialog` to `statusService.showStatus` in case of warnings
  - Pros: `showStatus `doesn't interrupt plug-in
  - Cons: user might miss the warning  
* When messages for [contingency checks](http://javadoc.imagej.net/ImageJ/net/imagej/ops/Contingent.html) become possible, add explanations to Ops why matchings fail
* Add unit tests to `sc.fiji.LocalThickness_` from legacy BoneJ
* Remove remaining dependencies to ImageJ3D from the Legacy module
* Fix `ImageCheck.checkEnvironment()` in Legacy. Only check for ImageJ3D where necessary
* Add BoneJ1 style usage reporting to wrapper plug-ins

## Gerenal Fixes
* `@Parameter ImagePlus` doesn't work without the legacy UI (because autoconversion / legacy input harvester is not activated..?)
* Investigate persistence issues (parameters stop remembering their changed values)

## New features
* `MetadataViewer` tool for SCIFIO formats such as Kontron IMG (or wait ImageJ2/Fiji to implement support)
  - Metadata harvested by SCIFIO is not shown in the image info dialog (the `i` key)
* Anisotropy for 2D images
  - Either anisotropy wrapper should accept both 2D / 3D and choose appropriate ops, or we create a separate 2D wrapper
* Use SciView for rendering like ImageJ3DViewer is used in BoneJ1
  - We should wait for SciView to further integrate with Fiji for two reasons:
    1. No need to worry about supplying native libraries from BoneJ update site (which might break peoples' ImageJ)
    2. No need to worry about people having JRE with JavaFX libraries. In the future either Fiji will ship with JavaFX, or SciView will drop JavaFX.
  - SciView will (very likely) become the go-to renderer for Fiji

## Anisotropy wrapper
  * A boolean parameter to filter outlier points before calling `Quadric` op

## Fractal dimension wrapper

## [Quadric op](https://github.com/imagej/imagej-ops/pull/570)
  * Add goodness of fit output

## SCIFIO
  * The [pQCT file reader](https://github.com/scifio/scifio/blob/master/src/main/java/io/scif/formats/StratecPQCTFormat.java) needs to support the additional metadata in the `.typ` files
    - See [`ExportHeader`](https://github.com/fiji/pQCT/blob/master/src/main/java/sc/fiji/pQCT/ExportHeader.java) and [`CTHeaderReader`](https://github.com/fiji/pQCT/blob/master/src/main/java/sc/fiji/pQCT/CTHeaderReader.java) in `sc.fiji.pQCT_`