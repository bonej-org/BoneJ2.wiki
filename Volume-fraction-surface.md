This is the technical specification for the surface based volume fraction plugin, and its wrapper plugin in BoneJ2. It was split from the _Volume fraction_ plugin in BoneJ1. The split was made because the voxel based version could be generalised to work with any dimensionality whereas the surface based version only works with images with three spatial dimensions. Furthermore most of the settings in the setup dialog are only applicable to the latter. The voxel and surface based methods are now conceptually quite different, and it would be confusing to have them under the same menu entry.

* [BoneJ1 documentation](http://bonej.org/volumefraction)
* [BoneJ1 source](https://github.com/rimadoma/bonej/blob/testing/src/org/doube/bonej/VolumeFraction.java)

#### ThresholdVolumeFraction Op
* A binary function Op (`IterableInterval<T>, Settings -> Results`)
* T is a generic type `extends NativeType<T> & RealType<T>`
* Settings and Results are inner helper classes of the Op. They're lightweight, and resemble the struct in C++. They're used to pass multiple inputs and outputs type safely. Arrays or other collections are not used, because it'd be too easy to pass null references, and get ArrayIndexOutOfBounds exceptions when you forget how many outputs there are.
* `Settings` contains: `double foregroundCutOff`, `double minThreshold`, `double maxThreshold`
* `Results` contains: `Mesh thresholdMesh`, `Mesh foregroundMesh` `double thresholdMeshVolume`, `long foregroundMeshVolume` and `double volumeRatio`
* Uses the `DefaultMarchingCubes` Op to create surface meshes. Results differ from BoneJ1
* Uses the `DefaultVolume` to calculate the volumes of the surface meshes.
* Fails Op matching if `IterableInterval` has less than three dimensions (`conforms()` from `Contingent` returns `false`). Because `IterableInterval` has no metadata, we cannot check the types of the dimensions (spatial or non-spatial), but it'd be a pity to limit the input just for this reason (e.g. to `ImgPlus`). Furthermore, the `DefaultMarchingCubes` Op also just checks the number of dimensions.

#### Volume fraction surface wrapper
* Menu path: _Plugins>BoneJ>Volume Fraction>Surface_

###### Setup dialog
* Options: 
  * Foreground cut-off (persist = false): _minimum value for sample pixels_
  * Threshold minimum  (persist = false): _minimum value for mineralized bone pixels_
  * Threshold maximum (persist = false): _maximum value for mineralized bone pixels_
* Option dependencies:
  * _Threshold minimum_ must not be less than the minimum pixel value in the input image
  * _Threshold maximum_ must not be more than the maximum pixel value in the input image
  * _Foreground cut-off_ must be greater than or equal to the minimum possible pixel value in the input image
  * _Foreground cut-off_ <= _Threshold minimum_
  * _Threshold minimum_ <= _Threshold maximum_
* Other:
  * _Help_-button: opens [http://bonej.org/volumefraction](http://bonej.org/volumefraction)

###### Messages
* If image is not binary, show an error message and abort the run
* If no image is open, show an error message and abort the run
* Must show a warning if calibration of the image cannot be determined. That is, if axes have different units or are not linear.
* Must not show a warning if the image is uncalibrated (none of the axes have units). No calibration is a valid calibration.
* If the image does not have exactly three spatial dimensions, show an error message and abort the run
* If the image has non-spatial dimensions, show an error message and abort the run
* If `PlatformService` fails to open the help page, show an error message

###### Results
* The results of the Op shall be displayed as "Bone volume" (`thresholdElements`), "Sample volume" (`foregroundElements`) and "Volume ratio" (`elementRatio`)
* The results must be displayed in actual units, i.e. the outputs of the Op must be multiplied by the calibrated size of an element in the input image. The elements can be anisotropic.
* The column headers in the results table must show units (mm^3)
* If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit)


***
#### Future developments
* Add possibility to limit calculations with the ROI Manager (normal ROIs and irregular ROIs with masks)
* Solve issues with determining thresholds from the input image
* Enable support for all greyscale images (find out if there was a reason the limit to 8- and 16-bit images in BoneJ1)
* Change widgets based on the type of values in the input image, i.e. decimal numbers if we have a floating point image, and integers if we have an 8-bit image
* Enable the option to show the surfaces created by the Op (Kyle's 3D Viewer branch?). Need to use the modern _SciJava_ versions of the `java3d` libraries, that depend on `JOGL`
* Resampling option (possibly). There's no resampling parameter in the `DefaultMarchingCubes` Op