###Setting Up the Directories and Images
To set up the project locally, first decide on a directory in which to put the image files.  Edit the function 'setPrefsForBLIlluminationDiscriminationCalcs' in toolbox/Utilities so that the sharedRootDir variable points to this directory.  Then run this function followed by the function 'setUpDirectories', also in Utilities.  This will set up the necessary file structure for this project.

![](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/raw/940c7be58fc1fe191387cf146ecbb3887afaee8a/wikiFigures/TechnicalImages/FolderStructure.png)

There should be a /Data/ImageData folder.  Images for this calculation will go here.  These are the stimulus images that were displayed in the experiment.  If you don't have them (and it is unlikely that you will), email [David Brainard](brainard@psych.upenn.edu) and we will try to figure out a way to get them to you.  Coming up with a better way to share large data files used in calculations is on our agenda.  Maybe you can help!

Create a folder in ImageData called Neutral and put all the images in here, separating them into subfolders based on illumination color.  The target image should be in a folder called Standard.  When done, there should be five folders in Neutral: BlueIllumination, GreenIllumination, RedIllumination, YellowIllumination, and Standard.  The images in Standard should all be called TestImage#, with # being a numerical value starting at 0.  The images in the other folders should be numbered by illumination step.  Once the image files are properly set up, the code will do the rest.

![](https://raw.githubusercontent.com/isetbio/BLIlluminationDiscriminationCalcs/master/wikiFigures/TechnicalImages/FileNames.png)

Here is what the various image directories contain:
* Neutral: Data for the neutral scene used in the psychophysical experiment, left eye.  There are 7 independent renderings of the standard scene, and one of each other scene.
* NeutralR: Data for the neutral scene, right eye.  We're not using these but we have them.  We have only 1 independent rendering of each of these scenes.
* NM1: Data for the red-blue scene, left eye.  There are 7 independent renderings of the standard scene, and one of each other scene.
* NM1R: Data for the red-blue scene, right eye.  We're not using these but we have them.  We have only 1 independent rendering of each of these scenes.
* NM2: Data for the yellow-green scene, left eye.  There are 7 independent renderings of the standard scene, and one of each other scene.
* NM2R: Data for the yellow-green scene, right eye.  We're not using these but we have them.  We have only 1 independent rendering of each of these scenes.

###Controlling parameters

There are lots (and lots) of different parameter variants of the modeling that you might want to run.  So we need a way to keep track of what output corresponds to what parameters.  We do this by defining a string, calcID, and using this in switch statements in programs that set parameters.  Thus each set of parameters is named, and the model output files are stored under the corresponding name in a subfolder of the data path called SimpleChooserData (this name is lab jargon, sorry.  It would be a pain to change it now.)  The first order model calcID strings all start with 'StaticPhoton' (which is our lab jargon for the first order model).

The main model runs are StaticPhoton, StaticPhoton_2, ... StaticPhoton_15 and represent the same basic calculation run on 15 different patches of the neutral stimulus images.  The output of these is averaged as a way to simulate the effect of fixational eye movements.  Similarly, StaticPhoton_NM1, StaticPhoton_NM1_2, … StaticPhoton_NM1_15 are the set of calculations for the NM1 stimulus images.  The same applies to StaticPhoton_NM2.  Further down, the parameters used in the calculations and what they mean are described.

###Caching Scenes and Optical Images for the First Time

It saves time to cache and compute the ISETBIO scenes and optical images, and also to crop the input image and reduce the wavelength sampling when we do so to make the calculations run faster.  We currently assume that the scenes and optical image data will be created using one fixed set of parameters, except for the specification of the cropping coordinates.  These are specified using the same calcID string for each calculation.  Thus each calcID must be associated with a set of scenes and optical images as well as a crop area.  This can be set by editing the switch statements in the functions updateCropRect and updateCacheFolderList, both found in toolbox/CalcParams.

The cropRect is simply the area in the image to crop.  The first two values are the coordinates for the top left corner of the crop area.  The last two values are the width and height of the cropping area.  The cacheFolderList tells the program where to store the images and scenes.  The first folder represents where the RGB image files are located, in this case it would be in Neutral.  It only needs the folder name, not the full path (assuming the images are stored appropriately in ImageData).  The second folder name is the subdirectory in SceneData and OpticalImageData in which the ISETBIO files will be cached.  This will be created automatically if it does not exist.  As of now, the optical images and scenes share the same folder names.  Some adjustments in the code need to be made to allow for generating different optical image sets from the same scene, presumably using different optics objects.  Set these two fields appropriately, then run runAllFirstOrderCalcs.  Keep in mind that the scenes and optical images only need to be cached once, unless you desire to use a different part of the image.

![](https://raw.githubusercontent.com/isetbio/BLIlluminationDiscriminationCalcs/master/wikiFigures/TechnicalImages/updateCacheFolderNames.png)


Each simulation should have a different calcID if the settings for the run are different.  This calcID is simply a string for differentiating between different run conditions.  The calcID name is set arbitrarily in runAllFirstOrderCalcs, but each time a new one is used, updateCacheFolderList and updateCropRect must be edited so that they recognize the calcID.  

###Running Many Calculations At Once
It is possible to run many sets of the calculations in one sitting with runAllCalcFromQueue.  Create a series of calcParam files using createCalcParams in toolbox/CalcParams.  Then run runAllCalcFromQueue.  This will parse all the calcParam files created and run a simulation for each one.

![](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/raw/940c7be58fc1fe191387cf146ecbb3887afaee8a/wikiFigures/TechnicalImages/calcParams.png)