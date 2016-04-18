This page documents the technical specifications for the `TriplePointAnglesWrapper` plugin and `TriplePointAngles`  Op.

* [BoneJ1 source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/bonej/SkeletonAngles.java)
* [BoneJ1 documentation](http://bonej.org/triplepointangles)

#### TriplePointAngles Op

#### TriplePointAnglesWrapper plugin
* Menu path: _Plugins>BoneJ>Triple point angles_
* Runs the input image first through the [Skeletonize3D](http://imagej.net/Skeletonize3D) and [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugins, and feeds the result to the Op
* Duplicates the input image so that Skeletonize3D doesn't overwrite it

###### Messages

###### Results table
