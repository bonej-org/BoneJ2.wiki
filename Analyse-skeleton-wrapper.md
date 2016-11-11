This page documents the BoneJ2 wrapper plugin of the [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugin written by Ignacio Arganda-Carreras. We wanted to create wrapper instead of just using the plugin directly for two reasons:
  1. Place _AnalyseSkeleton_ under the _Plugins>BoneJ_ menu entry
  2. Provide custom functionality

The wrapper will call the AnalyzeSkeleton plugin even though it still is very much in the ImageJ1 world. In the ideal case we would help @iarganda to convert the plugin into an Op, but currently we do not have the resources. This will lead into some differences in the implementation of this wrapper from the others. Details below.

[BoneJ1 documentation](http://bonej.org/analyseskeleton)

#### AnalyseSkeletonWrapper
* Menu path: _Plugins>BoneJ>Analyse Skeleton_
* Has a `@Parameter Dataset` for the input image because using an ImageJ1 class like `ImagePlus` is likely to cause problems. Also there are pre-existing tools for converting from `Dataset` to an `ImagePlus`.
* The AnalyzeSkeleton plugin will take care of showing the setup dialog for its options

###### Dependencies
* The `sc.fiji.AnalyzeSkeleton_` package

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
* AnalyzeSkeleton is included via Maven instead of packaging it in `org.bonej.*`
* Settings persist
* Modern AnalyzeSkeleton_ provides more options
* Doesn't expect a skeletonised image any more. Any 8-bit binary will do
  + Shows an info dialog if input image was skeletonised
  + Shows an error if the image contained no skeletons

***
##### Future
* Add usage reporting
* Write user documentation

##### Notes
1. I added a pull request to the underlying AnalyzeSkeleton plugin so that its settings now persist between sessions