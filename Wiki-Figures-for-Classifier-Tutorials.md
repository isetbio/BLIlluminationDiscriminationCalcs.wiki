
## Introduction

The figures for the classifier tutorials section of this wiki were created by running the tutorials with certain sets of parameters and then putting them into a directory for the wiki.  The instructions below will give you a fighting chance at recreating the figures.

## Generating PNG files

The tutorials produce .fig files, which are a form that Matlab understands.  We need to put these into .png format for the wiki.  To produce the .fig files, run the tutorials with the following parameters:
  * dimensionalities = [10 100 1000 10000]
  * noiseFactorKs = [1 10 100 1000 10000 100000]
  * nSimulatedTrials = 1000
  * nSimulations = 10

This must be run for each of the three perturbation directions which can be set using the variable 'testVectorDirection' in both tutorials.  Additionally, for the SVM tutorial, run once with 'trainPerNoiseLevel' set to true and once with it set to false.

Run the file toolbox/ClassifierTutorialUtils/generateClassifierTutorialWikiFigures.  This will pull the .fig files (percent correct and p value only) from the respective tutorial data folders, MatlabSVM_Pos… etc. and store them as PNG files in subfolders in the wikiFigures directory.

For other plots (see list below), put the desired .fig files in a folder.  Then run toolbox/Utilities/generateWikiFigures using the path to the folder as the input.  This function will make a folder of the same name in wikiFigures containing PNG versions of the original plots.

In an emergency situation, it is possible to manually open the .fig in matlab and use FigureSave to save it as a PNG file.  Then, store in the desired subdirectory in wikiFigures.

The following folders in the wikiFigures directory were created manually.
* LopsidedHyperplane
  * Orthogonal Noise100Dim1000 for TPN and non TPN
* Stratification of Poisson Data
  * Negative Noise100000Dim10 Noise100000Dim10000 Noise1Dim10000 non TPN
  * Orthogonal Noise100000Dim10000 non TPN

## Linking to Images on GitHub

The links should be in place on the wiki already, but if they vanish you can recreate them by hand.

Once you have your PNG's, go onto the Github website that contains project.  On the code page, navigate to your PNG files, which should be within the wikiFigures folder.  When you open a PNG, on the top right of the image window, there should be a button called 'RAW'.  Click on this and use the URL on the wiki, as the link for adding an image on a wiki page.