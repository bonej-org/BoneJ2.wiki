This page documents the technical specifications for the `TriplePointAnglesWrapper` plugin and `TriplePointAngles`  Op. 

First the wrapper skeletonises the input image by calling the [Skeletonize3D](http://imagej.net/Skeletonize3D) plugin. Then it feeds the result to [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton), which creates an array of graphs from the skeletons in the image. Each graph describes one skeleton. They consist of edges and vertices (or nodes). Each edge describes a branch in the skeleton and vertices the branching and end points. 

<img src="https://github.com/bonej-org/BoneJ2Wiki/blob/master/tpa2.png" width="400"/>

A vertex is made of _n_ points. That is, the `Vertex` class has an `ArrayList<Point>` member. The `Point` class is 3D and also a part of the `AnalyzeSkeleton_` package. A vertex also lists the edges connected to it.

The `Edge` class contains two vertices: it's starting and end point. Between these points it has segments that are called _"slabs"_. This is to emphasise that these segments have neighbours - they are not the end points of skeleton branches. The slabs of an `Edge` is an `ArrayList<Point>`. Please note that a very short `Edge` may not have any slabs, i.e. the `ArrayList` may be `null`. Such an `Edge` has only the end points. Another special case is a circular `Edge` where the start and end point is the same `Vertex`.

Once `AnalyzeSkeleton_`
The `TriplePointAngles` Op takes in the array graphs formed by . This array can be accessed by the  It calculates the angles that form between the edges at triple points. A triple point in a graph is a vertex (node) where three edges meet (`Vertex.getBranches() == 3`). 

The angles can be measured from the opposite vertices of the edges at the triple point, or from the nth section of the edges. The measurement point can be moved, because if the edges are highly curved, measuring from the opposite vertices may give misleading results.

The `Vertex` objects used in this Op consists of three points. When measuring triple point angles, we use the centroids of vertices, i.e. the geometrical centre of these three points. Often the centroids don't align with the edges, which leads to errors when measuring from the nth edge point. This implementation - unlike BoneJ1 - aligns the centroids with the edges (by rounding each coordinate), which eliminates these errors. 

* [BoneJ1 source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/bonej/SkeletonAngles.java)
* [BoneJ1 documentation](http://bonej.org/triplepointangles)

#### TriplePointAngles Op
* A binary function Op (`Graph[]`, `Integer` -\> `List<List<TriplePoint>>`)
* The second input stands for the measurement mode (opposite vertex or nth edge point)
* Returns a list of graphs (skeletons) each containing a list of vertices (triple points) each containing its angles
* `TriplePoint` is an inner helper class of the Op
* Angles are in radians

###### Dependencies
* The `sc.fiji.AnalyzeSkeleton_` package via Maven. Contains `Graph`, `Vertex`, `Edge` etc.


#### TriplePointAnglesWrapper plugin
* Menu path: _Plugins>BoneJ>Triple point angles_
* Duplicates the input image so that Skeletonize3D doesn't overwrite it
* Runs the duplicate through the [Skeletonize3D](http://imagej.net/Skeletonize3D) and [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugins, and feeds the result to the Op

###### Setup dialog
* Options
  + Measurement mode (String)
     - Label: _Measurement mode_
     - Tooltip: _Where to measure the triple point angles_
     - Widget: Vertical radio button group: (_Opposite vertex, Edge point_)
  + Edge point (int, min = 0, persist = false)
     - Label: _Edge point #_
     - Tooltip: _Ordinal of the edge point used for measuring_
     - Widget: Slider
* Other
  + _Help_-button
     - Tooltip: _Open help web page_

###### Messages
* If the input image is null
  + show an error dialog 
  + abort the run
* If the input image is not 8-bit binary colour
  + show an error dialog
  + abort the run
* If the image was skeletonised
  + show an info dialog
* If the image couldn't be skeletonised (`Graph[]` == null)
  + show an error dialog 
  + abort the run
* If the skeleton contains triple points with circular edges
  + show a warning dialog
* If _PlatformService_ cannot open the help page
  + show an error dialog 
  + log an error message

###### Results table
* Show all three angles of each triple point in each skeleton 
* Column headers "Skeleton #", "Triple point #", "α (rad)", "β (rad)", "γ (rad)"

###### Differences from BoneJ1
* Settings persist
* Angle results change because
  + Non triple point vertices aren't included (no `null` results)
  + Shows `NaN` angles as `N/A` in the results table
  + Bug fix in angle trigonometry
  + Bug fix with very short edges (no slabs) 
  + "Skeleton #" and "Triple point #" start from 1
* Doesn't expect a skeletonised image any more. Any 8-bit binary will do
  + Shows an info dialog if input image was skeletonised
  + Shows an error if the image contained no skeletons

***
#### Future
* Do we want to show the nth point option as an absolute int (measure 97th point), because we don't know 
how long the edges are? Would it be better to have a relative option, i.e. "measure from 10% along the length of the edge"?
* Edge point dialog option disabled, if measurement mode is not _nth edge point_
* Write user documentation
* Add usage reporting
* Generalise to Nth point angles (an option to choose, single, tuple, triple... all valences)