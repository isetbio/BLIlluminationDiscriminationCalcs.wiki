# Introduction

We used ISETBIO to analyze how computational observer performance in the illumination discrimination task depends on the color direction of the illumination change. We approach this problem by training a support vector machine (SVM) to classify between cone isomerization signals corresponding to the different stimuli used in the task. To prevent the calculations from overwhelming our available compute resources, we had to split the scene into many small patches. Each patch went through the same processing pipeline as shown in the schematic below. 

The steps in the processing pipeline are

* Convert stimulus RGB images to ISETBIO scenes.
* Compute the optical (retinal) image from the scene.
* Compute the isomerizations from the optical image using a cone mosaic.
* Apply a SVM to compute percent correct for psychophysical stimuli.
* Fit psychometric functions to the computed percent correct data to extract thresholds.

<p align="center">
<img src="https://github.com/isetbio/BLIlluminationDiscriminationCalcs/blob/master/wikiFigures/overviewSchematic.png" >
</p>


# Directories
This page serves a technical overview of the project.  The main functions that the user should be interacting with will be introduced here, together with information about how things are organized within the overall project.

The project has the following folders

* **scripts** - Production scripts that implement model calculations, organized according to model version.

* **toolbox** - Toolbox containing subfunctions used in other routines.
* **configuration** - Files and templates for ToolboxToolbox.
* **deprecated** - Old code that either does not work anymore or does not do anything useful.
* **psychophysics** - Publications and data related to the psychophysical experiment we are modeling.
* **tutorials** - Tutorial scripts organized according to topic.  
* **validation** - validation code.  Key subdirectory has scripts which contain unit test scripts for various things.
* **wikiFigures** - Figures for the wiki get moved in here for easy access.

