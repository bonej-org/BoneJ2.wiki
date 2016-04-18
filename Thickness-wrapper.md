This page documents the wrapper class of the [`LocalThickness`](http://imagej.net/Local_Thickness) plugin in BoneJ2. The plugin is used trough a wrapper instead of called directly to:
1) Place it under the _Plugins>BoneJ_ menu entry
2) Provide custom functionality

The wrapper will call the LocalThickness plugin even though it still is very much in the ImageJ1 world. This will lead into some differences in the implementation of this wrapper from the others. Details below. In the ideal case we would have the time to convert the plugin into an Op (or rather each step into an individual Op).
The original developer has withdrawn from maintaining the plugin.

[BoneJ1 documentation](http://bonej.org/thickness)

#### LocalThicknessWrapper
* Menu path: _Plugins>BoneJ>Thickness_
* Performs all the steps in the _Local Thickness_ plugin

###### Messages
* If neither _Trabecular thickness_ nor _Trabecular spacing_ options are checked, show an error message and abort the run
* If there is no input image, show an error message and abort the run
* If the input image is not binary[1], show an error message and abort the run

###### Results
* Creates an output image that shows the local thickness map of the input image
* The pixel values in the output image shall be calibrated (thickness in real units)
* The output image must not contain `0` values. Zero pixels shall be marked `NaN` instead 
* Does not overwrite the input image
* The title of the output image for trabecular thickness shall be "_\<title of input image\>_\_Tb.Th"
* The title of the output image for trabecular spacing shall be "_\<title of input image\>_\_Tb.Sp"

***
##### Notes
1. In BoneJ1 a binary image is defined by its bit depth and histogram (_TODO: link to source_).
2. The underlying plugin was modified so that BoneJ2 could use it through a wrapper. The pull request has been submitted and published in the ImageJ Maven repository.