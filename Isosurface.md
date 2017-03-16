Isosurface creates a surface mesh from the given 3D binary image, and then calculates its area. First it selects all the foreground voxels, and feeds them to a [marching cubes](https://en.wikipedia.org/wiki/Marching_cubes) op. The marching cubes op outputs a `Mesh` object, which offers a method to calculate its surface area. Isosurface wrapper also offers to option to save this mesh as an STL file.

* [BoneJ1 documentation](http://bonej.org/isosurface)
* [BoneJ1 source](https://github.com/bonej-org/bonej/blob/master/src/org/doube/bonej/MeasureSurface.java)

### IsosurfaceWrapper
* Menu path: _Plugins>BoneJ>Isosurface_
* Inputs
  - `ImgPlus<T extends RealType<T> & NativeType<T>> inputImage`
  - `boolean exportSTL` if true then save the STL file
* Outputs
  - None
* Calls
  - `SurfaceMask` in `org.bonej.ops` (will be replaced by ops in `imagej-ops`)
  - `DefaultMarchingCubes` in `net.imagej.ops`
  
###### Setup dialog
* Options
  - exportSTL (boolean)
    + Label: _Export STL file(s)_
    + Tool tip: _Create a binary STL file from the surface mesh_
    + Widget: _Check box_
* Other
  - _Help_
    + Tooltip: _Open help web page_
    + Widget: _Button_

###### Messages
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
* If calibrated axis don't share the same unit
  - Show a warning about incorrect results (surface area incorrectly scaled)
* If exporting STL files
  - Show a file dialog
  - Cancelling file dialog must stop plugin
* If the writing of one or more STL files fails
  - Show an error dialog which lists each failure

*Calibration is unknown if spatial axes have incompatible units, have no units, or are not linear

###### Results table
* Column headers: _Surface area_ 
* Must show the unit of the area (mm^2) in the results table. If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit)
* Shows results for each channel / frame in the hyperstack image on its own row. For example, a hyperstack with 3 channels and 5 frames produces 3 * 5 = 15 results.

###### STL files
* Saves surface meshes in binary STL format
* Saves a file for each 3D surface in a hyperstack, e.g. 2 frames and 2 channels creates 4 `.stl` files
* Files are saved in little endian order

###### Differences from BoneJ1
* Supports hyper stacks, i.e. 3D images with channels and/or time frames
* Results differ because of different implementations of the algorithms used
* Supports only binary images

***
#### Future
* User documentation for BoneJ2
* Usage reporting
* Support for other than binary images
  - How to manage thresholds?
* Show 3D surface
* Marching cubes resampling / Surface smoothing option
* Doesn't show correct results if axes calibrations differ
  - Create an Op that calculates the area of a DefaultMesh by calculating the calibrated areas of all their triangular facets. Apply formula 1/2|u x v| where (x,y,z) components of u,v have been multiplied by corresponding axes calibrations?
* Warn if STL files have bad extension (!= .stl)
* When [pull request](https://github.com/scijava/scijava-common/pull/247) to `scijava-common` goes through, use STL saving from there and remove implementation from wrapper