
<object data="BLIlluminationDiscriminationCalcs/wikiFigures/overviewSchematic.pdf" type="application/pdf" width="700px" height="700px">
    <embed src="BLIlluminationDiscriminationCalcs/wikiFigures/overviewSchematic.pdf">
        This browser does not support PDFs. Please download the PDF to view it: <a href="BLIlluminationDiscriminationCalcs/wikiFigures/overviewSchematic.pdf">Download PDF</a>.</p>
    </embed>
</object>




# Introduction
This page serves a technical overview of the project.  The main functions that the user should be interacting with will be introduced here, together with information about how things are organized within the overall project.

The project has the following folders

* [scripts](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Technical-Overview#scripts) - Production scripts that implement model calculations, organized according to model version.

* [toolbox](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Technical-Overview#toolbox) - Toolbox containing subfunctions used in other routines.
* configuration - Files and templates for ToolboxToolbox.
* deprecated - Old code that either does not work anymore or does not do anything useful.
* psychophysics - Publications and data related to the psychophysical experiment we are modeling.
* tutorials - Tutorial scripts organized according to topic.  
* validation - validation code.  Key subdirectory has scripts which contain unit test scripts for various things.
* wikiFigures - Figures for the wiki get moved in here for easy access.

Key things in these folders are described below.

# Function Descriptions

## scripts
### runAllFirstOrderCalcs
This function runs the computational observer model computations for a single set of parameters. Its sister function `runAllFirstOrderCalcsParallel` is meant to be used for large sets of images which would otherwise share the same calculation parameters. A key difference between the two functions is that `runAllFirstOrderCalcs` allows for different `calcIDStr` variables while `runAllFirstOrderCalcsParallel` does not. Instead, it looks for a series of folders in the optical image directory with a shared root label, e.g. imagefolder1, imagefolder2, etc. and loads the optical images accordingly. See these two functions for more detailed information.

### UniformMeanModelFit / WeightedMeanModelFit
These two functions perform the same purpose: fitting the model data to the experimental data. As their naming scheme suggests, one uses the naive aggregation over all the patches in a scene while the other uses only those that subjects fixated at during the experiment. 

## toolbox
### getTresholdsForMeanPerformance

### browseSingleThresholds