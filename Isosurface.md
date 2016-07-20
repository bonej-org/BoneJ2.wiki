This is the technical specification for the BoneJ2 version of the `IsoSurface` plugin.

* [BoneJ1 documentation](http://bonej.org/isosurface)
* [BoneJ1 source](https://github.com/bonej-org/bonej/blob/master/src/org/doube/bonej/MeasureSurface.java)

####IsoSurfaceWrapper
* Menu path: _Plugins>BoneJ>Isosurface_
* Runs marching cubes and surface area ops, and displays the results in the default results table. These ops are already available in `imagej-ops`
* No setup dialog

######Messages
* If there's no image open
  - Show an error dialog 
  - Abort the run
* If the input image doesn't have exactly three spatial dimensions
  - Show an error dialog 
  - Abort the run
* If the input image is not binary colour
  - Show an error dialog 
  - Abort the run
* If the calibration of the image cannot be determined*
  - Show a warning dialog

*Calibration is unknown if spatial axes have incompatible units, have no units, or are not linear

######Results table
* Column headers: _Surface area_ 
* Must show the unit of the area (mm^2) in the results table. If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit)
* Shows results for each channel / frame in the hyperstack image on its own row. For example, a hyperstack with 3 channels and 5 frames produces 3 * 5 = 15 results.

######Differences from BoneJ1
* Supports hyper stacks, i.e. 3D images with channels and/or time frames
* Results differ because of different implementations of the algorithms used
* Supports only binary images

***
####Future
* User documentation
* Usage reporting
* Support for other than binary images
  - How to manage thresholds?
* Show 3D surface
* Save STL file
* Marching cubes resampling / Surface smoothing option
* Where to put _Help_ if there's no setup dialog
* Doesn't show correct results if axes calibrations differ
  - Create an Op that calculates the area of a DefaultMesh by calculating the calibrated areas of all their triangular facets. Apply formula 1/2|u x v| where (x,y,z) components of u,v have been multiplied by corresponding axes calibrations?