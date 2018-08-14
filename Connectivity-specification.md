The connectivity plug-in calculates various topological numbers from the given 3D binary image. First it determines the [_Euler characteristic (χ)_](https://en.wikipedia.org/wiki/Euler_characteristic), which describes a topological space's shape. It's a sum of _objects - handles + cavities_. A handle is a hole that punctures an object, while a cavity is enclosed in it. BoneJ uses a fast and simple algorithm developed by [Toriwaki & Yonekura](http://www.scipress.org/journals/forma/abstract/1703/17030183.html). They showed that you can calculate the _χ_ of the image by adding up the contribution number _Δχ_ of each _2 * 2 * 2_ [voxel](https://en.wikipedia.org/wiki/Voxel) neighbourhood in the image. There are only 256 different combinations of foreground and background voxels a _2 * 2 * 2_ neighbourhood can have. Thus you can create a [lookup table](https://en.wikipedia.org/wiki/Lookup_table) which lists the _Δχ_ of each configuration. Now calculating the _χ_ of an image becomes simply a matter of determining the index of each little neighbourhood in the table and summing the precalculated _Δχ_ numbers up.

If an object in an image touches its edges, its _χ_ is different from if it didn't. BoneJ treats all objects as if they were floating in space, i.e. not touching the edges of the image. It does this by effectively adding a lining of background voxels around the image space.

The images inspected in ImageJ are often small parts of a larger object. If you wanted to calculate the _χ_ of the whole object, you cannot do it simply by summing the _χ_ numbers of these smaller parts. That is because if you cut an object into smaller pieces its topology changes. Thus you need to apply a correction _Δχ_ to the _χ_ of the parts to get an accurate _χ_ of the whole. The _Δχ_ number estimates the contribution of the part to the whole. In many implementations this correction is added to the _χ_ of an image. BoneJ reports both the "naive" _χ_ value, and the corrected _Χ = χ + Δχ_. See [Odgaard & Gundersen](http://dx.doi.org/10.1016/8756-3282(93)90245-6) for more details on the correction.

Both Euler characteristic and correction were implemented as independent ops. Calculating connectivity and connectivity density is simple enough that they can be done in the wrapper before showing the results to the user. Connectivity is simply _1 - X_. It describes the number of connected structures in a network - such as trabecular bone. Connectivity density is connectivity divided by the volume of the sample. Thus it's connectivity per unit volume.

### Connectivity wrapper
* Menu path: _Plugins>BoneJ>Connectivity_
* Inputs
  - `ImgPlus<UnsignedByteType> inputImage`
* Outputs
  - `Table<DefaultColumn<String>, String> resultsTable`
* Calls
  - [`EulerCharacteristic26NFloating`](https://github.com/imagej/imagej-ops/blob/master/src/main/java/net/imagej/ops/topology/eulerCharacteristic/EulerCharacteristic26NFloating.java) in `net.imagej.ops.topology`
  - [`EulerCorrection`](https://github.com/imagej/imagej-ops/blob/master/src/main/java/net/imagej/ops/topology/eulerCharacteristic/EulerCorrection.java) in `net.imagej.ops.topology`
  
###### Setup dialog
* No setup dialog

###### Messages
* If there's no image open
  - Show an error dialog 
  - Abort the run
* If the input image doesn't have three spatial dimensions
  - Show an error dialog 
  - Abort the run
* If the input image is not binary colour
  - Show an error dialog 
  - Abort the run
* If connectivity is negative
  - Show an info dialog (you shouldn't get negative numbers with bone samples unless there's more than 1 particle)

*Calibration is unknown if spatial axes have no units, have incompatible units, or are not linear

###### Results
* _Euler char. (χ)_, _Corrected Euler (χ + Δχ)_, _Connectivity_, and _Connectivity density_ or each 3D subspace in the [Shared table](https://github.com/bonej-org/BoneJ2/wiki/Shared-table)   
  - Shows the unit of the _Connectivity density_, e.g. mm^3 (_"pixel"_ if uncalibrated). If axes have different units, calibrations are converted into the unit of the first spatial axis (x-axis).

###### Differences from BoneJ1
* Supports hyper stacks, i.e. 3D images with channels and/or time frames