[BoneJ1 documentation](http://bonej.org/skeletonise3d)

BoneJ2 will keep using the [`Skeletonize3D`](http://imagej.net/Skeletonize3D) plugin as a Maven dependency even though it still is very much in the ImageJ1 world. In the ideal case we could help _iarganda_ to migrate the plugin to ImageJ2, but we simply do not have the time. 

#### Skeletonise wrapper
* Menu path: _Plugins>BoneJ>Skeletonise_. Renamed from _Skeletonise 3D_ in BoneJ1, because the plugin can be used for 2D images as well.
* Creates an output image that shows the skeleton of the input image
* Does not overwrite the input image
* The title of the output image shall be "Skeleton of <title of input image>" 
* If there is no input image, show an error message and abort the run.
* If the input image is not binary[1], show an error message and abort the run.
* If input image is inverted, the output image must be inverted