### Legacy

#### boneJ-legacy
##### 1.1.0
* Update to boneJ-legacy-plugins 1.1.0

##### 1.0.0
* Update to boneJ-legacy-plugins 1.0.0
* Update to boneJ-legacy-pqct 1.0.0
* Update to boneJ-legacy-utils 1.0.0

#### boneJ-legacy-plugins
##### 1.1.0
* `AnalyseSkeleton` deprecated
* `AnalyseSkeleton` removed from plugins.config
* `Skeletonise` deprecated
* `Skeletonise` removed from plugins.config

##### 1.0.0
* `SkeletonAngles` deprecated
* `SkeletonAngles` removed from plugins.config
* `Help` deprecated
* `Help` removed from plugins.config
* Packages restructured
* Analyse Skeleton comes now from the [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugin
* Skeletonise comes now from the [Skeletonize3D](http://imagej.net/Skeletonize3D)plugin
* Thickness comes now from the [Local Thickness](http://imagej.net/Local_Thickness) plugin
* Erode/Dilate come from the [VIB](http://imagej.net/3D_Binary_Filters) plugin

#### bonej-legacy-pqct
##### 1.0.0
* Packages restructured

#### bonej-legacy-util
##### 1.0.0
* Packages restructured
* Rounding bug fixed in Trig.angle3D

### Modern

#### org.bonej.pom-bonej2
##### 0.1.1
* Update to org.bonej.ops 0.1.1
* Update to org.bonej.wrapperPlugins 0.2.0

##### 0.1.0
* Update to org.bonej.ops 0.1.0
* Update to org.bonej.utilities 0.1.0
* Update to org.bonej.wrapperPlugins 0.1.0

#### org.bonej.ops
##### 0.1.1
* Fix results numbering in TriplePointAngles

##### 0.1.0
* Adds TriplePointAngles 
  + Results change from BoneJ1 due bug fixes

#### org.bonej.utilities
##### 0.1.0
* Utilities for wrapper plugins 

#### org.bonej.wrapperPlugins
##### 0.2.0
* Adds AnalyseSkeletonWrapper
* Adds SkeletoniseWrapper
* Minor fix to TriplePointAnglesWrapper
  + Remove unnecessary warning dialog

##### 0.1.0
* Adds Help plugin
* Adds TriplePointAnglesWrapper
  + Can now skeletonise the input image
