This page documents the wrapper class of the [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugin in BoneJ2. The plugin is used trough a wrapper instead of called directly to:
  1. Place it under the _Plugins>BoneJ_ menu entry
  2. Provide custom functionality

The wrapper will call the AnalyzeSkeleton plugin even though it still is very much in the ImageJ1 world. In the ideal case we could help _iarganda_ to convert the plugin into an Op, but we simply do not have the time. This will lead into some differences in the implementation of this wrapper from the others. Details below.

[BoneJ1 documentation](http://bonej.org/analyseskeleton)

#### AnalyseSkeletonWrapper
* Menu path: _Plugins>BoneJ>Analyse Skeleton_
* Has a `@Parameter Dataset` for the input image because using an ImageJ1 class like `ImagePlus` is likely to cause problems. Also there are pre-existing tools for converting from `Dataset` to an `ImagePlus`.
* The underlying plugin will take care of showing the setup dialog for its options. The modern version of it provides more options than in BoneJ1.

###### Messages
* Shows an error message, if there is no image open
* Shows an error message, if the input image could not be converted into an `ImagePlus`.
* Shows an error message, if the input image is not binary (BoneJ1 definition).
* Shows a warning message if the input image contained no skeletons (`AnalyzeSkeleton_.getGraphs() == null`). This is done after calling to plugin. As far as I know there's no way to check if the input image is a skeleton from the `Skeletonize` plugin.

###### Results
* The underlying plugin will take care of showing the results

***
##### Notes
1. In BoneJ1 a binary image is defined by its bit depth and histogram (_TODO: link to source_).
2. The _Help_-button in the setup dialog provided by the underlying plugin points to [http://imagej.net/AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) instead of [http://bonej.org/analyseskeleton](http://bonej.org/analyseskeleton)
3. I added a pull request to the underlying AnalyzeSkeleton plugin so that its settings now persist between sessions. That is options in its dialog have the same values as last time.