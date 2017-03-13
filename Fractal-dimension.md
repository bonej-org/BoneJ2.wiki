This plugin estimates the fractal dimension of a binary image by applying the interval-counting algorithm. Intervals of diminishing size are scanned over the image and the number of intervals of each size containing foreground is counted. As the interval size decreases, the proportion of foreground increases in a fractal structure.

* [BoneJ1 documentation](http://bonej.org/fractal)
* [BoneJ1 source](https://github.com/bonej-org/bonej/blob/master/src/org/doube/bonej/FractalBoxCounter.java)

###Fractal dimension
* Menu path: _Plugins>BoneJ>Fractal dimension_
* Input paremeters
  - ImgPlus<T> inputImage
* Output parameters
  - none
* Calls 
  - FractalDimensionsOp

######Setup dialog
* No setup dialog

######Messages
* If there's no image open
  - Show an error dialog 
  - Abort the run
* If the input image is not binary
  - Show an error dialog 
  - Abort the run

######Results
* _log(n)_ v. _-log(m)_, where _n = number of boxes sampled before foreground was found_, and _m = size of the boxes_
  - Displayed as CSV in a text window

######Differences from BoneJ1
* Supports hyper-stacks (channels and frames processed as 3D sub-spaces)

###FractalsDimensionsOp
* A unary function op
* Inputs
  * ```RandomAccessibleInterval<B extends BooleanType<B>>```
* Outputs ```List<ValuePair<Double, Double>>```

####Future
* User documentation
* Usage reporting
* Since there's no setup dialog, where to put the _Help_-button? How to provide the help?
* [Library](http://commons.apache.org/proper/commons-math/userguide/fitting.html) for finding linear regression line of _log(n) / log(m)_, i.e. fractal dimension. Use ```ij.measure.CurveFitter``` still, or maybe new Op?
* Plotting graphs from results