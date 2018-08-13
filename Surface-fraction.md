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