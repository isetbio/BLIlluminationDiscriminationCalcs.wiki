To help our understanding of how certain methods of classification behave in high dimensionality, we created two scripts, dimensionalityLinearclassifiers.m and linearClassifierTutorial.m, that investigate the classifier behavior as a function of noise type, noise level, and classification method. The two scripts are structured the same, except that one uses distance based classifiers and one uses an SVM derived linear classifier.

In both scripts, randomly generated test data are subjected to the addition of noise in the form of draws from a Gaussian distribution, Poisson distribution, and a Poisson approximation (in the that is a Gaussian with the standard deviation set to the square root of the mean for each vector entry).

Additionally, we specified three directions for the test vector, relative to the comparison vector. The test vector was either a positive extension of the comparison, a negative extension of the comparison, or
orthogonal to the comparison.  The distance between the vectors in all three cases was set to be 0.05 * length of comparison vector.

For the distance based classifiers, the simulation for each trial consisted of two separate noisy draws for the
comparison vector and one noisy draw for the test vector.  One comparison served as the reference.  Whichever of the other comparison and the test was closest in vector distance to the reference was chosen on that trial. If the other comparison was chosen, the result was considered correct.  This models a psychophysical experiment in which the subject sees a comparison, followed by another view of the comparison and the test in random order.  The subject chooses which of the second two stimuli is the same as the initial, reference, comparison.

For the case of the distance based classifiers, only the Euclidian measure was thoroughly explored, although several other measures of distance are coded into the tutorial script and can also be explored if desired. 

For the linear classifiers, the classifier was trained separately for each noise level and type on one set of random draws of equal numbers of comparison and tests, and then its performance was tested on a separate set of random draws.  Percent correct on the test set was computed.  This models a classification experiment where one stimulus per trial is presented, but after the subject is well-trained on the classification.

For the Euclidian measure, accuracy across all three directions for the test vector (positive, negative, orthogonal) the draw from the Gaussian distribution approached fifty percent as the noise factor k increased.  We scaled noise so that a noise factor of 1 corresponds roughly to a noise distribution with standard deviation comparable to the vector length between comparison and test. For all three test directions, this happened at k >= 1000 (p > 0.05) with the exception of Orthogonal k = 1000 dimensionality = 10000.

The results for the Poisson and the Poisson approximation were in agreement with each other across all three directions and will be referred to together in this summary.  With the Poisson noise, only the orthogonal direction showed convergence to fifty percent in high k.  Additionally, the p values showed more likelihood to be below 0.05 considering only results for k >= 1000.  There were 4 cases out of 24 values (8 plots of k >= 1000) for the orthogonal Poisson versus 1 case out of 36 values (12 plots) for the Gaussian draw.  Additional runs may further clarify this observation.

In the case of the positive and negative directions, results differed from fifty percent significantly.  In the positive dimension, increase in dimensionality resulted in an increase of classification accuracy in high
k, approximately 90% at 10000 dimensions.  The reverse occurred in the negative direction, where accuracy reached apprixmately 10% for high k in 10000 dimensions.

Here are the links to the full figures of percents and p values:
[Full Figures](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Full-Figures-for-Euclidian-Distance)

Here is a comparison of when the dimensionality is 10000:
[10000 Dimensions](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Euclidian-Distance-for-10000-Dimensions)

These results make sense when considering that the variance of the distribution scales (broadly speaking) with the length of the mean.  In the orthogonal case, especially in high dimensions, the test vector was not perturbed in a manner that would increase its vector length significantly.  This is analogous to picking two points on a unit circle (because the test we chose is close to the comparison relative to the comparison's length) so that the variance of the Poisson will be fairly similar for test and comparison.  However, when the test vector was either a positive or negative extension of the comparison, its length is also scaled accordingly.  Therefore, when the Poisson noise is multiplied by the noise factor k, one of the noise distributions must grow faster than the other. A distance-based classifier, which is non-linear, can take advantage of this asymmetry.  Its ability to do so appears to be better in higher-dimensional spaces, all else equal.  The slightly counter-intuitive (or at least, naively counter-intuitive) feature of this is that you can't swamp the performance of the distance-based classifier by just adding more Poisson-like noise.  

For the SVM, a training set of 2500 vectors comprising of half comparison and half test vector was created for each combination of testing conditions.  The training set was created separately for each noise type and level.

Once trained, the SVM was tested with test sets also consisting of half comparison and half test vectors.  The SVM approached 50% accuracy at k = 10000 for all three directions and noise distributions.  Looking at the p values, there were 4 cases out of 72 (36 plots) where p < 0.05.  As with the Euclidian measure, the percent correct between the Poisson and the Poisson approximation were very similar.

Here are the links to the full figures of percents and p values: [Full Figures](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Full-Figures-for-SVM)

Here is a comparison of when the dimensionality is 10000:
[10000 Dimensions](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/SVM-at-10000-Dimensions)

This result can explained by the SVM creating a hyperplane using support vectors to classify the test sets.  Since this hyperplane is fixed, it is expected that increasing the noise distribution will eventually result in
the case where the distance of the comparison and test vectors to the hyperplane is small relative the size of their noise clouds.  In this case, a series of random draws with large enough noise should result in essentially equal numbers of vectors on both sides of the plane for both comparison and test. That is, a linear classifier cannot take advantage of the noise asymmetry the way the distance-based classifier can.
from both sides of the hyperplane.