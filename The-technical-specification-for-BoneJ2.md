In BoneJ2 the plugins from BoneJ1 are divided into two parts: wrapper plugins and [Ops](http://imagej.net/ImageJ_Ops). Additionally BoneJ2 will have some utility code that the wrappers and Ops share. 
The wrappers populate the ImageJ menu, handle user interaction and call the underlying Ops. The Ops concentrate on just image processing. Ultimately the goal is to integrate the Ops and the utility code into `scijava-common`, `imagej-ops` or other such core module. 

**General principles**
* Assume that axis calibration is linear ([`CalibratedAxis.averageScale()`](http://javadoc.imagej.net/ImageJ/net/imagej/axis/CalibratedAxis.html#averageScale-double-double-) does not vary)
* Use calibration functions held in the Calibration object to handle calibrated pixel values (_TODO: ImageJ1 specific?_)
* "Use the lowest level functionality possible". This way you can avoid having too many dependencies. Also, results will likely be more consistent with other implementations in the ImageJ ecosystem.

### Plugins
* Must not show message dialogs when run in headless mode (no GUI) or batch mode
* Must log warning and errors using ImageJ `LogService`
* The menu paths shall follow the naming in _BoneJ1_ (i.e. _Plugins>BoneJ_)
* Must gather usage data, but only if the user has opted in

[**Analyse skeleton**](https://github.com/bonej-org/BoneJ2/wiki/Analyse-skeleton-wrapper)

[**Connectivity**](https://github.com/bonej-org/BoneJ2/wiki/Connectivity-specification)

[**Skeletonise**] (https://github.com/bonej-org/BoneJ2/wiki/Skeletonise-wrapper)

**Test Images**
* Menu path: _Plugins>BoneJ>Test Images_
* Ops recreated from the methods in the [`TestDataMaker`](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/test/org/doube/geometry/TestDataMaker.java) class
* Produce `ImgPlus<BitType>` images which are binary images

**Thickness** ([documentation](http://bonej.org/thickness))
* BoneJ2 will keep using the [`Thickness`](http://imagej.net/Local_Thickness) plugin as a Maven dependency even though it still is very much in the ImageJ1 world. The original developer has withdrawn from maintaining the plugin.

**TriplePointAngles** ([documentation](http://bonej.org/triplepointangles))
* The plugin will be written as an `Op` that takes the `Graph[]` output from `AnalyzeSkeleton_` as its input.
* The `Op` itself won't include the skeletonisation or analyse skeleton steps any more.
* Aligns vertex centroids exactly with edges in the graph (fixes the errors in angles when measuring from the nth point)

[**Volume fraction surface**](https://github.com/bonej-org/BoneJ2/wiki/Volume-fraction-surface)

[**Volume fraction voxel**](https://github.com/bonej-org/BoneJ2/wiki/Volume-fraction-voxel) 

### Utilities
**ResultsInserter** ([source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/doube/util/ResultInserter.java))
* The `ResultsInserter` must be UI independent
* If `ResultsInserter` is called in the "headless" mode (no UI), then the results must be written into CSV text file. The file must be human readable.

***
**Challenges facing the spec**
* Duplicate plugins: Due to the way Maven builds the artefacts, some plugins have more than one menu path. For example the Thickness plugin can be found under _Plugins>BoneJ>Thickness_ and _Analyze>Local Thickness_. These paths still ultimately point to the same implementation, but there may be some differences in user experience.
* Some BoneJ1 features unavailable in ImageJ API. For example, there’s no equivalent for the ROI manager.
Plugins need to written either in the style of ImageJ1 or ImageJ2. You can’t really mix and match the best of both worlds, or write “transitive” versions of the plugins, where only part of the functionality is written in the new way. This is because backwards compatibility in ImageJ2 is very complicated.
* Different definitions of "binary image". In BoneJ1 a binary image is defined by its bit depth and histogram. In BoneJ2 the definition is more general: any `IterableInterval` whose elements can be cast into `BooleanType` is binary (`ImgPlus` implements `IterableInterval`). The wrappers for ImageJ1 plugins will follow the former, and the rest the latter definition.