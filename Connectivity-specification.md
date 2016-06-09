This is the technical specification for the Connectivity plugin, and its wrapper plugin in BoneJ2.

The _Euler characteristic_ (χ) and _delta euler_ (Δχ) steps will be split into two independent `Ops`. It's reasonable to assume that someone could write a different algorithm for calculating the Euler characteristic. Separating the calculations in Connectivity makes it possible the change the algorithms for the individual parts. The _connectivity_ and _connectivity density_ steps are simple enough that they do not warrant their own 'Ops'. The wrapper plugin will calculate them after calling the two Ops.

* [BoneJ1 documentation](http://bonej.org/connectivity)
* [BoneJ1 source](https://github.com/rimadoma/bonej/blob/testing/src/org/doube/bonej/Connectivity.java)

####Euler characteristic (χ) Op
* A unary function `Op` (`ImgPlus<BitType>` -> `Integer`) 
* Implements the lookup table algorithm from BoneJ1
* Fails Op matching if input `ImgPlus` doesn't have at least three spatial dimensions (`conforms()` from `Contingent` returns false)

####Delta Euler (Δχ) Op
* A binary function `Op` (`ImgPlus<BitType>`, `Integer` -> `Integer`)
* The second input is the output from the Euler characteristic Op
* Calculates the bone sample's contribution to the Euler characteristic of the bone it was connected to
* Fails Op matching if input `ImgPlus` doesn't have at least three spatial dimensions (`conforms()` from `Contingent` returns false)

####Connectivity wrapper
* Menu path: _Plugins>BoneJ>Connectivity_
* Runs Euler characteristic and Delta Euler Ops, calculates connectivity and connectivity density, and displays the results in the default results table.
* No setup dialog

######Messages
* If there's no image open
  - Show an error dialog 
  - Abort the run
* If the input image has less than three spatial dimensions
  - Show an error dialog 
  - Abort the run
* If the input image is not binary colour
  - Show an error dialog 
  - Abort the run
* If the calibration of the image cannot be determined*
  - Show a warning dialog (before Results table)

*Calibration is unknown if spatial axes have different units or are not linear. No calibration is a valid calibration (none of the axes have units).

######Results table
* Column headers: _Euler char. (χ)_, _Contribution (Δχ)_, _Connectivity_, _Conn. density_  
* Must show the unit of the connectivity density (mm^3) in the results table. If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit).

***
####Future
* Since there's no setup dialog, where to put the _Help_-button? How to provide the help?
* Show a warning if there is more than one object in the image (Purify has not been run). Count objects with 3D object counter?
* 3D images with time and/or channels dimensions are relatively straight forward. How to process extra dimensions?
* Block images with non-linear axes
* Create a namespace for Connectivity Ops?

