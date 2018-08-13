In BoneJ1 the volume fraction plugin offered two methods of calculating the fraction: voxels and surface mesh. In BoneJ2 the voxel method was generalised to work in any dimensionality, so the plugin was split into two tools. The surface method only works with 3D images, and it would be quite confusing to have both under one menu. Because the voxel tool now works with any dimensionality, it's called element fraction instead of volume fraction.

Element fraction calculates the fraction of bone in a sample by comparing the number of elements in a set _E_ to the total number of image elements in the sample. All the elements in set _E_ have values between certain predetermined thresholds. These thresholds should be optimised so that set _E_ only contains elements which correspond to bone in the original image. At the moment the tool only supports binary images, so _E_ should consist of all the foreground elements. If the image is 3D then the plugin calculates the fraction of bone volume of the total sample volume. If it's 2D, it calculates fraction of bone area etc.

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

###### Differences from BoneJ1
* Can handle 2D images and hyper stacks 
* Accepts only binary images

