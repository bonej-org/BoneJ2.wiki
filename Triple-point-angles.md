This page documents the technical specifications for the `TriplePointAnglesWrapper` plugin and `TriplePointAngles`  Op. 

First the wrapper skeletonises the input image by calling the [Skeletonize3D](http://imagej.net/Skeletonize3D) plugin. Then it feeds the result to [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton), which creates an array of graphs from the skeletons in the image. Each graph describes one skeleton. They consist of edges and vertices (or nodes). Each edge describes a branch in the skeleton and vertices the branching and end points. 

<img src="https://github.com/bonej-org/BoneJ2Wiki/blob/master/tpa2.png" width="400"/>

A vertex is made of _n_ points. That is, the `Vertex` class has an `ArrayList<Point>` member. Each `Point` corresponds to a foreground voxel in the skeletonised image. The `Point` class is 3D and also a part of the `AnalyzeSkeleton_` package. In addition,  a `Vertex` lists the edges or branches connected to it. For example, a triple point `Vertex` has three branches.  

The `Edge` class contains two vertices: it's starting and end point. Between these points it has segments that are called _"slabs"_. They are voxels that have exactly two neighbours in their 27-neighbourhood. The slabs of an `Edge` are stored in an `ArrayList<Point>`. Please note that a very short `Edge` may not have any slabs, i.e. the `ArrayList` may be `null`. Such an `Edge` has only the end points. Another special case is a circular `Edge` where the start and end point is the same `Vertex`.

Once `AnalyzeSkeleton_` has formed the graphs, the wrapper passes them to the `TriplePointAngles` op. It selects every triple point `Vertex` from every skeleton, and calculates the angles between their branches. Triple point vertices can be selected with the conditional `Vertex.getBranches() == 3`. The angles are measured at the meeting point of the branches, i.e. the triple point vertex. The problem here is that a `Vertex` consists of multiple points - which one should be used? We use an approach where we calculate the centroid of the points, i.e. their geometrical centre point. Unfortunately this may lead to small measurement errors, since the centroid can have non-integer co-ordinates. Actual `Point` objects (voxels) always have integer coordinates, because they are on the "voxel grid". 

The `TriplePointAngles` op supports two different methods of measuring the angles: "opposite vertex" or "nth edge point". The former measures the angle between the centroids of the end vertices of edges at the centroid of the start vertex. The latter measures the angle between the _nth_ slabs of edges. It may give more accurate results if the edges are highly curved. If an edge has less than _n_ slabs, the last one is used. In the case it has none, the end vertex is used.

* [BoneJ1 source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/bonej/SkeletonAngles.java)
* [BoneJ1 documentation](http://bonej.org/triplepointangles)

***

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

###### Dependencies
* The `sc.fiji.AnalyzeSkeleton_` and `sc.fiji.Skeletonize3D_` packages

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
* Generalise to Nth point angles (an option to choose double, triple, quadruple... n points). If a `Vertex` has _n_ angles then the number of calculations needed for determining the angles is [_n(n-1)/2_](http://mathworld.wolfram.com/CompleteGraph.html)