This page documents the wrapper class of the [`LocalThickness_`](http://imagej.net/Local_Thickness) plugin in BoneJ. The plugin is used through a wrapper instead of called directly to:
  1. Place it under the _Plugins>BoneJ_ menu entry
  2. Additional validation of inputs
  3. More information shown to the user
  4. Modern API wrapping for a legacy plug-in
  5. Easier to call another implementation, if and when an Op based version of `LocalThickness_` is implemented.

The wrapper will call the `LocalThickness_` plugin even though it still is very much in the ImageJ1 world. In the ideal case we would have the time to convert the plugin into an Op (or rather each step into an individual Op).
The original developer has withdrawn from maintaining the plugin.

LocalThickness calculates the local thickness values of a binary 3D image. More specifically it determines _"the diameter of the largest sphere that fits inside the object and contains the point”_ for each point i.e. foreground voxel in the image. The LocalThickness plugin consists of several processing steps. The wrapper calls them all in succession. In BoneJ it's assumed that the tool is used for analysing the thickness of trabecular bone samples. Thus foreground voxels correspond to bone and background to the space between the trabeculae.

### ThicknessWrapper
* Menu path: _Plugins>BoneJ>Thickness_
* Input
  - `ImagePlus inputImage`
  - `String mapChoice`
  - `boolean showMaps`
  - `boolean maskArtefacts`
  - `boolean cropToRois`
* Output
  - `Table<DefaultColumn<String>, String> resultsTable` 
  - `ImagePlus trabecularMap`
  - `ImagePlus spacingMap`
* Calls
  - `LocalThicknessWrapper` in `sc.fiji.LocalThickness_`

###### Setup dialog
* Options
  + `String mapChoice`
    - Label: _Calculate:_
    - Description: _Which thickness measures to calculate_ 
    - Widget: _Vertical radio button group. Choices: "Trabecular thickness", "Trabecular spacing", "Both"_
  + `boolean showMaps`
    - Label: _Show thickness maps_
    - Description: _Show resulting map images after calculations_
    - Widget: _Check-box_
    - Optional (`required = false`)
  + `boolean maskArtefacts`
    - Label: _Mask thickness maps_
    - Tooltip: _Remove pixel artifacts from the thickness maps_
    - Widget: _Check-box_
    - Optional (`required = false`)
  + `boolean cropToRois`
    - Label: _Crop to ROI manager_
    - Tooltip: _Limit the maps to the ROIs in the ROI manager_
    - Widget: _Check-box_ 
    - Optional (`required = false`)

###### Messages
* If there is no input image 
  + Show an error dialog
  + Abort the run
* If the input image is not 8-bit binary colour
  + Show an error dialog
  + Abort the run
* If the input image does not have three spatial dimensions
  + Show an error dialog
  + Abort the run
* If the input image is composite
  + Show an error dialog
  + Abort the run
* If the input image has a time dimension
  + Show an error dialog
  + Abort the run
* If the input image does not have isotropic calibration 
  + Show a warning dialog with the degree of anisotropy
  + Continue if user clicks OK
* If user has selected "Crop to ROIs", but there is no ROI manager, or it doesn't have any valid ROIs
  + Show an error dialog
  + Abort the run

###### Results
* Shows Mean value (_Mean_), Standard deviation (_Std Dev_) and Maximum value (_Max_) for trabecular thickness and/or spacing in [Shared table](https://github.com/bonej-org/BoneJ2/wiki/Shared-table)
  - Add a prefix to each column header: _Tb.Th_ for thickness and _Tb.Sp_ for spacing
  - Shows unit of calibration for the results, e.g. mm^3
* Displays the local thickness map and/or trabecular spacing map
  - The pixel values in the output images are calibrated (thickness in real units)
  - Zero pixels are marked `NaN` instead 
  - The title of the output image is either "_\<title of input image\>_\_Tb.Th" or "_\<title of input image\>_\_Tb.Sp"

###### Differences from BoneJ1
* Settings persist
* LocalThickness is included via Maven instead of packaging it in org.bonej.*
* Thickness value for voxels outside the analyzed object is `NaN` instead of `0`