This page documents the BoneJ2 wrapper plugin of the [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugin written by Ignacio Arganda-Carreras. We wanted to create wrapper instead of just using the plugin directly for two reasons:
  1. Place _AnalyseSkeleton_ under the _Plugins>BoneJ_ menu entry
  2. Provide custom functionality

The wrapper will call the AnalyzeSkeleton plugin even though it still is very much in the ImageJ1 world. In the ideal case we would help @iarganda to convert the plugin into an Op, but currently we do not have the resources.

AnalyzeSkeleton analyses binary skeleton images. It counts the skeletons' junctions, triple and quadruple points and branches. It also measures the average and maximum length of the branches. Furthermore it creates an array of graphs which describe the structure of each skeleton in the image. See [Triple point angles](https://github.com/bonej-org/BoneJ2/wiki/Triple-point-angles) for more details.

* [BoneJ1 source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/doube/skeleton/AnalyzeSkeleton.java)
* [BoneJ1 documentation](http://bonej.org/analyseskeleton)

***

### AnalyseSkeletonWrapper
* Menu path: _Plugins>BoneJ>Analyse Skeleton_
* Inputs
  - `ImagePlus inputImage`
* Outputs
  - `Table<DefaultColumn<String>, String> resultsTable`
    + Label: _BoneJ results_
  - `DefaultGenericTable verboseTable`
    + Label: _Branch information_
  - `ImagePlus labelledSkeleton`
  - `ImagePlus shortestPaths`
* Calls
  - `Skeletonize3D_` in `sc.fiji.skeletonize3D`
  - `AnalyzeSkeleton_` in `sc.fiji.analyzeSkeleton`

###### Setup dialog
* Input parameters
  - `String pruneCycleMethod`
    + Which method is used to prune cycles in the skeleton
    + Label: _Prune cycle method_
    + Widget: _Drop-down list_
  - `boolean pruneEnds`
    + Prune very short edges with no slabs
    + Label: _Prune ends_
    + Widget: _Check box_
  - `boolean excludeRoi`
    + Exclude supplied ROI from pruning or not
    + Label: _Exclude ROI from pruning_
    + Widget: _Check box_
  - `boolean calculateShortestPath`
    + Label: _Calculate largest shortest path_

###### Messages
* If there is no image open
  + show an error dialog
  + abort the run
* If the input image is not 8-bit binary colour
  + show an error dialog
  + abort the run
* If the image was skeletonised
  + show an info dialog
* If the input image contained no skeletons (`AnalyzeSkeleton_.getGraphs() == null`)
  + show an info dialog

###### Results
* The AnalyzeSkeleton plugin will take care of showing the results

###### Differences from BoneJ1
* `AnalyzeSkeleton_` is included via Maven instead of packaging it in `org.bonej.*`
* Settings persist
* Modern AnalyzeSkeleton_ provides more options
* Doesn't expect a skeletonised image any more. Any 8-bit binary will do
  + Shows an info dialog if input image was skeletonised
  + Shows an error if the image contained no skeletons
* Supports hyper stacks

***
##### Future
* Add usage reporting
* Write user documentation
* Make the `Graphs[]` an output `@Parameter`

##### Notes
* Added a [pull request](https://github.com/fiji/AnalyzeSkeleton/pull/5) to add settings persistence to `AnalyzeSkeleton_`