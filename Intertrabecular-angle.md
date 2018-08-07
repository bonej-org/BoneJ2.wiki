This page documents technical specifications for the `IntertrabecularAngleWrapper` plugin. The tool can be used to study the geometry and morphology of trabecular bone. The functionality is based on the study by [Reznikov et al (2016)](http://dx.doi.org/10.1016/j.actbio.2016.08.040). The original code used in that study can be found [here](http://www.weizmann.ac.il/Structural_Biology/Weiner/ita-app).

First `IntertrabecularAngleWrapper` skeletonises the input image by calling the [Skeletonize3D](http://imagej.net/Skeletonize3D) plugin. Then it feeds the result to [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton), which creates an array of graphs from the skeletons in the image. Each graph describes one skeleton. They consist of edges and vertices (or nodes). Each edge describes a branch in the skeleton and vertices the branching and end points. 

<img src="https://github.com/bonej-org/BoneJ2Wiki/blob/master/tpa2.png" width="400"/>

A vertex is made of _n_ points. That is, the `Vertex` class has an `ArrayList<Point>` member. Each 3D `Point` corresponds to a foreground voxel in the skeletonised image. In addition,  a `Vertex` lists the edges or branches connected to it. For example, a triple point `Vertex` has three branches.  

The `Edge` class contains two vertices: it's starting and end point. Between these points it has segments that are called _"slabs"_. They are voxels that have exactly two neighbours in their 27-neighbourhood. The slabs of an `Edge` are stored in an `ArrayList<Point>`. Please note that a very short `Edge` may not have any slabs, i.e. the `ArrayList` may be `null`. Such an `Edge` has only the end points. Another special case is a circular `Edge` where the start and end point is the same `Vertex`.

The wrapper chooses the largest graph returned by `AnalyzeSkeleton_` for processing. It calls... 

### IntertrabecularAngleWrapper
* Menu path: _Plugins>BoneJ>Inter-trabecular Angle_
* Duplicates the input image so that it doesn't get overwritten
* Input
  - `ImagePlus inputImage`
  - `int minimumValance`
  - `int maximumValance`
  - `int minimumTrabecularLength`
  - `int marginCutOff`
  - `boolean iteratePruning`
  - `boolean useClusters`
  - `boolean printCentroids`
  - `boolean printCulledEdgePercentages`
* Output
  - `Table<DefaultColumn<String>, String> anglesTable`
  - `ResultsTable centroidTable`
  - `ResultsTable culledEdgePercentagesTable`
* Calls
  - `Skeletonize3D_` in [`sc.fiji.Skeletonize3D_`](https://github.com/fiji/Skeletonize3D/tree/master/src/main/java/sc/fiji/skeletonize3D)
  - `AnalyzeSkeleton_` in [`sc.fiji.AnalyzeSkeleton_`](https://github.com/fiji/AnalyzeSkeleton/tree/master/src/main/java/sc/fiji/analyzeSkeleton)
  - [`GraphPruning`](https://github.com/fiji/AnalyzeSkeleton/blob/master/src/main/java/sc/fiji/analyzeSkeleton/ita/GraphPruning.java), [`VertexUtils`](https://github.com/fiji/AnalyzeSkeleton/blob/master/src/main/java/sc/fiji/analyzeSkeleton/ita/VertexUtils.java) and [`PointUtils`](https://github.com/fiji/AnalyzeSkeleton/blob/master/src/main/java/sc/fiji/analyzeSkeleton/ita/PointUtils.java) in `sc.fiji.AnalyzeSkeleton_`

###### Setup dialog
* Options
  + Minimum valence (int)
     - Label:  _Minimum valence_
     - Widget: _Slider, min: 3, max: 50, step: 1_
       = Theoretically there's no maximum valence, but to keep the slider usable, we set it at 50
     - Tooltip: _Minimum number of outgoing branches needed for a trabecular node to be included in analysis_
     - Callback to check that minimum valence <= maximum valence
  + Maximum valence (int)
     - Label:  _Maximum valence_
     - Widget: _Slider, min: 3, max: 50, step: 1_
       = Theoretically there's no maximum valence, but to keep the slider usable, we set it at 50
     - Tooltip: _Maximum number of outgoing branches needed for a trabecular node to be included in analysis_     
     - Callback to check that minimum valence <= maximum valence
  + Minimum trabecular length (int)
     - Label: _Minimum trabecular length (px)_
     - Widget: _Spinner-box, min:0, default 0, step: 1_
     - Tooltip: _Minimum length for a trabecula to be kept from being fused into a node_
     - Defaults to 0
     - Value not saved (persist = false), because _Real length_
     - NB measures the distance from end-point to end-point (euclidean distance). Does not sum the length of all the slabs in an `Edge`.
  + Margin (int)
     - Label: _Margin (px)_
     - Widget: _Spinner-box, min:0, default 0, step: 1_
     - Tooltip: _Nodes with centroids closer than this value to any image boundary will not be included in results_
  + Iterate pruning (boolean)
    - Label: _Iterate pruning_
    - Widget: _Checkbox_
    - Tooltip: _If true, iterates pruning as long as short edges remain. If false, pruning stops after a single pass_
  + Use clusters (boolean)
    - Label: _Use clusters_
    - Widget: _Checkbox_
    - Tooltip: _If true, considers connected components together as a cluster, otherwise only looks at single short edges (order-dependent!)_
  + Print centroids (boolean)
    - Label: _Print centroids_
    - Widget: _Checkbox_
    - Tooltip: _Print the centroids of vertices at either end of each edge_
  + Print culled edge percentages
    - Label: _Print % culled edges_
    - Widget: _Checkbox_
    - Tooltip: _Print the percentage of each of the type of edges that were culled after calling analyseSkeleton_
* Other
  + Real length
    - Label: _Calibrated minimum length_
    - visibility: _MESSAGE_ (non-interactive)
    - Shows _Minimum trabecular length_ in the calibrated units of the input image

###### Messages
* If the input image is null
  + show an error dialog 
  + abort the run
* If the input image is not 8-bit binary colour
  + show an error dialog
  + abort the run
  + this check is necessary as skeletonise crashes if condition is not met
* If the input image has channels
  + show an error dialog
  + abort the run
* If the input image has time frames
  + show an error dialog
  + abort the run
* If the image has anisotropic voxel size 
  + show a warning dialog
  + abort the run, if user clicks `Cancel`
* If the image was skeletonised
  + show an info dialog
* If the image couldn't be skeletonised (`Graph[] == null`)
  + show an error dialog 
  + abort the run
* If the image contains more than one skeleton (`Graph[].length > 1`)
  + show an info dialog (only largest graph is analyzed)
* If the skeleton contains triple points with circular edges
  + show a warning dialog
  + this warning helps explain any Inf values found in the results

###### Results
* Intertrabecular angles (shared table) 
  - All the angles (rad) between branches sorted into columns _3_, _4_, _5_... by junction valence. Appropriate for export via copy-paste or to csv for further analysis.
* Centroid table
  - An additional table of the centroid coordinates of all the nodes processed
* Culled edge percentages table
  - An additional table that lists the percentages of different types of edges (loops, dead-ends...) pruned from the `Graph` in the analysis.

###### Differences from BoneJ1
* Did not exist BoneJ1. This tool generalizes the idea of [TriplePointAngles](http://bonej.org/triplepointangles), and adds further tools to eliminate artefacts from the skeleton graph.