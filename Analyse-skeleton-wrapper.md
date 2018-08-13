This page documents the BoneJ2 wrapper plug-in of the [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugin written by Ignacio Arganda-Carreras. We wanted to create wrapper instead of just using the plug-in directly for the following reasons:
  1. Place _AnalyseSkeleton_ under the _Plugins>BoneJ_ menu entry
  2. Additional validation of inputs
  3. More information shown to the user
  4. Modern API wrapping for a legacy plug-in
  5. Easier to call another implementation, if and when an Op based version of `AnalyzeSkeleton_` is implemented.

The wrapper calls the `AnalyzeSkeleton_` plug-in even though it still is very much in the ImageJ1 world. In the ideal case we would help @iarganda to convert the plug-in into an Op, but currently we do not have the resources.

`AnalyzeSkeleton_` analyses binary skeleton images. It counts the skeletons' junctions, triple and quadruple points and branches. It also measures the average and maximum length of the branches. Furthermore it creates an array of graphs which describe the structure of each skeleton in the image. See the [wiki page](http://imagej.net/AnalyzeSkeleton) of `AnalyzeSkeleton_` or [Intertrabecular angles](https://github.com/bonej-org/BoneJ2/wiki/Intertrabecular-angle) for more details.

### AnalyseSkeletonWrapper
* Menu path: _Plugins>BoneJ>Analyse Skeleton_
* Duplicates the input image so that it doesn't get overwritten
* Inputs
  - `ImagePlus inputImage`
  - `String pruneCycleMethod`
  - `boolean pruneEnds`
  - `boolean excludeRoi`
  - `boolean calculateShortestPath`
  - `boolean verbose`
  - `boolean displaySkeletons`
* Outputs
  - `Table<DefaultColumn<String>, String> resultsTable` ([SharedTable](https://github.com/bonej-org/BoneJ2/wiki/Shared-table))
  - `DefaultGenericTable verboseTable`
  - `ImagePlus labelledSkeleton`
  - `ImagePlus shortestPaths`
* Calls
  - [`sc.fiji.Skeletonize3D_`](https://github.com/fiji/Skeletonize3D/tree/master/src/main/java/sc/fiji/skeletonize3D)
    + Minimum version `2.1.0`
  - [`sc.fiji.AnalyzeSkeleton_`](https://github.com/fiji/AnalyzeSkeleton/tree/master/src/main/java/sc/fiji/analyzeSkeleton)

###### Setup dialog
* Options
  - `String pruneCycleMethod`
    + Label: _Prune cycle method_
    + Description: _Which method is used to prune cycles in the skeleton graph_
    + Widget: _Drop-down list_
      - Choices: _None_, _Shortest branch_, _Lowest intensity voxel_, _Lowest intensity branch_
    + Optional (`required = false`)
  - `boolean pruneEnds`
    + Label: _Prune ends_
    + Description: _Prune very short edges with no slabs_ 
    + Widget: _Check-box_
    + Optional (`required = false`)
  - `boolean excludeRoi`
    + Label: _Exclude ROI from pruning_
    + Description: _Exclude the current selection from pruning_
    + Widget: _Check box_
    + Optional (`required = false`)
  - `boolean calculateShortestPath`
    + Label: _Calculate largest shortest paths_
    + Description: _Calculate and display the largest shortest skeleton paths_
    + Widget: _Check box_
    + Optional (`required = false`)
  - `boolean verbose`
    + Label: _Show detailed info_
    + Description: _Show detailed branch info in an additional table_
    + Widget: _Check box_
    + Optional (`required = false`)
  - `boolean displaySkeletons`
    + Label: _Display the labelled skeletons_
    + Description: _Show skeleton images labelled with their IDs_ 
    + Widget: _Check box_
    + Optional (`required = false`)
* Other
  - `String loopSection`
    + Value: _"-- LOOPS --"_    
    + Visibility: _MESSAGE_ (non-interactive)
  - `String endPointSection`
    + Value: _"-- END-POINTS --"_    
    + Visibility: _MESSAGE_ (non-interactive)
  - `String resultSection`
    + Value: _"-- RESULTS AND OUTPUT --"_    
    + Visibility: _MESSAGE_ (non-interactive)
    
###### Messages
* If there is no image open
  + show an error dialog
  + abort the run
* If the input image is not 8-bit binary colour
  + show an error dialog
  + abort the run
* If the input image has channels
  + show an error dialog
  + abort the run
* If the input image has a time dimension
  + show an error dialog
  + abort the run
* If `pruneCycleMethod` is `LOWEST_INTENSITY_BRANCH` or `LOWEST_INTENSITY_VOXEL`
  + show file dialog for opening an intensity image
  + abort run if user cancels, image is invalid, or opening the image fails
* If the input image was skeletonised
  + show the skeleton image
* If the input image contained no skeletons (`AnalyzeSkeleton_.getGraphs() == null`)
  + show an error dialog
  + abort the run

###### Results
* Skeleton analysis results ([Shared table](https://github.com/bonej-org/BoneJ2/wiki/Shared-table))
  - See the [wiki page](http://imagej.net/AnalyzeSkeleton#Table_of_results)
* Detailed branch info in an additional table (if selected)
  - See the [wiki page](http://imagej.net/AnalyzeSkeleton#Detailed_information)
* Labelled skeletons
* Shortest path images

###### Differences from BoneJ1
* `AnalyzeSkeleton_` is included via Maven instead of packaging it in `org.bonej.*`
* Settings persist
* Modern AnalyzeSkeleton_ provides more options
* Doesn't expect a skeletonised image any more. Any 8-bit binary will do
  + Shows an info dialog if input image was skeletonised
  + Shows an error if the image contained no skeletons