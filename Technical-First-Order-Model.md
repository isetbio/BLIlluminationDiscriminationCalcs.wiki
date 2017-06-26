## WIP
### Directory Structure
Running the `setUpDirectories` function should have created new subdirectories in whatever folder you have designated to be shared root for the data storage for this project (see [[Installation Guide|Installation Guide]] if you have not done so). In case anything ever breaks and re-running the function does not fix it, below is the expected directory structure:

```
root
  |- IBIO_analysis
    |- BLIlluminationDiscriminationCalcs
      |- OpticalImageData
      |- SimpleChooserData
  |- IBIO_data
    |- BLIlluminationDiscriminationCalcs
      |- CalData
      |- ImageData
      |- SceneData
```
**Note:** `root` here refers to the designated directory for data.

Within the folders `ImageData`, `SceneData`, and `OpticalImageData` lie sets of images used for the calculation cached at various points of the processing pipeline. Each complete set of images must reside in a subdirectory for each of the folders mentioned. The structure is identical for the three folders and, using `ImageData` as an example, would be as follows:

```
ImageData
  |- ImageSet
    |- BlueIllumination
    |- GreenIllumination
    |- RedIllumination
    |- Standard
    |- YellowIllumination
```
**Note:** the `ImageSet` directory can be a name of your choosing and is only serving as an example here.

### File naming conventions
There are some constraints placed on the file naming scheme for the stimulus images and other data files down the processing pipeline for both coding convenience and to guard as a failsafe in case files are misplaced.

Within each of the five subdirectories (e.g. `BlueIllumination`) of a set of images, the file names must be in alphanumerical order (image1, image2, etc.). Furthermore, each image must be stored as a Matlab .mat file. If the image is not the only variable contained in the .mat file, then the image variable name must end in 'RGB'.

In the case that you have access to either the ISETBIO scene or optical image files, there is a slight changed to the file naming requirements. The files must still be in alphanumerical order, but now there is the additional requirement that the files end in 'Scene.mat' or 'OpticalImage.mat', respectively. Furthermore, the processing code will not accept any .mat file that contains additional variables beyond the scene or optical image struct.

If you are starting with just the RGB images, then the naming schema will be automatically taken care of by the code. Note that any scene generated from an image in this project will have the same filename with the addition of 'Scene.mat', and any optical image generated from a scene file in this project will have 'OpticalImage.mat' instead of 'Scene.mat' at the end.

## OLD
###Setting Up the Directories and Images
To set up the project locally, first decide on a directory in which to put the image files.  Edit the function 'setPrefsForBLIlluminationDiscriminationCalcs' in toolbox/Utilities so that the sharedRootDir variable points to this directory.  Then run this function followed by the function 'setUpDirectories', also in Utilities.  This will set up the necessary file structure for this project.

![](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/raw/940c7be58fc1fe191387cf146ecbb3887afaee8a/wikiFigures/TechnicalImages/FolderStructure.png)

There should be a /Data/ImageData folder.  Images for this calculation will go here.  These are the stimulus images that were displayed in the experiment.  If you don't have them (and it is unlikely that you will), email [David Brainard](brainard@psych.upenn.edu) and we will try to figure out a way to get them to you.  Coming up with a better way to share large data files used in calculations is on our agenda.  Maybe you can help!

Create a folder in ImageData called Neutral and put all the images in here, separating them into subfolders based on illumination color.  The target image should be in a folder called Standard.  When done, there should be five folders in Neutral: BlueIllumination, GreenIllumination, RedIllumination, YellowIllumination, and Standard.  The images in Standard should all be called TestImage#, with # being a numerical value starting at 0.  The images in the other folders should be numbered by illumination step.  Once the image files are properly set up, the code will do the rest.

![](https://raw.githubusercontent.com/isetbio/BLIlluminationDiscriminationCalcs/master/wikiFigures/TechnicalImages/FileNames.png)

Here is what the various image directories contain:

* These folders contain 7 independent renderings of the standard scene and 1 of each other scene.  These are the images used for the calculations done in this project.
  * Neutral: Data for the neutral scene used in the psychophysical experiment, left eye.  
  * NM1: Data for the red-blue scene, left eye.  
  * NM2: Data for the yellow-green scene, left eye.  
* These folders contain only 1 copy of each scene.  We are currently not using these images.
  * NeutralR: Data for the neutral scene, right eye.  
  * NM1R: Data for the red-blue scene, right eye.  
  * NM2R: Data for the yellow-green scene, right eye.  

###Controlling parameters

There are lots (and lots) of different parameter variants of the modeling that you might want to run.  So we need a way to keep track of what output corresponds to what parameters.  We do this by defining a string, calcID, and using this in switch statements in programs that set parameters.  Thus each set of parameters is named, and the model output files are stored under the corresponding name in a subfolder of the data path called SimpleChooserData (this name is lab jargon, sorry.  It would be a pain to change it now.)  The first order model calcID strings all start with 'StaticPhoton' (which is our lab jargon for the first order model).  The calcID can be set in createCalcParams or runAllFirstOrderCalcs. 

The main model runs are StaticPhoton, StaticPhoton_2, ... StaticPhoton_15 and represent the same basic calculation run on 15 different patches of the neutral stimulus images.  The output of these is averaged as a way to simulate the effect of fixational eye movements.  Similarly, StaticPhoton_NM1, StaticPhoton_NM1_2, … StaticPhoton_NM1_15 are the set of calculations for the NM1 stimulus images.  The same applies to StaticPhoton_NM2.  Many of the parameters are set in createCalcParams or runAllFirstOrderCalcs and are described there.  The ones that must be set in other functions are described below.

###Caching Scenes and Optical Images for the First Time

It saves time to cache and compute the ISETBIO scenes and optical images, and also to crop the input image and reduce the wavelength sampling when we do so to make the calculations run faster.  We currently assume that the scenes and optical image data will be created using one fixed set of parameters, except for the specification of the cropping coordinates.  These are specified using the same calcID string for each calculation.  Thus each calcID must be associated with a set of scenes and optical images as well as a crop area.  This can be set by editing the switch statements in the functions updateCropRect and updateCacheFolderList, both found in toolbox/CalcParams.

The cropRect is simply the area in the image to crop.  The first two values are the coordinates for the top left corner of the crop area.  The last two values are the width and height of the cropping area.  This is the same format as the Matlab function imcrop.  The cacheFolderList tells the program where to store the images and scenes.  The first string represents the folder where the RGB image files are located, in this case it would be in Neutral.  It only needs the folder name, not the full path (assuming the images are stored appropriately in ImageData).  The second string is the subdirectory in SceneData and OpticalImageData in which the ISETBIO files will be cached.  This will be created automatically if it does not exist.  As of now, the optical images and scenes share the same folder names.  Some adjustments in the code need to be made to allow for generating different optical image sets from the same scene, presumably using different optics settings.  Set these two strings appropriately (you may need to create a new case in the switch statement) and then run runAllFirstOrderCalcs.  Keep in mind that the scenes and optical images only need to be cached once, unless you desire to use a different part of the image.

![](https://raw.githubusercontent.com/isetbio/BLIlluminationDiscriminationCalcs/master/wikiFigures/TechnicalImages/updateCacheFolderNames.png)


###Running Many Calculations At Once
It is possible to run many sets of the calculations in one sitting with runAllCalcFromQueue.  Create a series of calcParam files using createCalcParams in toolbox/CalcParams.  Then run runAllCalcFromQueue.  This will parse all the calcParam files created and run a simulation for each one.

![](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/raw/940c7be58fc1fe191387cf146ecbb3887afaee8a/wikiFigures/TechnicalImages/calcParams.png)