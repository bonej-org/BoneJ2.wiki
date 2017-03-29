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
     - Widget: Slider, min:1, default 1_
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
  + this check is necessary as skeletonise crashes if condition is not met
* If the image was skeletonised
  + show an info dialog
* If the image couldn't be skeletonised (`Graph[]` == null)
  + show an error dialog 
  + abort the run
* If the skeleton contains triple points with circular edges
  + show a warning dialog
  + this warning helps explain any Inf values found in the results

###### Results
* A table with the valence as a heading followed by all angles around vertices with that valence. Appropriate for export via copy-paste or to csv for further analysis.

###### Differences from BoneJ1
* Did not exist per se in BoneJ1, but is a generalisation of TriplePointAngles
* If measurementMode exceeds number of slabs in an edge, it now takes the opposite or end vertex (and not the last slab, as previously in TriplePointAngles).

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

`NPoint` is a helper class for the [`NPointAngles Op`](https://github.com/bonej-org/BoneJ2/wiki/Intertrabecular-angle#npointangles-op). It contains a vertex from an `AnalyzeSkeleton_` graph and a list of `VectorsAngle`s. `VectorAngle` is a small helper class containing two vectors and the angle between them, keeping them consistent at all times.