# Introduction
This page serves a technical overview of the project.  The main functions that the user should be interacting with will be introduced here, together with information about how things are organized within the overall project.

The project has the following folders
* [[tutorials|tutorials]] - Tutorial scripts organized according to topic.  
* [scripts](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Technical-Overview#scripts) - Production scripts that implement model calculations, organized according to model version.
* [[validation|ValidationResults]] - validation code.  Key subdirectory has scripts which contain unit test scripts for various things.
* [toolbox](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Technical-Overview#toolbox) - Toolbox containing subfunctions used in other routines.
* wikiFigures - Figures for the wiki get moved in here for easy access.
* psychophysics - Publications and data related to the psychophysical experiment we are modeling.
* configuration - Files and templates for ToolboxToolbox.
* deprecated - Old code that either does not work anymore or does not do anything useful.

Key things in these folders are described below.

# Function Descriptions

## scripts
### runAllCalcFromQueue
This function will load any calcParam files stored in the 'Queue' directory defined in 'toolbox/Utilities/setPrefsForBLIlluminationDiscriminationCalcs'.  If no files exist, it will wait until calcParams are set.  Pressing any key while it is waiting will exit the program.

### MasterCalcParamList
This is a script that will generate all the calcParam files currently used in the Brainard lab.

### /FirstOrderModel/runAllFirstOrderCalcs
This function will run the entire model using the calcParams defined in the function itself.  Edit the fields appropriately to run the desired simulation.  Explanation of each field is included in the Matlab function.

## toolbox
### /CalcParams/createCalcParams
This function generates calcParams structs and saves them to the 'Queue' directory.  This allows the user to create a set of different calculations and run them all using runAllCalcFromQueue.  Full documentation on the fields in a calcParam struct can be found in this function.

### /Thresholds/getMeanThresholdFromMultiSample
This function will calculate the mean thresholds of a desired set of data.  Specify the calculation ID's in a cell of strings.  Note that the individual thresholds of the desired calculations must be pre-calculated.  This can be done through runAllFirstOrderCalcs and setting only the CALC_THRESH field to true.

### /Thresholds/thresholdPlotter
This function provides a text based user interface in the command window, allowing the user to plot desired plots of pre-calculated simulations as well as individual psychometric fits for specific illumination/noise level combinations.  **This is currently a work in progress.**

### /Utilities/setPrefsForBLIlluminationDiscriminationCalcs
Edit this file to change where the local cache data should be saved.