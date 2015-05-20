The entire calculation process is handled in the 'runAllCalculations.m' file.  This page will cover the steps taken with more detail.

###Converting RGB Images to Isetbio Optical Images

The first step for the calculation is to convert the RGB images into optical images.  These optical images will be converted to sensor images on the run so that different types of sensors can be used at will.  The optical image settings used will the default 'human' setting in 'oiCreate.m'.

Image data is stored in folders label by color in /ColorShare1/Users/Shared/Matlab/Analysis/BLIlluminationDiscriminationCalcs/Data/ImageData.  Scenes and optical images generated will be cached and stored in similar folders under the 'Data' parent directory.  

The functions 'convertRBGImagesToSceneFiles' and 'convertScenesToOpticalimages' will load the corresponding RGB images and scenes and convert them to scenes and optical images, respectively.  The calcParams input is the same for both functions and contains parameters for the entire calculation.  For an example, look in 'runAllCalculations.m'.  The forceCompute is a boolean that if set to true, forces the function to override any cached files already present in the destination folders.  If set to false, existing files will not be overridden.

###Generating Data Using the Simple Chooser Model  

This part of the calculation is run entirely through the 'sensorImageSimpleChooserModel.m'.  This function takes in calcParams to define the number of iterations to test the model per illumination level/ k-value combination.  It also takes in a boolean flag that decides whether to run the model over all four color illuminations.  If set to false, it is necessary to provide an integer corresponding to the desired color for analyzation.  Color values are defined in the function documentation.

### Interpreting Data from the Simple Chooser Model

