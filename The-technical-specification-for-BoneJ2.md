**All plugins**
* The menu paths shall follow the naming in _BoneJ1_ (i.e. _Plugins>BoneJ_)
* All plugins that create a new image must overwrite their input image (inconsistent in BoneJ1)

**Skeletonise**
* Skeletonise shall be renamed from _Skeletonise 3D_ to _Skeletonise_ in the menu path. The plugin can be used on 2D images as well.

**TestDataMaker class** ([source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/test/org/doube/geometry/TestDataMaker.java))
* The methods in the `TestDataMaker` class shall be recreated as `Ops` that can be found under the menu path _Plugins>BoneJ>Test Data_

**Volume fraction** ([source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/doube/bonej/VolumeFraction.java))
* Volume fraction shall be split into two plugins, because the voxel based version can be generalised to work with any dimensionality whereas the surface based version only works with images with three spatial dimensions. Furthermore most of the settings in the setup dialog are only applicable to the latter.

***
**Challenges facing the spec**
* Duplicate plugins: Due to the way Maven builds the artefacts, some plugins have more than one menu path. For example the Thickness plugin can be found under _Plugins>BoneJ>Thickness_ and _Analyze>Local Thickness_. These paths still point to the same implementation.
* Some BoneJ1 features unavailable in ImageJ API. For example, there’s no equivalent for the ROI manager.
Plugins need to written either in the style of ImageJ1 or ImageJ2. You can’t really mix and match the best of both worlds, or write “transitive” versions of the plugins, where only part of the functionality is written in the new way. This is because backwards compatibility in ImageJ2 is very complicated.