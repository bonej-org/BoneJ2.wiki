This page documents the wrapper class of the [`LocalThickness`](http://imagej.net/Local_Thickness) plugin in BoneJ2. The plugin is used trough a wrapper instead of called directly to:
1) Place it under the _Plugins>BoneJ_ menu entry
2) Provide custom functionality

The wrapper will call the LocalThickness plugin even though it still is very much in the ImageJ1 world. This will lead into some differences in the implementation of this wrapper from the others. Details below. In the ideal case we would have the time to convert the plugin into an Op (or rather each step into an individual Op).
The original developer has withdrawn from maintaining the plugin.

[BoneJ1 documentation](http://bonej.org/thickness)

#### LocalThicknessWrapper
* Menu path: _Plugins>BoneJ>Thickness_
* Performs all the steps in the _Local Thickness_ plugin

###### Setup dialog
* Options
  + Trabecular thickness (boolean): _if true, calculate the thickness of foreground elements_
  + Trabecular spacing (boolean): _if true, calculate the thickness of background elements_
  + Show images (boolean): _if true, show the resulting thickness map image(s)_
  + Mask thickness map (boolean): _if true, remove pixel artefacts from the thickness map image(s)_
* Other
  + _Help_-button: opens [http://bonej.org/thickness](http://bonej.org/thickness)

###### Messages
* If there is no input image, show an error message and abort the run
* If the input image is not binary, show an error message and abort the run
* If the input image does not have exactly three spatial dimensions, show an error message and abort the run
* If the input image is not isotropic, show a dialog that asks the user if they want the plugin to continue
* If neither _Trabecular thickness_ nor _Trabecular spacing_ options are checked, show an error message and abort the run
* If `PlatformService` fails to open the help page, show an error message
* Must show a warning if calibration of the image cannot be determined. That is, if axes have different units or are not linear. No calibration is a valid calibration (none of the axes are calibrated), must not show a warning then.

###### Output images
* Creates output images that show the local thickness map of the input image
* The pixel values in the output images shall be calibrated (thickness in real units)
* The output images must not contain `0` values. Zero pixels shall be marked `NaN` instead 
* Does not overwrite the input image
* The title of the output image for trabecular thickness shall be "_\<title of input image\>_\_Tb.Th"
* The title of the output image for trabecular spacing shall be "_\<title of input image\>_\_Tb.Sp"

###### Results table
* Show Mean value (_Mean_), Standard deviation (_Std Dev_) and Maximum value (_Max_) for both trabecular thickness and spacing. Add a prefix to each column header: _Tb.Th_ for thickness and _Tb.Sp_ for spacing.
* Must show the unit of the values (e.g. mm^3) in the results table. If the image is uncalibrated, must not show any unit (e.g. no "pixel" unit).

###### Differences from BoneJ1
* Settings persist

***
##### Future
* Add possibility to limit the thickness map to ROI manager
* Usage reporting
* User documentation

##### Notes
* The underlying plugin was modified so that BoneJ2 could use it through a wrapper. The pull request has been submitted, and the code published in the ImageJ Maven repository.