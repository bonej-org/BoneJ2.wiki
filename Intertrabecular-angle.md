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
  - `ImagePlus inputImage` the image to be measured
  - `int minimumValance` minimum branches needed for a `Vertex` to be included in analysis
  - `int maximumValance` maximum branches needed for a `Vertex` to be included in analysis
* Output
  - None
* Calls
  - `Skeletonize3D_` in [`sc.fiji.Skeletonize3D_`](https://github.com/fiji/Skeletonize)
  - `AnalyzeSkeleton_` in [`sc.fiji.AnalyzeSkeleton_`](https://github.com/fiji/AnalyzeSkeleton)
  - `GraphPruning`, `VertexUtils` and `PointUtils` in [`sc.fiji.AnalyzeSkeleton_`](https://github.com/fiji/AnalyzeSkeleton) 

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