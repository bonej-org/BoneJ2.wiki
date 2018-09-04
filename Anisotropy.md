The Anisotropy plug-in is used to quantify the directionality of trabecular bone. More generally, the degree of anisotropy measure tells you whether a structure has a certain orientation or not. The anisotropy algorithm is fairly complex and has multiple steps:

1. Find mean intercept length (MIL) vectors from _n_ directions.
2. Plot MIL vectors into a point cloud
3. Solve the equation of an ellipsoid that best fits the point cloud
4. Calculate the degree of anisotropy from the radii of the ellipsoid

It's important to note that method is stochastic, and does not guarantee exact results. Thus it's recommended to run it several times to establish degree of anisotropy for your image. It's also designed to analyse sections of a larger structure. That's why a "cube" of trabecular bone is a suitable image, but for example _Bat Cochlea Volume_ is not.

In the first step the algorithm draws a set parallel lines _L_ over the input image in the direction of _**v**_, where **v** is a unit vector with a random orientation. Then for each line it counts the number of phase changes _p_, i.e. where the line enters from background to foreground. MIL is the sum of _||l_i|| / p_i, l ∈ L_, i.e. the lengths of the lines divided by their phase changes. The drawing is repeated _n_ times, every time with a new orientation _**v**_. After each repetition a vector _**v** * MIL_ is added to a point cloud. The coordinates of the points are transformed to the calibration of the image.

In more detail, the lines _L_ are projected from _d * d_ a plane with normal _**v**_. The size _d = sqrt(w^2 + h^2 + d^2)_, where _w, h, d_ are the dimensions of the input image. Each line in _L_ originates from a random point _**o**_ on the plane. The plane is divided into _m * m_ same-sized sections, where _m_ is a number selected by the user. One origin _**o**_ is randomly located on each section. The projected lines _L_ are sampled for phase changes at each interval _i * ±t * **v** + **o**_, where _t_ is an increment selected by the user. This method of drawing the lines may seem complicated, but according to our tests it offers a fairly equal and unbiased chance for each voxel in the image to be sampled in each direction.

After plotting the MIL vectors a nine term equation of a [quadratic surface](http://mathworld.wolfram.com/QuadraticSurface.html) i.e. quadric  is solved with [least squares fitting](https://en.wikipedia.org/wiki/Least_squares). There are no guarantees about the type of the quadric, or whether it is real or imaginary. That is, the algorithm may sometimes fail to find an ellipsoid that fits the point cloud. Generally speaking, the more repetitions there are in in step 1 the more likely it is that en ellipsoid is found.

If an ellipsoid is found, then the degree of anisotropy (_dA_) is given by _1.0 - a / c_, where _a_ is the shortest and _c_ the longest radius of the ellipsoid. If the ellipsoid is close to sphere (_a ≈ c_), then the image is isotropic, and _dA_ close to _0.0_. If _c_ is much longer than _a_ then _dA ≈ 1.0_.

See
* Odgaard A (1997), _Three-dimensional methods for quantification of cancellous bone architecture_, Bone 20: 315-28, [DOI: 10.1016/S8756-3282(97)00007-0](http://dx.doi.org/10.1016/S8756-3282(97)00007-0)
* Harrigan TP, Mann RW (1984), Characterization of microstructural anisotropy in orthotropic materials using a second rank tensor, J Mater Sci 19: 761-767, [DOI: 10.1007/BF00540446](http://dx.doi.org/10.1007/BF00540446)

### Anisotropy
* Menu path: _Plugins>BoneJ>Anisotropy_
* Input paremeters
  - `ImgPlus<T> inputImage`
  - `Integer directions`
  - `Integer lines`
  - `Double samplingIncrement`
  - `long translations`
  - `boolean recommendedMin`
  - `boolean printRadii`
* Output parameters
  - `Table<DefaultColumn<String>, String> resultsTable`
* Calls 
  - [`MILPlane`](https://github.com/bonej-org/BoneJ2/blob/master/Modern/ops/src/main/java/org/bonej/ops/mil/MILPlane.java) in `org.bonej.bone-ops` (to be moved to `net.imagej.imagej-ops` or other fitting artefact)
  - [`Quadric`](https://github.com/imagej/imagej-ops/pull/570) in `net.imagej.imagej-ops`
  - [`QuadricToEllipsoid`](https://github.com/bonej-org/BoneJ2/blob/master/Modern/ops/src/main/java/org/bonej/ops/ellipsoid/QuadricToEllipsoid.java) in `org.bonej.bone-ops` (to be moved to `net.imagej.imagej-ops` or other fitting artefact)

###### Setup dialog
* Options
  + directions (Integer)
    - Label: _Directions_
    - Widget: _Spinner-box, min: 9_
      = Minimum comes from the minimum number of points needed to solve the quadric equation
    - Tooltip: _The number of times sampling is performed from different directions_
    - Optional (required = false), defaults to _2000_
    - Callback to enforce recommended minimum
  + lines (Integer)
    - Label: _Lines per dimension_
    - Widget: _Spinner-box, min: 1_
    - Tooltip: _How many sampling lines are projected in both 2D directions (this number squared)_
    - Optional (required = false), defaults to _100_
    - Callback to enforce recommended minimum
  + samplingIncrement (Double)
    - Label: _Sampling increment_
    - Widget: _Spinner-box, min: 0.01, step: 0.1_
    - Tooltip: _Distance between sampling points (in voxels)_
    - Optional (required = false), defaults to _1.0_
    - Callback to enforce recommended minimum
  + recommendedMin (boolean)
    - Label: _Recommended minimum_
    - Widget: _Check-box_
    - Tooltip: _Apply minimum recommended values to directions, lines, and increment_
    - Callback to enforce recommended minimum (default values as described above)
    - Not saved (persist = false)
    - Optional (required = false)
  + printRadii (boolean)
    - Label: _Show radii_
    - Widget: _Check-box_
    - Tooltip: _Show the radii of the fitted ellipsoid in the results_
    - Optional (required = false)
* Other
  + instruction (String)
    - Value: _"NB parameter values can affect results significantly"_
    - Visibility: _MESSAGE_ (non-interactive)

###### Messages
* If there's no image open
  - Show an error dialog 
  - Abort the run
* If the input image is not binary
  - Show an error dialog 
  - Abort the run
* If the input image doesn't have three spatial dimensions
  - Show an error dialog 
  - Abort the run
* If the image has anisotropic voxel size (calibration)
  - Show a warning dialog
  - Abort the run, if user clicks Cancel
* If there are less than 9 points (minimum needed for fitting)
  - Show an error dialog
  - Abort the run
* If the fitted quadric is not an ellipsoid
  - Show an error dialog
  - Abort the run

###### Results
* The degree of anisotropy and radii of fitted ellipsoid (if `printRadii = true`) for each sub-space in a table ([Shared Table](https://github.com/bonej-org/BoneJ2/wiki/Shared-table))

###### Differences from BoneJ1
* BoneJ1 draws the MIL lines in a sphere around random seed points. We suspect this produce less uniform sampling.
* The results of this `Anisotropy` do not stabilize, so it's not repeated automatically. However, the results vary less between runs than in BoneJ1.