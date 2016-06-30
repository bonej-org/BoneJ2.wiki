This is the technical specification for the pixel/voxel based element fraction plugin, and its wrapper plugin in BoneJ2. It was split from the _Volume fraction_ plugin in BoneJ1. The split was made because the voxel based version could be generalised to work with any dimensionality whereas the surface based version only works with images with three spatial dimensions. Furthermore most of the settings in the setup dialog are only applicable to the latter. The voxel and surface based methods are now conceptually quite different, and it would be confusing to have them under the same menu entry.

The voxel based volume algorithm was generalised into an Op called `ThresholdElementFraction`. Instead of voxels in a three dimensional image it can operate on any collection of elements, as long as they are comparable.

* [BoneJ1 documentation](http://bonej.org/volumefraction)
* [BoneJ1 source](https://github.com/rimadoma/bonej/blob/testing/src/org/doube/bonej/VolumeFraction.java)

#### ThresholdElementFraction Op
The 'ThresholdElementFraction' Op counts the number of elements between the thresholds and the total number of elements. Then it calculates the fraction (foregroundElements / totalElements).

* A binary function `Op` (`IterableInterval<T>`, `Settings<S>` -> `Results`)
* `S` and `T` are generic types where `T extends Comparable<S>`
* `Settings` and `Results` are inner helper classes of the `ThresholdElementFraction`
* `Settings` contains: `S minThreshold` and `S maxThreshold`
* `Results` contains: `long thresholdElements`, `long elements` and `double ratio`

#### ThresholdElementFractionWrapper
* Menu path: _Plugins>BoneJ>Fraction>Area/Volume fraction_

###### Messages
* If no image is open
  - show an error message
  - abort the run
* If image is not binary
  - show an error message
  - abort the run
* If the calibration of the image cannot be determined*
  - Show a warning dialog

*Calibration is unknown if spatial axes have different units or are not linear. No calibration is a valid calibration (none of the axes have units).

###### Results
* The results of the Op shall be displayed as "Bone volume", "Total volume" (`elements`) and "Volume ratio" (`ratio`). These will be "area" if the image is 2D.
* The results must be calibrated, i.e. the outputs of the Op must be multiplied by the size of an element in the input image
* The column headers in the results table must show units
* The superscript of the units must be the same as the spatial dimensionality of the input image, i.e. mm^2 if processing a 2D image
* If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit)


***
#### Future developments
* Add possibility to limit calculations with the ROI Manager (normal ROIs and irregular ROIs with masks)
* Solve issues with determining thresholds from the input image
* Add setup dialog for thresholds
  - How to do fancy, interactive GUI?
* Enable support for all greyscale images (find out if there was a reason the limit to 8- and 16-bit images in BoneJ1)
  - How to check that an image is greyscale?
* Change widgets based on the type of values in the input image, i.e. decimal numbers if we have a floating point image, and integers if we have an 8-bit image
* _Help_-button that opens the help page at bonej.org (write the page for the modern version)
* Op can handle any dimensionality, but how to explain the results to the user with weird dimensions?