### Thresholds
There are several functions included in this toolbox for plotting and viewing thresholds extracted from the model data. These include functions that plot individual psychometric fits as well as functions that plot the thresholds extracted against the noise factor. Each function is self-documented so refer the relevant function for details. Below is a list of important functions with a brief summary of their purpose:

<br>

`browseSingleThresholds` - Provides user controls to browse through the set of all threshold fits for a particular set of calculations.

`plotAllThresholds` - Plots thresholds against noise for a particular set of calculations.

`plotThresholdForMeanPerformance` - Calculates the thresholds for the mean performance over a set of calculations.

<br>

These as well as other plotting functions reside in the Plotting folder within the toolbox folder.

### Fitting to experimental data
There are three scripts in this repository that fit the model data to the experimental data. This is done by finding the noise factor value which minimizes the squared error between the two sets of thresholds. These scripts live in the `scripts/ModelFitting` subdirectory. They perform fits using a uniform averaging of patches, fixation weighted averaging, and fitting to the surface chromaticity varying experiment.