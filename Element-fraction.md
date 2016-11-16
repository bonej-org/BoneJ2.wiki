In BoneJ1 the volume fraction plugin offered two methods of calculating the fraction: voxels and surface mesh. In BoneJ2 the voxel method was generalised to work in any dimensionality, so the plugin was split into two tools. The surface method only works with 3D images, and it would be quite confusing to have both under one menu. Because the voxel tool now works with any dimensionality, it's called element fraction instead of volume fraction.

Element fraction calculates the fraction of a bone in a sample by comparing the number of elements in a set _E_ to the total number of image elements in the sample. All the elements in set _E_ have values between certain predetermined thresholds. These thresholds should be optimised so that set _E_ only contains elements which correspond to bone in the original image. At the moment the tool only supports binary images, so _E_ should consist of all the foreground elements. If the image is 3D then the plugin calculates the fraction of bone volume of the total sample volume. If it's 2D, it calculates fraction of bone area etc.

* [BoneJ1 documentation](http://bonej.org/volumefraction)
* [BoneJ1 source](https://github.com/rimadoma/bonej/blob/testing/src/org/doube/bonej/VolumeFraction.java)

### ElementFractionWrapper
* Menu path: _Plugins>BoneJ>Fraction>Area/Volume fraction_
* Inputs
  - `ImgPlus<T> inputImage (T extends RealType<T> & NativeType<T>)`
* Outputs
  - None
* Calls
  - `ElementFraction` in `org.bonej.ops`

###### Setup dialog
* No setup dialog

###### Messages
* If no image is open
  - show an error message
  - abort the run
* If image is not binary
  - show an error message
  - abort the run
* If image has less than two or more than three spatial dimensions
  - show an error message
  - abort the run
* If the calibration of the image cannot be determined*
  - Show a warning dialog

*Calibration is unknown if spatial axes have no units, have incompatible units, or are not linear

###### Results
* The results of the shall be displayed as "Bone volume", "Total volume" and "Volume ratio" (`ratio`). These will be "area" if the image is 2D.
* The results must be calibrated, i.e. the outputs must be multiplied by the calibrated size of an element in the input image
* The column headers in the results table must show units
* The superscript of the units must be the same as the spatial dimensionality of the input image, i.e. mm^2 if processing a 2D image
* If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit)

###### Differences from BoneJ1
* Can also handle 2D images and hyper stacks 
* Accepts only binary images

### ElementFraction Op
_This op is redundant and will be removed. The same task can be achieved with pre-existing plugins in `imagej-ops`_

Counts the number of elements between the thresholds and the total number of elements. Then it calculates the fraction (foregroundElements / totalElements).

* Location `org.bonej.ops`
* A binary function `Op` (`IterableInterval<T>`, `Settings<S>` -> `Results`)
* `S` and `T` are generic types where `T extends Comparable<S>`
* `Settings` and `Results` are inner helper classes of the `ElementFraction`
* `Settings` contains: `S minThreshold` and `S maxThreshold`
* `Results` contains: `long thresholdElements`, `long elements` and `double ratio`

***
#### Future developments
* Add possibility to limit calculations with the ROI Manager (normal ROIs and irregular ROIs with masks)
* Solve issues with determining thresholds from the input image
* Thresholds
  - Do fancy GUI, or limit wrapper to binary images, and prerequire thresholding?
  - Setup dialog for threshold values (values depend on image type)
  - Enable support for all greyscale images? How to check if an image is greyscale?
  - Change widgets based on image type, i.e. decimal numbers if we have a floating point image
* _Help_-button that opens the help page at bonej.org (write the page for the modern version)
  - If no dialog, where to put _Help_-button?
* Usage reporter
* BoneJ2 user documentation
* How to handle images with weird number of spatial dimensions? (<2 or >3)
* Drop ElementFraction op and use existing thresholding code from `imagej-ops`
* Make the results output `@Parameters`