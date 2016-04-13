This is the technical specification for the voxel based volume fraction plugin, and its wrapper plugin in BoneJ2. It was split from the _Volume fraction_ plugin in BoneJ1. The split was made because the voxel based version could be generalised to work with any dimensionality whereas the surface based version only works with images with three spatial dimensions. Furthermore most of the settings in the setup dialog are only applicable to the latter. The voxel and surface based methods are now conceptually quite different, and it would be confusing to have them under the same menu entry.

Volume fraction shall be split into two plugins, because the voxel based version can be generalised to work with any dimensionality whereas the surface based version only works with images with three spatial dimensions. Furthermore most of the settings in the setup dialog are only applicable to the latter.

* [BoneJ1 documentation](http://bonej.org/volumefraction)
* [BoneJ1 source](https://github.com/rimadoma/bonej/blob/testing/src/org/doube/bonej/VolumeFraction.java)

**Volume fraction voxel wrapper**
* Menu path: _Plugins>BoneJ>Volume Fraction>Voxel_

***
**Future**
* Add possibility to limit calculations with the ROI Manager
* Solve issues with determining thresholds from the input image