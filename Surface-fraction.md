In BoneJ1 the volume fraction plugin offered two methods of calculating the fraction: voxels and surface mesh. In BoneJ2 the voxel method was generalised to work in any dimensionality, so the plugin was split into two tools. The surface method only works with 3D images, and it would be quite confusing to have both under one menu.

Surface fraction calculates the fraction of bone in a sample by comparing surface meshes created from the bone voxels and the whole sample. First it selects all the voxels that have values between certain thresholds. These thresholds should be optimised so that the voxels correspond to bone in the original image. At the moment the tool only supports binary images, so bone corresponds to foreground elements. Then the thresholded voxels and all sample voxels are both fed to a [marching cubes](https://en.wikipedia.org/wiki/Marching_cubes) algorithm, which creates surface meshes from them. Finally the fraction of bone in the sample is determined by comparing the volumes of these meshes. ImageJ also provides the op for this.

* [BoneJ1 documentation](http://bonej.org/volumefraction)
* [BoneJ1 source](https://github.com/rimadoma/bonej/blob/testing/src/org/doube/bonej/VolumeFraction.java)

### SurfaceFractionWrapper
* Menu path: _Plugins>BoneJ>Fraction>Surface fraction_
* Inputs
  - `ImgPlus<T> inputImage (T extends RealType<T> & NativeType<T>)`
* Outputs
  - No outputs
* Calls
  - `SurfaceFraction` in `org.bonej.ops`

###### Setup dialog
* No setup dialog (yet)

###### Messages
* If no image is open
  - Show an error dialog 
  - Abort the run
* If image is not binary
  - Show an error dialog 
  - Abort the run
* If the input image doesn't have exactly three spatial dimensions
  - Show an error dialog 
  - Abort the run
* If the calibration of the image cannot be determined*
  - Show a warning dialog

*Calibration is unknown if spatial axes have no units, have incompatible units, or are not linear

###### Results
* The results of the Op shall be displayed as "Bone volume", "Total volume" and "Volume ratio"
* The results must be displayed in actual units, i.e. the outputs of the Op must be multiplied by the calibrated size of an element in the input image
* The column headers in the results table must show units (e.g. mm^3)
* If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit)

###### Differences from BoneJ1
* Supports hyper stacks
* Only supports binary images
* Results differ, because marching cubes implementation is different 

### SurfaceFraction Op
_This op is redundant and will be removed. The same task can be achieved with pre-existing plugins in imagej-ops_

`SurfaceFraction` first creates two surface meshes: one from the foreground elements (value between thresholds) and one from all the elements in the interval. Then it calculates the volumes of these surfaces, and the ratio of the volumes.

* Location `org.bonej.ops`
* A binary function Op (`RandomAccessibleInterval<T>, Thresholds<T> -> Results`)
* T is a generic type `extends NativeType<T> & RealType<T>`
* `Results` is an inner helper class of the Op
* `Results` contains: `Mesh thresholdSurface`, `Mesh totalSurface` `double thresholdSurfaceVolume`, `long totalSurfaceVolume` and `double ratio`
* Uses the `SurfaceMask` op to create a mask for the marching cubes op
* Uses the `DefaultMarchingCubes` op to create surface meshes. Results differ from BoneJ1
* Uses the `DefaultVolume` op to calculate the volumes of the surface meshes.
* Fails Op matching if `RandomAccessibleInterval` doesn't have three dimensions, because `DefaultMarchingCubes` requires a RAI like this

### SurfaceMask Op
_This op is redundant and will be removed. The same task can be achieved with pre-existing plugins in imagej-ops_

Creates a binary mask from elements in the given image within threshold. The mask can be used to create a `Mesh` with a marching cubes op.

* Location `org.bonej.ops`
* A binary function Op (`RandomAccessibleInterval<T>, Thresholds<T> -> Img<BitType>`)
* T is a generic type `extends NativeType<T> & RealType<T>`
* Fails Op matching if `RandomAccessibleInterval` doesn't have at least three dimensions

### Thresholds<T>
_This class is redundant and will be removed_

A helper class to pass threshold values as one input
* T is a generic type `extends NativeType<T> & RealType<T>`
* Contains `T min` and `T max`. They are generic so that they are comparable with the elements in the image the thresholds are used with.

***
#### Future developments
* Add possibility to limit calculations with the ROI Manager (normal ROIs and irregular ROIs with masks)
* Enable the option to show the surfaces created by the Op ([3D Viewer](https://github.com/kephale/ThreeDViewer) by @kephale)
* Thresholds
  - Do fancy GUI, or limit wrapper to binary images, and prerequire thresholding?
  - Setup dialog for threshold values (values depend on image type)
  - Enable support for all greyscale images? How to check if an image is greyscale?
  - Change widgets based on image type, i.e. decimal numbers if we have a floating point image
* The surface created by marching cubes is blocky. Should use a smoothing op, or resampling in marching cubes.
* _Help_-button
  - Where to put if there's no setup dialog?
* Usage reporter
* BoneJ2 user documentation
* Drop SurfaceFraction op and SurfaceMask ops, and Thresholds class. Use existing thresholding code from `imagej-ops`
* Make the result stats and meshes output @Parameters