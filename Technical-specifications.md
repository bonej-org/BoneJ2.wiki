This is the main page of the technical specification for BoneJ2 - a collection of plugins for [Fiji](http://imagej.net/Fiji)/[ImageJ2](http://imagej.net/ImageJ2). Most of the project's code reimplement functionality from [BoneJ1](https://github.com/bonej-org/bonej). However the code has been heavily refactored to improve quality among other things. A lot of it has been moved away from the BoneJ packages to other components such as [`net.imagej.ops`](https://github.com/imagej/imagej-ops/tree/master/src/main/java/net/imagej/ops) and [`org.scijava`](https://github.com/scijava/scijava-common).

## Plug-ins in BoneJ2
This list details the status of the legacy plug-ins in the new BoneJ2. Compare with list at [bonej.org](http://bonej.org). Missing entries have not been implemented yet. Entries link to individual technical documentation.

[**Analyse skeleton**](https://github.com/bonej-org/BoneJ2/wiki/Analyse-skeleton-wrapper)

[**Anisotropy**](https://github.com/bonej-org/BoneJ2/wiki/Anisotropy)

[**Connectivity**](https://github.com/bonej-org/BoneJ2/wiki/Connectivity-specification)

**Density distribution**
* All pQCT related tools have been moved to [Fiji/PQCT](https://github.com/Fiji/PQCT/). They have their own update site, and can be [installed](http://imagej.net/PQCT) without BoneJ.

**Dilate**
* Dilate command already present in ImageJ2, no implementation needed

[**Element fraction**](https://github.com/bonej-org/BoneJ2/wiki/Element-fraction)
* Re-implemented from _Volume Fraction_

**Erode**
* Erode command already present in ImageJ2, no implementation needed

[**Fit ellipsoid**](https://github.com/bonej-org/BoneJ2/wiki/Fit-ellipsoid)

[**Fractal dimension**](https://github.com/bonej-org/BoneJ2/wiki/Fractal-dimension)

**Help**
* Won't implement. Modern ImageJ has a search bar that finds help from wiki.imagej.net and forum.imagej.net. Documentation will move there.

**Interpolate ROIs**
* Won't implement. Not relevant any more.

[**Intertrabecular angles**](https://github.com/bonej-org/BoneJ2/wiki/Intertrabecular-angle)
* Replaces _Triple point angles_. Isn't limited to just triple points,
  but user adjustable n--m -points.

**Kontron IMG**
* The BoneJ1 plugin that offered support for the Kontron IMG files has been reimplemented as [a part of SCIFIO](https://github.com/scifio/scifio/pull/335)
* Works in ImageJ "out-of-the-box" when [SCIFIO is enabled](http://imagej.net/SCIFIO)
* Supports arbitrarily large images
* Can open images by dragging and dropping
* Location [`io.scif.formats`](https://github.com/scifio/scifio/tree/master/src/main/java/io/scif/formats)

**Neck shaft angle**
* Won't implement. Not relevant anymore.

**Scanco ISQ**
* The BoneJ1 plugin that offered support for the Scanco ISQ files has been reimplemented as [a part of SCIFIO](https://github.com/scifio/scifio/tree/master/src/main/java/io/scif/formats)
* Works in ImageJ "out-of-the-box" when [SCIFIO is enabled](http://imagej.net/SCIFIO)
* Supports arbitrarily large images
* Can open images by dragging and dropping
* Location [`io.scif.formats`](https://github.com/scifio/scifio/tree/master/src/main/java/io/scif/formats)

[**Shared table**](https://github.com/bonej-org/BoneJ2/wiki/Shared-table)
* A results table shared by the (modern) BoneJ plug-ins.

[**Skeletonise**](https://github.com/bonej-org/BoneJ2/wiki/Skeletonise-wrapper)

**Stratec pQCT**
* The BoneJ1 plugin that offered support for the Stratec pQCT files has been reimplemented as [a part of SCIFIO](https://github.com/scifio/scifio/pull/338)
* Works in ImageJ "out-of-the-box" when [SCIFIO is enabled](http://imagej.net/SCIFIO)
* Supports arbitrarily large images
* Can open images by dragging and dropping
* When using [legacy UI](http://imagej.net/Compatibility#The_ImageJ_legacy_UI), doesn't work with ```ij-1.50e.jar``` or older. Tested successfully with ```ij-1.51g.jar```.
* Location [`io.scif.formats`](https://github.com/scifio/scifio/tree/master/src/main/java/io/scif/formats)
* Without SCIFIO, use _Read Stratec File_ from [Fiji/PQCT](http://imagej.net/PQCT)

**Structural model index**
* Won't implement. Will be replaced by modern Ellipsoid factor.

[**Surface area**](https://github.com/bonej-org/BoneJ2/wiki/Isosurface)
* Re-implemented from _Isosurface_

[**Surface fraction**](https://github.com/bonej-org/BoneJ2/wiki/Surface-fraction)
* Re-implemented from _Volume Fraction_

[**Thickness**](https://github.com/bonej-org/BoneJ2/wiki/ThicknessWrapper)

***
#### Challenges and future developments
* Duplicate plugins: some have more than one menu path. For example the Thickness plugin can be found under _Plugins>BoneJ>Thickness_ and _Analyze>Local Thickness_. These paths point to the same plugin, but calls from the BoneJ submenu go through the wrappers of this project. Thus the user experience may differ.
* Plugins need to written either in the style of ImageJ1 or ImageJ2. You can’t really mix and match the best of both worlds, or write “transitive” versions of the plugins, where only part of the functionality is written in the new way. This is because backwards compatibility in ImageJ2 is very complicated.
* BoneJ2 and macros: ImageJ2 is moving away from the ImageJ macro language. Have to learn one of the scripting languages ImageJ2 supports, and figure out how macros are supposed to work with BoneJ2.
* Gathering usage data: Apparently ImageJ2 offers a `UsageService` class, but the community reacted negatively to it. Should BoneJ2 use a modified version of the [`UsageReporter`](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/doube/util/UsageReporter.java) class from BoneJ1, or utilize `UsageService` once its issues have been solved?
* Bug reporting mechanism 
  - [Report a Bug plugin](http://imagej.net/Report_a_Bug)?
  - Error logging with `LogService`
* Should the run-time help for BoneJ2 inform how users should cite it or its plugins? (Should be coded as a mechanism in ImageJ2)
* Headless mode
* How to deal with inconsistencies between UIs?
* SciJava UI: populating ImagePlus @Paremeters, or resolving conversion issues between composite ImagePlus / Dataset
* ImageJ status messages with ```StatusService```
* Replacing calls to ResultsTable in ImageJ2?
* Interoperation with other tools in the [ecosystem](http://imagej.net/SciJava)
* Display full SCIFIO image metadata to user
  - E.g. from Scanco ISQ, Kontron, Stratec pCQT...
  - Either follow up developments in ImageJ2 UI, or create a purpose built command