This page documents technical specifications for the `IntertrabecularAngleWrapper` plugin. The tool can be used to study the geometry and morphology of trabecular bone. The functionality is based on the study by [Reznikov et al (2016)](http://dx.doi.org/10.1016/j.actbio.2016.08.040). The original code used in that study can be found [here](http://www.weizmann.ac.il/Structural_Biology/Weiner/ita-app).

First `IntertrabecularAngleWrapper` skeletonises the input image by calling the [Skeletonize3D](http://imagej.net/Skeletonize3D) plugin. Then it feeds the result to [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton), which creates an array of graphs (`Graph[]`) from the skeletons in the image. Each graph describes one skeleton. They consist of edges and vertices (or nodes). Each edge describes a branch in the skeleton and vertices the branching and end points. 

<img src="https://github.com/bonej-org/BoneJ2Wiki/blob/master/tpa2.png" width="400"/>

A vertex is made of _n_ points. That is, the `Vertex` class has an `ArrayList<Point>` member. Each 3D `Point` corresponds to a foreground voxel in the skeletonised image. In addition,  a `Vertex` lists the edges or branches connected to it. For example, a triple point `Vertex` has three branches.  

The `Edge` class contains two vertices: it's starting and end point. Between these points it has segments that are called _"slabs"_. They are voxels that have exactly two neighbours in their 27-neighbourhood. The slabs of an `Edge` are stored in an `ArrayList<Point>`. Please note that a very short `Edge` may not have any slabs, i.e. the `ArrayList` may be `null`. Such an `Edge` has only the end points. Another special case is a circular `Edge` where the start and end point is the same `Vertex`.

The wrapper chooses the largest `Graph` (most vertices) returned by `AnalyzeSkeleton_`. The graph is then pruned. Pruning removes all loop, parallel and short edges from the graph. Loop edges have the same start end endpoint. Parallel edges are redundant connections between vertices that are already linked by other edges. That is, if _v1_ and _v2_ have _n_ edges between them, pruning remove all but one of them. The distance between the endpoints of short edges are less than _m_, which is user defined. Short edges can be dead-ends, which don't lead to new sub-graphs. That is, they have exactly one end point that has only one branch - the edge itself. Dead-ends are removed from the graph. Short edges can also be deeper in the graph. In these cases the edge and its endpoints are removed, and a new vertex is placed in the middle of their coordinates. This new vertex connects to all of the edges previously connected to the removed endpoints. For example, if endpoint _v1_ connects to _a_, _b_ & _c_, and _v2_ to _d_, _b_, & _e_, and the length of _b < m_, then pruning results in vertex _v3_ which has branches _a_, _c_, _d_ and _e_.  

The pruning has several options: _iteration_, _clustering_ and _minimum length_. As mentioned before, _minimum length_ controls the length of edges preserved in the pruning. _Iteration_ controls if pruning performed again and again, until no more short edges remain. Each iteration can create new edges that are under the minimum length _m_. 

_Clustering_ controls how the pruning creates new vertices. If the option is _true_, then the algorithm starts from a certain vertex pair connected by a short edge, and then finds all vertices connected to them by short edges, before pruning and creating new a vertex. If _clustering_ is _false_, then a new vertex is created every time a short edge is found. Consider a "triangle" of vertices _v1_, _v2_ and _v3_, where _v1_ is connected to _v2_, _v2_ to _v3_ and _v3_ to _v1_. Clustering finds all three, and prunes them into a single new vertex _v4_ at their center. Non-clustered pruning finds the pair _v1_ and _v2_ first, and then creates _v4_ at their centre. Then it finds _v4_ and _v2_, and creates _v5_ etc. The order in which pairs are found is not guaranteed, and it may affect the results. The non-clustering option was included the guarantee that the results are comparable with Reznikov et al.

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

#### Future
* Usage reporting