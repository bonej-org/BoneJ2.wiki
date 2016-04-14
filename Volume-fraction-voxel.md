This is the technical specification for the voxel based volume fraction plugin, and its wrapper plugin in BoneJ2. It was split from the _Volume fraction_ plugin in BoneJ1. The split was made because the voxel based version could be generalised to work with any dimensionality whereas the surface based version only works with images with three spatial dimensions. Furthermore most of the settings in the setup dialog are only applicable to the latter. The voxel and surface based methods are now conceptually quite different, and it would be confusing to have them under the same menu entry.

The voxel based volume algorithm was generalised into an Op called `ThresholdElementFraction`. Instead of voxels in a three dimensional image it can operate on any collection of elements, as long as they are comparable. The 'Op' calculates the number elements above a "cut-off point" (foreground elements) and between thresholds. Then it reports the fraction of these threshold elements in the foreground elements. In the terminology of BoneJ1 the foreground elements form the total volume, and the threshold elements to bone volume of the sample.

* [BoneJ1 documentation](http://bonej.org/volumefraction)
* [BoneJ1 source](https://github.com/rimadoma/bonej/blob/testing/src/org/doube/bonej/VolumeFraction.java)

**ThresholdElementFraction**
* A binary function `Op` (`IterableInterval<T>`, Settings<S> -> Results)
* `S` and `T` are generic types where `T extends Comparable<S>`
* `Settings` and `Results` are inner helper classes of the `Op`. They're lightweight, and resemble the `struct` in C++. They're used to pass multiple inputs and outputs type safely. Arrays or other collections are not used, because it'd be too easy to pass `null` references, and get `ArrayIndexOutOfBounds` exceptions when you forget how many outputs there are.
* `Settings` contains: `S foregroundCutOff`, `S minThreshold`, `S maxThreshold`
* `Results` contains: `long thresholdElements`, `long foregroundElements`

**Volume fraction voxel wrapper**
* Menu path: _Plugins>BoneJ>Volume Fraction>Voxel_
* The plugin must force valid settings with callback methods for widgets. (`foregroundCutOff.compareTo(minThreshold) <= 0 && minThreshold.compareTo(maxThreshold) <= 0`)

***
**Future**
* Add possibility to limit calculations with the ROI Manager
* Solve issues with determining thresholds from the input image
* Change widgets based on the type of values in the input image, i.e. decimal numbers if we have a floating point image, and integers if we have an 8-bit image