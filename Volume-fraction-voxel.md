This is the technical specification for the voxel based volume fraction plugin, and its wrapper plugin in BoneJ2. It was split from the _Volume fraction_ plugin in BoneJ1. The split was made because the voxel based version could be generalised to work with any dimensionality whereas the surface based version only works with images with three spatial dimensions. Furthermore most of the settings in the setup dialog are only applicable to the latter. The voxel and surface based methods are now conceptually quite different, and it would be confusing to have them under the same menu entry.

The voxel based volume algorithm was generalised into an Op called `ThresholdElementFraction`. Instead of voxels in a three dimensional image it can operate on any collection of elements, as long as they are comparable. The 'Op' calculates the number elements above a "cut-off point" (foreground elements) and between thresholds. Then it reports the fraction of these threshold elements in the foreground elements. In the terminology of BoneJ1 the foreground elements form the total volume, and the threshold elements to bone volume of the sample.

* [BoneJ1 documentation](http://bonej.org/volumefraction)
* [BoneJ1 source](https://github.com/rimadoma/bonej/blob/testing/src/org/doube/bonej/VolumeFraction.java)

#### ThresholdElementFraction Op
* A binary function `Op` (`IterableInterval<T>`, Settings<S> -> Results)
* `S` and `T` are generic types where `T extends Comparable<S>`
* `Settings` and `Results` are inner helper classes of the `Op`. They're lightweight, and resemble the `struct` in C++. They're used to pass multiple inputs and outputs type safely. Arrays or other collections are not used, because it'd be too easy to pass `null` references, and get `ArrayIndexOutOfBounds` exceptions when you forget how many outputs there are.
* `Settings` contains: `S foregroundCutOff`, `S minThreshold`, `S maxThreshold`
* `Results` contains: `long thresholdElements`, `long foregroundElements` and `double elementRatio`

#### Volume fraction voxel wrapper
* Menu path: _Plugins>BoneJ>Volume Fraction>Voxel_
* Use a stripped version of the input image, which contains only its spatial dimensions (the Op could handle these as well, but conceptually things would get weird: what does "volume" mean in time or colour dimensions..?)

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

###### Messages
* If image is not binary, show an error message and abort the run
* If no image is open, show an error message and abort the run
* Must show a warning if calibration of the image cannot be determined. That is, if axes have different units or are not linear.
* Must not show a warning if the image is uncalibrated (none of the axes have units). No calibration is a valid calibration.
* If the (stripped) image has no spatial dimensions, show an error message and abort the run

###### Results
* The results of the Op shall be displayed as "Bone volume" (`thresholdElements`), "Sample volume" (`foregroundElements`) and "Volume ratio" (`elementRatio`)
* The results must be displayed in actual units, i.e. the outputs of the Op must be multiplied by the calibrated size of an element in the input image. The elements can be anisotropic.
* The column headers in the results table must show units
* The superscript of the units must be the same as the spatial dimensionality of the input image, i.e. mm^2 if processing a 2D image
* If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit)


***
#### Future developments
* Add possibility to limit calculations with the ROI Manager (normal ROIs and irregular ROIs with masks)
* Solve issues with determining thresholds from the input image
* Enable support for all greyscale images (find out if there was a reason the limit to 8- and 16-bit images in BoneJ1)
* Change widgets based on the type of values in the input image, i.e. decimal numbers if we have a floating point image, and integers if we have an 8-bit image
* _Help_-button that opens the help page at bonej.org (write the page for the modern version)