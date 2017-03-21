This plugin estimates the fractal dimension of the surface or outline a binary image by applying an interval-counting algorithm. The outline of the image is created by removing all the elements whose each neighbour
is foreground (a neighbourhood in 2D is 8-connected and 3D 26-connected). In the counting algorithm intervals of diminishing size are scanned over the image and the number of intervals of each size containing foreground is counted. As the interval size decreases, the proportion of foreground increases in a fractal structure.

* [BoneJ1 documentation](http://bonej.org/fractal)
* [BoneJ1 source](https://github.com/bonej-org/bonej/blob/master/src/org/doube/bonej/FractalBoxCounter.java)

### Fractal dimension
* Menu path: _Plugins>BoneJ>Fractal dimension_
* Input paremeters
  - ImgPlus<T> inputImage
* Output parameters
  - none
* Calls 
  - FractalDimensionsOp

###### Setup dialog
* Input parameters
  - ```boolean autoParameters```
    + Label: _Automatic parameters_
    + Tool tip: _Let the computer decide box sizes and scaling_
    + Callback to show parameter values in ```autovalues```
  - ```String autovalues```
    + visibility = ItemVisibility.MESSAGE
  - ```double startBoxSize```*
    + Label: _Starting box size_
    + Tool tip: _The relative size of the sampling box in the first iteration_
    + Widget: _Slider, min: 0.0, max: 1.0, step: 1.0_
    + Callback to check that ```smallestBoxSize <= startBoxSize```
  - ```double smallestBoxSize```*
    + Label: _Smallest box size_
    + Tool tip: _Sampling box size where algorithm stops if no foreground is found_
    + Widget: _Slider, min: 0.0, max: 1.0, step: 1.0_
    + Callback to check that ```smallestBoxSize <= startBoxSize```
  - ```double scaleFactor```
    + Label: _Box scale factor_
    + Tool tip: _The factor used to multiply box on each iteration_
    + Widget: _Slider, min: 0.0, max: 1.0, step: 0.01_
  - ```int translations```
    + Label: _Box translations_
    + Tool tip: _How many times sampling box is moved and applied before scaling down_
    + Widget: _Slider, min: 0.0, step: 1_

\* Using relative values, because it's easier than setting slider max values to image dimensions. Also, this way values can be saved
* Other
  - _Help_
    + Tooltip: _Open help web page_
    + Widget: _Button_

###### Messages
* If there's no image open
  - Show an error dialog 
  - Abort the run
* If the input image is not binary
  - Show an error dialog 
  - Abort the run

###### Results
* Prints the output of ```FractalDimensionsOp``` in the ResultTable
  - Each channel / frame of a hyperstack is reported separately

###### Differences from BoneJ1
* Supports hyper-stacks (channels and frames processed as 3D sub-spaces)

### OutlineOp
* Reduces the image to it's outline, i.e. it removes the elements which have only foreground neighbours
* A [UnaryHybridCFI](http://javadoc.imagej.net/ImageJ/net/imagej/ops/special/hybrid/UnaryHybridCFI.html) op
* Inputs
  - `RandomAccessibleInterval<B extends BooleanType<B>> interval`
* Outputs 
  - `RandomAccessibleInterval<BitType> outline`

### ForegroundIntervalCountingOp
* Scans intervals of diminishing size over the given space. Counts the number of intervals of each size containing foreground. As the size decreases, the proportion of intervals containing foreground increases in a fractal structure. Can be used to estimate fractal dimension.
* Inputs
  - ```RandomAccessibleInterval<B extends BooleanType<B>> space```
  - `Integer minIntervalSize`
  - `Integer maxIntervalSize`
  - `Double scalingFactor`
* Outputs ```List<ValuePair<DoubleType, DoubleType>>```
  - A list of _(log(n), -log(m))_ value pairs, where _n = number of intervals sampled before foreground was found_, and _m = minimum size of the intervals reached_
* Returns a ```DoubleType``` ```Pair``` instead of ```Double``` since the former is mutable, and can thus be chained with other ops

#### Future
* User documentation
* Usage reporting
* Since there's no setup dialog, where to put the _Help_-button? How to provide the help?
* [Library](http://commons.apache.org/proper/commons-math/userguide/fitting.html) for finding linear regression line of _log(n) / log(m)_, i.e. fractal dimension. Use ```ij.measure.CurveFitter``` still, or maybe new Op?
* Plotting graphs from results