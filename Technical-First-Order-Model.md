###Setting Up the Directories and Images
To set up the project locally, first decide on a directory in which to put the image files.  Edit the function 'setPrefsForBLIlluminationDiscriminationCalcs' in toolbox/Utilities so that the sharedRootDir variable points to this directory.  Then run this function followed by the function 'setUpDirectories', also in Utilities.  This will set up the necessary file structure for this project.

![](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/raw/940c7be58fc1fe191387cf146ecbb3887afaee8a/wikiFigures/TechnicalImages/FolderStructure.png)

There should be a /Data/ImageData folder.  Images for this calculation will go here.  These are the stimulus images that were displayed in the experiment.  If you don't have them (and it is unlikely that you will), email [David Brainard](brainard@psych.upenn.edu) and we will try to figure out a way to get them to you.  Coming up with a better way to share large data files used in calculations is on our agenda.  Maybe you can help!

Create a folder in ImageData called Neutral and put all the images in here, separating them into subfolders based on illumination color.  The target image should be in a folder called Standard.  When done, there should be five folders in Neutral: BlueIllumination, GreenIllumination, RedIllumination, YellowIllumination, and Standard.  The images in Standard should all be called TestImage#, with # being a numerical value starting at 0.  The images in the other folders should be numbered by illumination step.  Once the image files are properly set up, the code will do the rest.

![](https://raw.githubusercontent.com/isetbio/BLIlluminationDiscriminationCalcs/master/wikiFigures/TechnicalImages/FileNames.png)

Here is what the various image directories contain:
* Neutral: Data for the neutral scene used in the psychophysical experiment, left eye.  There are 7 independent renderings of the standard scene, and one of each other scene.
* NeutralR: Data for the neutral scene, right eye.  We're not using these but we have them.  We have only 1 independent rendering of each of these scenes.

###Caching Scenes and Optical Images for the First Time

It saves time to cache and compute the ISETBIO scenes and optical images, and also to crop the input image and reduce the wavelength sampling when we do so to make the calculations run faster.  We currently assume that the scenes and optical image data will be created using one fixed set of parameters, except for the specification of the cropping coordinates.  These are specified in 

The cropRect is simply the area in the image to crop.  The cacheFolderList tells the program where to store the images.  The first folder represents where the RGB image files are located, in this case it would be in Neutral.  It only needs the folder name, not the full path (assuming the images are stored appropriately in ImageData).  The second folder name is the subdirectory in SceneData and OpticalImageData in which the ISETBIO files will be cached.  This will be created automatically if it does not exist.  Set these two fields appropriately, then run runAllFirstOrderCalcs.  Keep in mind that the scenes and optical images only need to be cached once, unless you desire to use a different part of the image.

![](https://raw.githubusercontent.com/isetbio/BLIlluminationDiscriminationCalcs/master/wikiFigures/TechnicalImages/updateCacheFolderNames.png)


Each simulation should have a different calcID if the settings for the run are different.  This calcID is simply a string for differentiating between different run conditions.  The calcID name is set arbitrarily in runAllFirstOrderCalcs, but each time a new one is used, updateCacheFolderList and updateCropRect must be edited so that they recognize the calcID.  

###Running Many Calculations At Once
It is possible to run many sets of the calculations in one sitting with runAllCalcFromQueue.  Create a series of calcParam files using createCalcParams in toolbox/CalcParams.  Then run runAllCalcFromQueue.  This will parse all the calcParam files created and run a simulation for each one.

![](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/raw/940c7be58fc1fe191387cf146ecbb3887afaee8a/wikiFigures/TechnicalImages/calcParams.png)