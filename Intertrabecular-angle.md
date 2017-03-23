This page documents the technical specifications for the `IntertrabecularAngleWrapper` plugin and the underlying `VertexValenceSorter` and `NPointAngles` op. The functionality is based on the study by [Reznikov et al (2016)](http://dx.doi.org/10.1016/j.actbio.2016.08.040). The original code used in that study can be found [here](http://www.weizmann.ac.il/Structural_Biology/Weiner/ita-app).

### IntertrabecularAngleWrapper
* Menu path: _Plugins>BoneJ>Inter-trabecular Angle_
* Duplicates the input image so that it doesn't get overwritten
* Input
  - `ImagePlus inputImage` the image to be measured
  - `String measurementMode` how to measure angles
  - `int edgePoint` measurement point in the nth point mode
* Output
  - None
* Calls
  - `Skeletonize3D_` in `sc.fiji.skeletonize3D`
  - `AnalyzeSkeleton_` in `sc.fiji.analyzeSkeleton`
  - `VertexValenceSorter` in `org.bonej.ops`
  - `NPointAngles` in `org.bonej.ops`

###### Setup dialog
* Options
  + Minimum valence (int)
     - Label:  _Minimum valence_
     - Widget: _Slider, min: 3, max: 10, step: 1_
     - Tooltip: _Minimum number of outgoing branches needed for a trabecular node to be included in analysis_
     - Callback to check that minimum valence <= maximum valence
  + Maximum valence (int)
     - Label:  _Maximum valence_
     - Widget: _Slider, min: 3, max: 10, step: 1_
     - Tooltip: _Maximum number of outgoing branches needed for a trabecular node to be included in analysis_     
     - Callback to check that minimum valence <= maximum valence
  + Trabecular pruning length (int)
     - Label: _Trabecular pruning length_
     - Widget: _Spinner-box, min:0, default 0_
     - Tooltip: _Edges containing less or equal number of pixels than the trabecular pruning length will be merged into one node_
     - Defaults to 0
  + Measurement mode (String)
     - Label: _Measurement mode_
     - Tooltip: _Where to measure the triple point angles_
     - Widget: Vertical radio button group: (_Opposite vertex, Edge point_)
  + Edge point (int)
     - Label: _Edge point #_
     - Tooltip: _Ordinal of the edge point used for measuring_
     - Widget: Slider
     - Setting doesn't persist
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

###### Results
* Show all three angles of each triple point in each skeleton 
* Column headers "Skeleton #", "Triple point #", "α (rad)", "β (rad)", "γ (rad)"

###### Differences from BoneJ1
* Did not exist in BoneJ1

### VertexValenceSorter Op
* Location [`org.bonej.ops`](https://github.com/bonej-org/BoneJ2/tree/master/Modern/ops/src/main/java/org/bonej/ops)
* A binary function Op
* Inputs
  - `Graph graph` - a graph from `AnalyzeSkeleton_`
  - `Pair<Integer, Integer>` - The range of valences of interest
* Outputs
  - `Map<Integer, List<Vertex>>>` - a map from a key (the valence) to the list of vertices with that valence.
* Sorts the vertices in a graph by their valence

### NPointAngles Op
* Location [`org.bonej.ops`](https://github.com/bonej-org/BoneJ2/tree/master/Modern/ops/src/main/java/org/bonej/ops)
* A binary function Op
* Inputs
  - `Map<Integer, List<Vertex>>>` - a map from a key (the valence) to the list of vertices with that valence.
  - `Integer measurementPoint` - if `-1` use vertex-to-vertex, else use the value for nth point measurement mode
* Outputs
  - `Map<List<NPoint>>` - a map from a key (the valence) to a list of NPoints (See [below](https://github.com/bonej-org/BoneJ2/wiki/Intertrabecular-angle#npoint-class)). 
* Calculates angles in radians


### NPoint class

