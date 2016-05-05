This page documents the technical specifications for the `TriplePointAnglesWrapper` plugin and `TriplePointAngles`  Op. 

The `TriplePointAngles` Op takes in graphs formed by `AnalyzeSkeleton_`from an image containing skeletons. It calculates the angles that form between the edges at triple points. A triple point in a graph is a vertex (node) where three edges meet (`Vertex.getBranches() == 3`). 

The angles can be measured from the opposite vertices of the edges at the triple point, or from the nth section of the edges. The measurement point can be moved, because if the edges are highly curved, measuring from the opposite vertices may give misleading results.

The `Vertex` objects used in this Op consists of three points. When measuring triple point angles, we use the centroids of vertices, i.e. the geometrical centre of these three points. Often the centroids don't align with the edges, which leads to errors when measuring from the nth edge point. This implementation - unlike BoneJ1 - aligns the centroids with the edges (by rounding each coordinate), which eliminates these errors. 

* [BoneJ1 source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/bonej/SkeletonAngles.java)
* [BoneJ1 documentation](http://bonej.org/triplepointangles)

#### TriplePointAngles Op
* A binary function Op (`Graph[]`, `Integer` -\> `ImmutableList<ImmutableList<TriplePoint>>`)
* The second input stands for the measurement mode (opposite vertex or nth edge point)
* Returns a list of graphs (skeletons) each containing a list of vertices (triple points) each containing its angles
* `TriplePoint` is an inner helper class of the Op
* Angles are in radians

###### Dependencies
* `com.google.common.collect.ImmutableList` from the `com.google.guava` package via Maven
* The `sc.fiji.AnalyzeSkeleton_` package via Maven. Contains `Graph`, `Vertex`, `Edge` etc.


#### TriplePointAnglesWrapper plugin
* Menu path: _Plugins>BoneJ>Triple point angles_
* Duplicates the input image so that Skeletonize3D doesn't overwrite it
* Converts the duplicate to 8-bit greyscale
* Runs the duplicate through the [Skeletonize3D](http://imagej.net/Skeletonize3D) and [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugins, and feeds the result to the Op

###### Setup dialog
* Options
  + Measurement mode (String)
     - Label: _Measure angle from_
     - Vertical radio button group: (_opposite vertex, nth edge point_)
  + Edge point (int, min = 0, persist = false)
     - Label: _measure from the nth point of the edges_
     - Slider
  + Show skeleton (boolean)
     - Label: Show skeleton
     - Checkbox
* Other
  + _Help_-button
     - Opens [http://bonej.org/triplepointangles](http://bonej.org/triplepointangles)

###### Messages
* If the input image is null
  + show an error dialog 
  + abort the run
  + log an error message
* If the input image cannot be converted to an `ImagePlus`
  + show an error dialog 
  + abort the run
* If input image does not have exactly two or three spatial dimensions
  + show an error dialog 
  + abort the run
* If _PlatformService_ cannot open the help page
  + show an error dialog 
  + abort the run
  + log an error message
* If the image couldn't be skeletonised (`Graph[]` == null)
  + show an error dialog 
  + abort the run

###### Results table
* Show all three angles of each triple point in each skeleton 
* Column headers "Skeleton #", "Triple point #", "α (rad)", "β (rad)", "γ (rad)"

***
#### Future
* Do we want to show the nth point option as an absolute int (measure 97th point), because we don't know 
how long the edges are? Would it be better to have a relative option, i.e. "measure from 10% along the length of the edge"?
* Edge point dialog option disabled, if measurement mode is not _nth edge point_