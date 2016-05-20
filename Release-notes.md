### Legacy

#### boneJ-legacy
##### 2.0.0
* Update to boneJ-legacy-plugins 1.1.0
* Update to boneJ-legacy-util 2.0.0

##### 1.0.0
* Update to boneJ-legacy-plugins 1.0.0
* Update to boneJ-legacy-pqct 1.0.0
* Update to boneJ-legacy-util 1.0.0

#### boneJ-legacy-plugins
##### 1.1.0
* `LocalThickness` deprecated
* `LocalThickness` removed from plugins.config

##### 1.0.0
* `AnalyseSkeleton` deprecated
* `AnalyseSkeleton` removed from plugins.config
* `Skeletonise` deprecated
* `Skeletonise` removed from plugins.config
* `SkeletonAngles` deprecated
* `SkeletonAngles` removed from plugins.config
* `Help` deprecated
* `Help` removed from plugins.config
* Packages restructured
* Analyse Skeleton called from the [AnalyzeSkeleton](http://imagej.net/AnalyzeSkeleton) plugin
* Skeletonise called from the [Skeletonize3D](http://imagej.net/Skeletonize3D)plugin
* Thickness called from the [Local Thickness](http://imagej.net/Local_Thickness) plugin
* Erode/Dilate called from the [VIB](http://imagej.net/3D_Binary_Filters) plugin

#### bonej-legacy-pqct
##### 1.0.0
* Packages restructured

#### bonej-legacy-util
##### 2.0.0
* Move `TestDataMaker` to package `org.bonej.util`
* Fix `TestDataMaker.binaryNoise` for repeatable tests

##### 1.0.0
* Packages restructured
* Rounding bug fixed in Trig.angle3D

### Modern

#### org.bonej.pom-bonej2
##### 0.2.0
* Update to org.bonej.utilities 0.2.0
* Update to org.bonej.wrapperPlugins 0.2.0

##### 0.1.0
* Update to org.bonej.ops 0.1.0
* Update to org.bonej.utilities 0.1.0
* Update to org.bonej.wrapperPlugins 0.1.0

#### org.bonej.ops
##### 0.1.0
* Adds TriplePointAngles op

#### org.bonej.utilities
##### 0.2.0
* Methods for inspecting image calibration info

##### 0.1.0
* Utilities for the first wrapper plugins 

#### org.bonej.wrapperPlugins
##### 0.2.0
* Adds ThicknessWrapper

##### 0.1.0
* Adds AnalyseSkeletonWrapper
* Adds Help plugin
* Adds SkeletoniseWrapper
* Adds TriplePointAnglesWrapper
