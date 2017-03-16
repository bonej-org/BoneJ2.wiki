The connectivity plugin calculates various topological numbers from the given 3D binary image. First it determines the [_Euler characteristic (χ)_](https://en.wikipedia.org/wiki/Euler_characteristic), which describes a topological space's shape. It's a sum of _objects - handles + cavities_. A handle is a hole that punctures an object, while a cavity is enclosed in it. BoneJ2 uses a fast and simple algorithm developed by [Toriwaki & Yonekura](http://www.scipress.org/journals/forma/abstract/1703/17030183.html). They showed that you can calculate the _χ_ of the image by adding up the contribution number _Δχ_ of each _2 * 2 * 2_ [voxel](https://en.wikipedia.org/wiki/Voxel) neighbourhood in the image. There are only 256 different combinations of foreground and background voxels a _2 * 2 * 2_ neighbourhood can have. Thus you can create a [lookup table](https://en.wikipedia.org/wiki/Lookup_table) which lists the _Δχ_ of each configuration. Now calculating the _χ_ of an image becomes simply a matter of determining the index of each little neighbourhood in the table and summing the precalculated _Δχ_ numbers up.

If an object in an image touches its edges, its _χ_ is different from if it didn't. BoneJ2 treats all objects as if they were floating in space, i.e. not touching the edges of the image. It does this by effectively adding a lining of background voxels around the image space.

The images inspected in ImageJ are often small parts of a larger object. If you wanted to calculate the _χ_ of the whole object, you cannot do it simply by summing the _χ_ numbers of these smaller parts. That is because if you cut an object into smaller pieces its topology changes. Thus you need to apply a correction _Δχ_ to the _χ_ of the parts to get an accurate _χ_ of the whole. The _Δχ_ number estimates the contribution of the part to the whole. In many implementations this correction is added to the _χ_ of an image. BoneJ2 reports both the "naive" _χ_ value, and the corrected _Χ = χ + Δχ_. See [Odgaard & Gundersen](http://dx.doi.org/10.1016/8756-3282(93)90245-6) for more details on the correction.

Both Euler characteristic and correction were implemented as independent ops. Calculating connectivity and connectivity density is simple enough that they can be done in the wrapper before showing the results to the user. Connectivity is simply _1 - X_. It describes the number of connected structures in a network - such as trabecular bone. Connectivity density is connectivity divided by the volume of the sample. Thus it's connectivity per unit volume.

* [BoneJ1 documentation](http://bonej.org/connectivity)
* [BoneJ1 source](https://github.com/rimadoma/bonej/blob/testing/src/org/doube/bonej/Connectivity.java)

### Connectivity wrapper
* Menu path: _Plugins>BoneJ>Connectivity_
* Inputs
  - ImgPlus<UnsignedByteType> inputImage
* Outputs
  - None
* Calls
  - [`EulerCharacteristic26NFloating`](https://github.com/imagej/imagej-ops/blob/master/src/main/java/net/imagej/ops/topology/eulerCharacteristic/EulerCharacteristic26NFloating.java) in `net.imagej.ops.topology`
  - [`EulerCorrection`](https://github.com/imagej/imagej-ops/blob/master/src/main/java/net/imagej/ops/topology/eulerCharacteristic/EulerCorrection.java) in `net.imagej.ops.topology`
  
###### Setup dialog
* No setup dialog

###### Messages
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
  - Show a warning dialog
* If connectivity is negative
  - Show an info dialog (you shouldn't get negative numbers with bone samples unless there's more than 1 particle)

*Calibration is unknown if spatial axes have no units, have incompatible units, or are not linear

###### Results table
* Column headers: _Euler char. (χ)_, _Corrected Euler (χ + Δχ)_, _Connectivity_, _Conn. density_  
* Must show the unit of the connectivity density (mm^3) in the results table. If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit).
* Shows results for each channel / frame in the hyperstack image on its own row. For example, a hyperstack with 3 channels and 5 frames produces 3 * 5 = 15 results.

###### Differences from BoneJ1
* Supports hyper stacks, i.e. 3D images with channels and/or time frames

### Euler characteristic (χ) op
* Location: `net.imagej.ops.topology.eulerCharacteristic`
* A unary hybrid computer/function op
* Inputs
  - `RandomAccessibleInterval<B extends BooleanType<B>` input image
* Outputs
  - `DoubleType` euler characteristic
* Calculates χ of a binary image. χ describes a topological space's shape or structure. 
* Returns `DoubleType` instead of `Double` since the former is mutable, and can thus be chained with other ops
* BoneJ2 uses the "floating" version of the op (see above)
* Implements the same algorithm by [Toriwaki & Yonekura](http://www.scipress.org/journals/forma/abstract/1703/17030183.html) as in BoneJ1
* Fails op matching if the input image doesn't have three dimensions

### Euler correction (Δχ) op
* Location: `net.imagej.ops.topology.eulerCharacteristic`
* A unary hybrid computer/function op
* Inputs
  - `RandomAccessibleInterval<B extends BooleanType<B>` input image
* Outputs
  - `DoubleType` euler characteristic
* Returns `DoubleType` instead of `Double` since the former is mutable, and can thus be chained with other ops
* Calculates the sample's contribution Δχ to the χ of the object to which it was connected
* Fails op matching if input `ImgPlus` doesn't have three dimensions because the algorithm is only defined for 3D binary images.

***
#### Future
* User documentation
* Usage reporting
* Since there's no setup dialog, where to put the _Help_-button? How to provide the help?
* Calculate Δχ by implementing χ for 2D faces, 1D edges and 0D vertices as [here](http://uk.mathworks.com/matlabcentral/fileexchange/33690-geometric-measures-in-2d-3d-images/content/imMinkowski/imEuler3d.m)?
* Add χ, Δχ and other numbers as outputs of the wrapper