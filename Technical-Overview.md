#Introduction
This page serves a technical overview of the project.  The main functions that the user should be interacting with will be introduced here, together with information about how things are organized within the overall project.

The project has the following folders
* tutorials - Tutorial scripts organized according to topic.  
* scripts - Production scripts that implement model calculations, organized according to model version.
* validation - validation code.  Key subdirectory has scripts which contain unit test scripts for various things.
* Toolbox - Toolbox containing subfunctions used in other routines.
* WikiFigures - Figures for the wiki get moved in here for easy access.
* psychophysics - Publications and data related to the psychophysical experiment we are modeling.

Key things in these folders are described below.

**/ToolBox**
* runAllCalcFromQueue.m
* runAllCalculations.m

**/ToolBox/CalcParams**
* createCalcParams.m

**/ToolBox/Thresholds**
* getMeanThresholdFromMultiSample.m
* thresholdPlotter.m

**/Toolbox/Utilities**
* setPrefsForBLIlluminationDiscriminationCalcs.m

#Function Descriptions

###runAllCalcFromQueue
This function will load any calcParam files stored in the 'Queue' directory defined in 'Toolbox/Utilities/setPrefsForBLIlluminationDiscriminationCalcs.m'.  If no files exist, it will wait until calcParams are set.  Pressing any key while it is waiting will exit the program.

###runAllCalculations
This function will run the entire model using the calcParams defined in the function itself.  Edit the fields appropriately to run the desired simulation.  

###createCalcParams
This function generates calcParams structs and saves them to the 'Queue' directory.  This allows the user to create a set of different calculations and run them all using runAllCalcFromQueue.  Full documentation on the fields in a calcParam struct can be found in this function.

###getMeanThresholdFromMultiSample
This function will calculate the mean thresholds of a desired set of data.  Specify the calculation ID's in a cell of strings.  Note that the individual thresholds of the desired calculations must be pre-calculated.  This can be done through runAllCalculations and setting only the CALC_THRESH field to true.

###thresholdPlotter
This function provides a text based user interface in the command window, allowing the user to plot desired plots of pre-calculated simulations as well as individual psychometric fits for specific illumination/noise level combinations.  **This is currently a work in progress.**

###setPrefsForBLIlluminationDiscriminationCalcs
Edit this file to change where the local cache data should be saved.