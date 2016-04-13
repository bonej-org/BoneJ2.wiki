**All plugins**
* All plugins that create a new image must overwrite their input image (inconsistent in BoneJ1)
* Only operate on images whose calibration is linear

**Analyse skeleton** ([documentation](http://bonej.org/analyseskeleton))
* BoneJ2 will keep using the [`Analyse skeleton`](http://imagej.net/AnalyzeSkeleton) plugin as a Maven dependency even though it still is very much in the ImageJ1 world. In the ideal case we could help _iarganda_ to migrate the plugin to ImageJ2, but we simply do not have the time. 

**Connectivity** ([documentation](http://bonej.org/connectivity))
* The _Euler characteristic_ (χ) and _delta euler_ (Δχ) steps will be split into two independent `Ops`. It's reasonable to assume that someone could write a different algorithm for calculating the Euler characteristic. Separating the calculations in Connectivity makes it possible the change the algorithms for the individual parts. The _connectivity_ and _connectivity density_ steps are simple enough that they do not warrant their own 'Ops'.

**Euler characteristic (χ) Op**
* A unary function `Op` (`ImgPlus<BitType>` -> `Integer`) 
* Implements the lookup table algorithm from BoneJ1
* Fails Op matching if input `ImgPlus` doesn't have at least three spatial dimensions (`conforms()` from `Contingent` returns false)

**Delta Euler (Δχ) Op**
* A binary function `Op` (`ImgPlus<BitType>`, `Integer` -> `Integer`)
* The second input is the output from the Euler characteristic Op
* Calculates the bone sample's contribution to the Euler characteristic of the bone it was connected to
* Fails Op matching if input `ImgPlus` doesn't have at least three spatial dimensions (`conforms()` from `Contingent` returns false)

**Connectivity wrapper**
* Runs Euler characteristic and Delta Euler Ops, calculates connectivity and connectivity density, and displays the results in the default results table.
* The plugin must show a warning if there is more than one object in the image (Purify has not been run).
* If the input image has less than three spatial dimensions, the plugin must show an error and abort.
* If the input image has more than three spatial dimensions, the plugin must show a warning.
* If the input image is not binary, the plugin must show an error and abort.
* The input image can have non-spatial dimensions, but the plugin will ignore them.
* Must show the unit of the connectivity density (mm^3) in the results table. If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit).

**ResultsInserter class** ([source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/doube/util/ResultInserter.java))
* The `ResultsInserter` class must be UI independent
* If the `ResultsInserter` class is called in the "headless" mode (no UI), then the results must be written into CSV text file. The file must be human readable.

**Skeletonise** ([documentation](http://bonej.org/skeletonise3d))
* BoneJ2 will keep using the [`Skeletonize3D`](http://imagej.net/Skeletonize3D) plugin as a Maven dependency even though it still is very much in the ImageJ1 world. In the ideal case we could help _iarganda_ to migrate the plugin to ImageJ2, but we simply do not have the time. 
* Skeletonise shall be renamed from _Skeletonise 3D_ to _Skeletonise_ in the menu path. The plugin can be used on 2D images as well.
* The plugin will only accept 8-bit binary images. Since the plugin still operates on `ImagePlus` it should follow the [BoneJ1 definition of a binary image](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/doube/util/ImageCheck.java#L37-L49).

**TestDataMaker class** ([source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/test/org/doube/geometry/TestDataMaker.java))
* The methods in the `TestDataMaker` class shall be recreated as `Ops` that can be found under the menu path _Plugins>BoneJ>Test Data_
* The `Ops` shall produce `ImgPlus<BitType>` images

**Thickness** ([documentation](http://bonej.org/thickness))
* BoneJ2 will keep using the [`Thickness`](http://imagej.net/Local_Thickness) plugin as a Maven dependency even though it still is very much in the ImageJ1 world. The original developer has withdrawn from maintaining the plugin.

**TriplePointAngles** ([documentation](http://bonej.org/triplepointangles))
* The plugin will be written as an `Op` that takes the `Graph[]` output from `AnalyzeSkeleton_` as its input.
* The `Op` itself won't include the skeletonisation or analyse skeleton steps any more.
* Aligns vertex centroids exactly with edges in the graph (fixes the errors in angles when measuring from the nth point)

**Volume fraction** ([documentation](http://bonej.org/volumefraction))
* Volume fraction shall be split into two plugins, because the voxel based version can be generalised to work with any dimensionality whereas the surface based version only works with images with three spatial dimensions. Furthermore most of the settings in the setup dialog are only applicable to the latter.
* The surface plugin will use the modern _SciJava_ versions of the `java3d` libraries, that depend on `JOGL`
* The surface plugin will use the `Mesh` and `MarchingCubes` implementations from the [`3D Viewer`](https://github.com/fiji/3D_Viewer/) plugin and not from the `scijava-common` / `imagej-ops` modules. This is to keep volume results consistent with BoneJ1.

**Wrapper plugins**
* Populate the menus
* Call underlying Ops
* Present results in a format familiar from BoneJ1
* Make sure that from the users' point of view there are as little changes to the plugins as possible
* Ensure that user doesn't try to run the plugins with incompatible image types
* Show informative warnings and error messages to the users. Educate how the problems can be solved
* Cancel the plugin if something is wrong as soon as possible
* Prevent exceptions from reaching the user
* "The high level complement to the low level 'Ops'"
* Must not show message dialogs when run in headless mode (no GUI) or batch mode
* Must log warning and errors using ImageJ `LogService`
* The menu paths shall follow the naming in _BoneJ1_ (i.e. _Plugins>BoneJ_)
* Must gather usage data, but only if the user has opted in

**Wrappers for the IJ1 style plugins**
* Take in a modern IJ2 style image class, and convert that into an `ImagePlus` if possible

***
**Challenges facing the spec**
* Duplicate plugins: Due to the way Maven builds the artefacts, some plugins have more than one menu path. For example the Thickness plugin can be found under _Plugins>BoneJ>Thickness_ and _Analyze>Local Thickness_. These paths still ultimately point to the same implementation, but there may be some differences in user experience.
* Some BoneJ1 features unavailable in ImageJ API. For example, there’s no equivalent for the ROI manager.
Plugins need to written either in the style of ImageJ1 or ImageJ2. You can’t really mix and match the best of both worlds, or write “transitive” versions of the plugins, where only part of the functionality is written in the new way. This is because backwards compatibility in ImageJ2 is very complicated.
* Different definitions of "binary image". In BoneJ1 a binary image is defined by its bit depth and histogram. In BoneJ2 the definition is more general: any `IterableInterval` whose elements can be cast into `BooleanType` is binary (`ImgPlus` implements `IterableInterval`). The ImageJ1 style plugins will follow the former, and the rest the latter definition.