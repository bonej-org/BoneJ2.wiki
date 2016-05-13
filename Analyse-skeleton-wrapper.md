This page documents the wrapper class of the [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugin in BoneJ2. The plugin is used trough a wrapper instead of called directly to:
  1. Place it under the _Plugins>BoneJ_ menu entry
  2. Provide custom functionality

The wrapper will call the AnalyzeSkeleton plugin even though it still is very much in the ImageJ1 world. In the ideal case we would help @iarganda to convert the plugin into an Op, but currently we do not have the resources. This will lead into some differences in the implementation of this wrapper from the others. Details below.

[BoneJ1 documentation](http://bonej.org/analyseskeleton)

#### AnalyseSkeletonWrapper
* Menu path: _Plugins>BoneJ>Analyse Skeleton_
* Has a `@Parameter Dataset` for the input image because using an ImageJ1 class like `ImagePlus` is likely to cause problems. Also there are pre-existing tools for converting from `Dataset` to an `ImagePlus`.
* The underlying plugin will take care of showing the setup dialog for its options

###### Persisting options
* Prune cycle method
* Prune ends
* Calculate largest shortest path
* Show detailed info
* Display labeled skeletons

###### Messages
* If there is no image open
  + show an error dialog
  + abort the run
* If the input image does not have exactly two or three spatial dimensions
  + show an error dialog
  + abort the run
* If the input image is not 8-bit binary colour
  + show an error dialog
  + abort the run 
* If the input image could not be converted into an `ImagePlus`
  + show an error dialog
  + abort the run 
* If the input image contained no skeletons (`AnalyzeSkeleton_.getGraphs() == null`)
  + show an info dialog

###### Results table
* The underlying plugin will take care of showing the results

###### Differences from BoneJ1
* Settings persist
* Modern AnalyzeSkeleton_ provides more options
* Shows an info dialog if image contained no skeletons 

***
##### Notes
1. I added a pull request to the underlying AnalyzeSkeleton plugin so that its settings now persist between sessions. That is, options in its dialog have the same values as last time.