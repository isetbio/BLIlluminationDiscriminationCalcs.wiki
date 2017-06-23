### Introduction

To help our understanding of how certain methods of classification behave, and in particular how they behave for spaces with high dimension, we created two scripts, linearClassifierTutorial and distanceBasedClassifierTutorial, that investigate such behaviors. 

Both scripts have the same basic structure and investigate how noisy draws from two distributions can be classified, as a function of the amount and type of noise, the mean difference between the distributions, and the dimensionality of the stimulus space.  The scripts differ in how the classification is done.

In both scripts, two stimulus classes are defined.  We start with the comparison distribution, whose mean is on the unit circle.  We then create a test vector mean, by perturbing the mean of the comparison distribution.  We can make the test vector correspond to an increase in vector length, a decrease in vector length, or head in a direction orthogonal to the test.  By default we study test perturbations whose length is 5% of the comparison mean. 

The two classes to be discriminated are specified as noisy draws from the comparison and test distributions.  Noise can be iid Gaussian, Poisson or the Gaussian approximation to the Poisson (Gaussian with standard deviation in each dimension set to the mean in that dimension).  In addition, we have a parameter that scales the size of the noise.  Setting the noise scaling parameter (k) to k=1 makes the standard deviation of the noise roughly equal to the distance between the mean of the comparison and test vectors.  The tutorial scripts themselves provide more detail, and may be of interest to those learning about machine classification particularly as applied to modeling human performance.

### Distance-Based Classifier

The distance-based classifier models an experiment where a draw from the comparison is provided, along with another draw from the comparison and a draw from the test.  The classifier tries to decide which of the latter two is from the comparison distribution and works in a memoryless fashion.  On each trial, the distance between the known (first) comparison and the other two stimuli is computed, and the classifier chooses the one that has the smallest distance.  It is correct if this is the second draw from the comparison.  We have only explored the Euclidean distance metric in any detail, although the code implements other metrics as well.

The [ distanceBasedClassifierTutorial ](http://isetbio.github.io/BLIlluminationDiscriminationCalcs/tutorialdocs/classifiers/distanceBasedClassifierTutorial/distanceBasedClassifierTutorial.html) is published here. The figures look a little funny in the published version, perhaps because we ran that with a reduced set of parameters to save time.

For the Euclidian measure, across all three directions for the test
vector (positive, negative, orthogonal) performance for iid Gaussian noise approached fifty percent as the noise factor k increased. In all three directions, the drop to 50% happened for k about 100 (p > 0.05) and this was true for all dimensions of the stimulus space studied (10 through 10000).

Performance for the Poisson and Poisson approximated with a Gasussian were similar to each other for all cases.  For Poisson noise, pefrormance converged to 50% only when the test was in the orthogonal direction, for which performance resembled the Gaussian case studied above.

For the positive and negative test excursions, performance for the Poisson case reach asymptotes different from 50% as noise increased, with the effect becoming more exaggerated as dimensionality increased.  For example, classification performance was approximately 90% for stimulus dimension 10000, for the highest k studied (100000).  For the negative test excursion, the asymptote was approximately 10% rather than 90%.

[Performance figures for distance-based classifier](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Full-Figures-for-Euclidian-Distance).  These figures show percent correct versus noise level for the various cases discussed above.

These results make sense when considering that the Poisson distribution
scales with the length of the mean.  In the orthogonal case, especially
in high dimensions, the test vector was not perturbed in a manner that
would increase its vector length significantly.  This is analogous to
picking two points on a unit circle.  However, when the test vector was
either a positive or negative extension of the comparison, its length is
also scaled accordingly.  Therefore, when the Poisson noise is multiplied by the
noise factor k, one of the noise distributions must grows faster in variance than the
other.  This means that there is an increasing separation between draws from the two categories with increasing noise factor, because the more extreme draws tend to belong to one class.  The distance based classifier can take advantage of this information, but in one case (the negative excursion) it gets the sign of the classification backwards.

### Linear Classifier

The tutorial script uses Matlab's implementation of a support vector machine (SVM) to train and use a linear classifier.  Here we imagine that the psychophysical experiment is a classification experiment, where one stimulus from either the comparison or test distribution is presented on each trial and the subject indicates which.  The classifier is trained using a training data set with equal number of draws from comparison and test distributions and evaluated using a separate data set.  The same conditions as for the distance-based classifier are explored.

The [ linearClassifierTutorial ](http://isetbio.github.io/BLIlluminationDiscriminationCalcs/tutorialdocs/classifiers/linearClassifierTutorial/linearClassifierTutorial.html) is published here.  The figures look a little funny in the published version, perhaps because we ran that with a reduced set of parameters to save time.

A feature of a linear classifier is that it will not be able to take advantage of a difference in noise variance the way the distance-based classifier can.  So we do expect performance for the linear classifiers to asymptote to 50% as the noise variance increases.

For the SVM linear classifiers, we tried two methods of training.  One was to train the SVM with data at the adjusted k = 1 value and use the same SVM for classifying data from all noise levels.  This basically trains in a relatively low noise regime where there is plenty of signal to train the classifier.  As noise increases, we expect this to continue to work pretty well, because the best hyperplane separating the two classes seems unlikely to shift much as we simply amplify the noise.

The second method was to train a separate SVM for each noise level.  This seemed to us like it would optimize performance, but in practice it isn't clear that the SVM can learn well when noise levels are huge.  That is, if there is so much noise that the two classes essentially overlap completely in terms of their mean locations, the training may not be able to find a good separating plane and performance could be worse in practice than what we find for the classifier trained at low noise.

In all cases, performance of the linear classifiers asymptotes to 50% as the noise level increases, as expected.  In addition, careful comparsion of the figures across the two methods of training shows that the method of training a new SVM for each noise level (TpN) generally performed worse starting at a noise level of k = 100. This is fairly consistent across all stimulus dimensionalities and for all three stimulus perturbation directions.

A second observation is that the non-TpN classifier shows a pattern of increasing classification accuracy as the dimensionality increases. This is consistent with the idea that as the dimensionality increases, we are in effect getting more data with roughly the same amount of information per dimension, so that in principle it is possible to average out the noise more effectively. An increase in performance with dimensionality is also seen in some cases with the TpN classifiers.

[Performance figures for SVM linear classifier, NOT Trained per Noise Level (non-TpN)](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Full-Figures-for-SVM-NOT-Trained-per-Noise-Level).  These figures show the results when the SVM is trained on a single (low) noise level case.

[Performance figures for SVM linear classifier, trained per Noise Level (TpN)](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Figures-for-SVM-Trained-per-Noise-Level).  These figures show percent correct versus noise level when the SVM is trained separately at each noise level.

#### Linear classifiers in a bit more detail

We looked in a little more detail at how the linear classifiers are working, by examining the classification boundaries found by the SVM.

[These figures](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Effect-of-Training-Method) show the classification boundaries for k = 100 and dimensionality 1000, for the orthogonal test perturbation.  When the classifier is trained for low noise, the boundary is in a sensible position.  But when it is trained for the noise level shown, the plane is offset towards one class, indicating a bias, and also rotated relative to the vector joining the class means.  Basically, the SVM has not learned the best plane in this case, presumably because the increased noise prevents it from doing so effectively given the size of our training set.  This illustrates a case in which the SVM fails to learn the best available linear classifier, a cautionary note to keep in mind.

Another effect we observed with high dimensionality is the 'stratification' of Poisson noise draws.  This effect only occurs when the dimensionality is 10000 and only in the negative and positive perturbation directions.  What we see is that when we view the stimuli as we did above, the data cluster into discrete clumps or strata. We are not clear on the cause of this effect, although it may be related to the fact that draws from a Poisson are constrained to be integers. This effect is only present in the Poisson noise case and does not seem to be unique to the two arbitrary axes we chose to view the high dimensional data, as the effect can be seen when plotting with other sets of axes.  It also appears at all noise levels.  It should be also noted that the lack of stratification in the orthogonal direction occurs only when the vector space has been transformed to use the vectors forming the hyperplane as a basis. In the original basis, this effect is present in all three directions.

[Some figures related to the stratification](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Poisson-Noise-Stratification-in-High-Dimensions) are shown here.

The entire set of figures similar to the ones above are available as pdf's in the HyperplaneFigs folders in each of the SVM output directories in the tutorial source code folder.

### Discussion

These tutorials have us feeling that we understand fairly well how the classifiers are working.  The tutorials will let us explore in the future questions such as how does SVM training vary with size of the training set.

The fact that SVM training does not work well at high noise levels is cautionary, but probably reasonable.  Performance for a good linear classifier at high noise levels is not much above chance, and a human would probably have a very hard time learning to classify stimuli if given classes where optimal performance did not differ much from chance.

It is also useful to understand that optimal classifiers can take advantage of information carried by asymmetric variance.  Whether and when humans can do this is something to bear in mind as we consider how to model human performance with machine classifiers.