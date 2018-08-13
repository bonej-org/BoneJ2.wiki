This plugin estimates the fractal dimension of the outline of a binary image by applying a box-counting algorithm. The outline of an image is created by only keeping voxels, which have at least one background neighbour (a neighbourhood in 2D is 8-connected and 3D 26-connected). The operation "hollows" objects so to speak.

In the box-counting algorithm grids of diminishing size are scanned over the image, and the number of boxes containing foreground is counted at each step. As the box size decreases exponentially, and the grid becomes finer, the proportion of foreground boxes increases in a fractal structure. The algorithm also provides an option to move the grid to find one that best fits the image. The best fitting grid covers the objects in the image with the least amount of boxes. See (Wikipedia)[https://en.wikipedia.org/wiki/Box_counting] for further details. Essentially BoneJ _Fractal dimension_ uses a fixed grid scan, where the grid is moved to find optimal covering. The user can decide the starting box size _a_, smallest box size _b_, scaling factor _m_ and number of translations _t_ used to find optimal covering. On the first iteration, the box size _s_ equals _a_. After each step _s_ is divided by _m_. The algorithm continues until _s <= b_. At each step the boxes are moved _t_ times.

The box counting algorithm produces a set of _(log(n), -log(m))_ points, where _n = number of boxes with foreground_, and _m = box size_. The points are then passed to a curve-fitting algorithm, which returns the slope of the linear function which describes them (regression fit). The coefficient of the slope is the fractal dimension. 

* Based on the implementation of: [Per Christian Henden & Jens Bache-Wiig](http://www.pvv.org/~perchrh/imagej/fractal.html)

### Fractal dimension
* Menu path: _Plugins>BoneJ>Fractal dimension_
* Input paremeters
  - `ImgPlus<T> inputImage`
  - `long startBoxSize`
  - `long smallestBoxSize`
  - `double scaleFactor`
  - `long translations`
  - `boolean autoParam`
  - `boolean showPoints`
* Output parameters
  - `Table<DefaultColumn<String>, String> resultsTable`
  - `List<GenericTable> subspaceTables`
* Calls 
  - [`Outline`](https://github.com/imagej/imagej-ops/blob/master/src/main/java/net/imagej/ops/morphology/outline/Outline.java) in `net.imagej.imagej-ops`
  - [`BoxCount`](https://github.com/imagej/imagej-ops/blob/master/src/main/java/net/imagej/ops/topology/BoxCount.java) in `net.imagej.imagej-ops` 

###### Setup dialog
* Options
  - `long startBoxSize`
    + Label: _Starting box size (px)_
    + Tool tip: _The size of the sampling boxes in the first iteration_
    + Widget: _Spin box, min: 1, step: 1_
    + Callback to check that `smallestBoxSize <= startBoxSize`
  - `long smallestBoxSize`
    + Label: _Smallest box size (px)_
    + Tool tip: _Sampling box size in pixels where algorithm stops_
    + Widget: _Spin box, min: 1, step: 1_
    + Callback to check that ```smallestBoxSize <= startBoxSize```
  - ```double scaleFactor```
    + Label: _Box scaling factor_
    + Tool tip: _The scale down factor of the box size after each step_
    + Widget: _Spin box, min: 1.001, step: 0.01, default: 1.2_
    + Callback to enforce auto parameters 
  - ```long translations```
    + Label: _Grid translations_
    + Tool tip: _How many times box grid is moved to find the best fit_
    + Widget: _Slider, min: 0_
    + Required: _false_
  - ```boolean autoParameters```
    + Label: _Automatic parameters_
    + Tool tip: _Let the computer decide box sizes and scaling_
    + Callback to set `startBoxSize`, `smallestBoxSize` and `scaleFactor` to automatic values
    + If true, box sizes and scale factor are set to predetermined values based on image size.
    + `persist: false` - there's no way the enforce automatic values on the saved parameters. This is because parameter initializers happen too early: the saved parameter values are loaded after them. Validaters happen too late: after the dialogue has been closed. Thus we make the user click the checkbox, which activates a callback that sets the parameters to the autovalues in the dialogue.
    + Required: _false_
  - `boolean showPoints`
    + Label: _Show points_
    + Tool tip: _Show (log(size), -log(count)) points_
    + Required: _false_  
* Other
  - `String translationInfo`
    + Value: _NB: translations affect runtime significantly_
    + Visibility: _MESSAGE_ (non-interactive)

###### Messages
* If there's no image open
  - Show an error dialog 
  - Abort the run
* If the input image is not binary
  - Show an error dialog 
  - Abort the run

###### Results
* Fractal dimension ([Shared table](https://github.com/bonej-org/BoneJ2/wiki/Shared-table))
  - Lists `Fractal dimension` and (`R²`)[https://en.wikipedia.org/wiki/Coefficient_of_determination] measures for each 3D subspace of the input image.
    + R² is the coefficient of determination of the line fitted to the _(log(n), -log(m))_ points
* _(log(n), -log(m))_ point tables
  - Prints (log(foreground), -log(box size)) values for each 3D subspace

###### Differences from BoneJ1
* Option to set box sizes and scaling
* Option to find the best fitting grid (translations)
* Supports any n-dimensional image (hyperspace - e.g. channels and frames - processed as 3D sub-spaces)
* If your image has an inverted LUT, flip it back to normal. Otherwise foreground is interpreted as background!

#### Future
* User documentation
* Usage reporting
* Plotting graphs from results
* Show _log(n) / log(m)_ as CSV text