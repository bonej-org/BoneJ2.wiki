This page documents the wrapper class of the [`LocalThickness`](http://imagej.net/Local_Thickness) plugin in BoneJ2. The plugin is used trough a wrapper instead of called directly to:
  1. Place it under the _Plugins>BoneJ_ menu entry
  2. Provide custom functionality

The wrapper will call the LocalThickness plugin even though it still is very much in the ImageJ1 world. In the ideal case we would have the time to convert the plugin into an Op (or rather each step into an individual Op).
The original developer has withdrawn from maintaining the plugin.
  * [BoneJ1 documentation](http://bonej.org/thickness)
  * [BoneJ1 source code](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/doube/bonej/Thickness.java)

LocalThickness calculates the local thickness values of a binary 3D image. More specifically it determines _"the diameter of the largest sphere that fits inside the object and contains the point”_ for each point i.e. foreground voxel in the image. The LocalThickness plugin consists of several processing steps. The wrapper calls them all in succession. In BoneJ2 it's assumed that the tool is used for analysing the thickness of trabecular bone samples. Thus foreground voxels correspond to bone and background to the space between the trabeculae.

### ThicknessWrapper
* Menu path: _Plugins>BoneJ>Thickness_
* Input
  - `ImagePlus inputImage` the image to be processed
  - `String maps` which thickness values to calculate (foreground or background voxels)
  - `boolean showMaps` display thickness images
  - `boolean maskArtefacts` remove artificial voxels from the thickness images
  - `boolean cropToRois` calculate thickness only for voxels in the the ROIs
* Output
  - `ImagePlus thicknessMap` an image showing the thickness values of foreground voxels. May be `null`.
  - `ImagePlus spacingMap` an image showing the thickness values of background voxels. May be `null`.
* Calls
  - `LocalThicknessWrapper` in `sc.fiji.localThickness`

###### Setup dialog
* Options
  + Maps (String): _Controls which thickness maps are calculated_
    - Label: _Calculate:_
    - Tooltip: _Which thickness measures to calculate_ 
    - Widget: _Vertical radio button group ("Trabecular thickness", "Trabecular spacing", "Both")_
  + Show images (boolean): _if true, show the resulting thickness map image(s)_
    - Label: _Show thickness maps_
    - Tooltip: _Show resulting map images after calculations_
    - Widget: Check box
  + Mask thickness map (boolean): _if true, remove pixel artefacts from the thickness map image(s)_
    - Label: _Mask thickness maps_
    - Tooltip: _Remove pixel artifacts from the thickness maps_
    - Widget: Check box
  + ROI manager (boolean): _if true, limit thickness map to the ROIs in the ROI manager_
    - Label: _Crop to ROI manager_
    - Tooltip: _Limit the maps to the ROIs in the ROI manager_
    - Widget: Check box 
* Other
  + _Help_-button: _opens help page_
    - Tooltip: _Open help web page_

###### Messages
* If there is no input image 
  + Show an error dialog
  + Abort the run
* If the input image is not 8-bit binary colour
  + Show an error dialog
  + Abort the run
* If the input image does not have exactly three spatial dimensions
  + Show an error dialog
  + Abort the run
* If the input image is a hyperstack (is composite or has a time dimension)
  + Show an error dialog
  + Abort the run
* If the input image is not isotropic 
  + Show a warning dialog with the degree of anisotropy
  + Continue if user clicks OK
* If `PlatformService` fails to open the help page
  + Show an error dialog
* If user has selected "Crop to ROIs", but there is no ROI manager, or it doesn' have any valid ROIs
  + Show an error dialog
  + Abort the run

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
* LocalThickness is included via Maven instead of packaging it in org.bonej.*
* Thickness value for voxels outside the analyzed object is `NaN` instead of `0` 

***
##### Future
* Usage reporting
* User documentation
* Enable _Crop to ROIs_ option only if there's a manager with ROIs present
* Make thickness statistics outputs

##### Notes
* Submitted a pull requests[\[1\]](https://github.com/fiji/LocalThickness/pull/1) [\[2\]](https://github.com/fiji/LocalThickness/pull/2) to the LocalThickness plugin to add settings persistence, fix bugs and create a more robust way of calling all the steps in the thickness process.