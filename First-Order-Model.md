###Introduction

We used ISETBIO to analyze how computational observer performance in the illumination discrimination task depends on the color direction of the illumination change.  We started with what we might call a first order calculation, considering the information available in the cone isomerization rates but without worrying about fixational eye movements. To model the effect of saccades, we averaged results over 15 different patches chosen randomly from the experimental image.  The only constraint was that the chosen patches should have no overlaps.  The idea here is that discrimination will be dominated by cones in the central fovea and the these sample information from different image regions over time.

The entire calculation process is handled in the 'runAllFirstOrderCalcs' file located in the project's scripts/FirstOrderModel folder.  This page describes the steps in the calculation.  These are

* Convert stimulus RGB images to ISETBIO scenes.
* Compute the optical (retinal) image from the scene.
* Compute the sensor (isomerizations) image from the optical image.
* Apply a classifier to compute percent correct for psychophysical stimuli.
* Fit psychometric functions to the computed percent correct data to extract thresholds.

Because human performance at the light levels we are working at is not limited by isomerization noise, we have to add a parameter that scales up the noise.  This parameter, in essence, models an omnibus loss of information by post-receptoral processes.  The calculations are done for a number of values of this parameter, and we find the value that provides a good overall fit to the human data.

See the technical section in the side bar menu for information on the implementation, how to run stuff, etc.

###Converting RGB Images to Isetbio Scenes

The first step is to convert the stimulus RGB images from the experiment into ISETBIO scenes.  The scene describes our image data as spectral radiance in quantal units.  This quantal data will eventually be used to calculate isomerizations. The data for the images are stored in the ImageData folder on the 'Data' path defined by settings in function 'toolbox/Utilities/setPrefsForBLIlluminationDiscriminationCalcs'.  They are separated by illumination color.  The reason we use a separate folder is that these files are pretty big and it is not a good idea to keep them inside a gitHub repository.  We are trying to develop tools that make it easy for us to share big files that go with code on github.  If you find yourself needing these files, email [David Brainard](brainard@psych.upenn.edu).

The function 'toolbox/ImageCaching/convertRBGImagesToSceneFiles' will convert all images into ISETBIO scenes.     Scene data is stored in folders labelled by color in the SceneData folder on the same 'Data' path as the input images. Destination folders are automatically generated if not found.  The scenes are generated through the ISETBIO function 'sceneFromFile'.  Refer to this function for more information.  The calcParam input defines some settings when running the conversion, such as the wavelength sampling.  This input contains parameters for the entire calculation, many of which are not used in this function.  For an example, look in 'runAllFirstOrderCalcs'. 

At this step, we select a small portion of the stimulus image for further analysis, as using the whole image will crush our computers.  This is the reason we are sampling 15 patches from our image and averaging the results.

###Converting Scenes to Optical Images

The next step is to convert the scenes into ISETBIO optical images.  These optical images describe the spectral irradiance arriving at the retina.  They will be converted to sensor images when running the model so that different types of sensor specifications may be used.  The optical image settings used are the default 'human' settings in the ISETBIO function 'oiCreate'.  Optical images generated will be cached and in the OpticalImageData folder on the 'Data' path.  The function 'toolbox/ImageCaching/convertScenesToOpticalimages' will load the corresponding scenes and convert them to optical images.

###Generating Data Using the First Order Model  

This part of the calculation is run entirely through 'toolbox/FirstOrderModel/firstOrderModel'.  This function takes in calcParams to define the number of iterations to test the model per illumination level/k-value combination.  The calcParams also define properties of the sensor.  Additionally, it possible to only run the model on only one color direction instead of all four by setting an optional input flag.

Our model will generate the ISETBIO sensor images using the cached optical images.  One target image and two comparisons will be generated.  As in the psychophysical experiment, one of the comparisons is the identical illumination as the target.  The rendering process used to generate the images does not guarantee exact pixel to pixel equivalence between images rendered.  That is, there is some rendering noise.  A good classifier can pick up on this noise, even though it is essentially not visible to people.  Therefore, to address this rendering noise, we choose our target and the identical comparison from a pool of the same scene rendered several times.

The model will add Poisson noise to simulate uneven photon arrival rates.  This Poisson noise is scaled by the Kp factor.  If Kg is defined to be greater than 0, Gaussian noise with the standard deviation equal to the square root of the mean of the pool of target images will be added but with the standard deviation scaled by Kg.  The two noise types can be added individually or concurrently.  Our model decides which comparison stimulus to choose based on the Euclidian distance between the target and comparison isomerization images once the noise is added. The number of iterations to run the model is defined in calcParams.  The noise added each iteration will be different so that we get an accuracy rating.  See the [section on classifiers](Classification Tutorials) to learn more about this machine classification method.

### Interpreting Data from the First Order Model

'toolbox/Thresholds/thresholdCalculation' will fit each data set generated by the first order model.  The data set consists of percent correct versus stimulus difference, and this simulated psychometric function is fit with a cumulative Weibull function.  Plots of these fits are generated and can be examined. [Psychometric fits can be found here](First Order Model Psychometric Functions).

The fit psychometric functions are used to estimate a 70.9 percent discrimination threshold for each illuminant color direction and noise level, and a plot of thresholds versus the noise parameter can be made for all four colors.  These points are fit with a smooth curve, a low order polynomial.  Exactly what is plotted may be controlled by flags in the code. [A plot of the thresholds for all four directions can be found here](First Order Model Thresholds).

###First Order Model Fit to Psychophysical Data
The first order model returns a good fit to the psychophysical data when the Kp noise factor is 3.2 and a Kg of 0.  This means that the Poisson noise has been scaled by a factor of 3.2.  The model was run using integer intervals for the noise factor, so the weighted average of the thresholds at 3 and 4 was used as the estimated threshold at 3.2.  [The fitted plot can be found here](First Order Model Fit to Psychophysical Data).  The thresholds used for this fit were the averaged thresholds from the 15 patch samples.