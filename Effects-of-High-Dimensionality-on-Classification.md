###Introduction

To help our understanding of how certain methods of classification behave, and in particular how they behave for spaces with high dimension, we created two scripts, linearClassifierTutorial.m and distanceBasedClassifierTutorial.m, that investigate such behaviors. 

Both scripts have the same basic structure and investigate how noisy draws from two distributions can be classified, as a function of the amount and type of noise, the mean difference between the distributions, and the dimensionality of the stimulus space.  The scripts differ in how the classification is done.

In both scripts, two stimulus classes are defined.  We start with the comparison distribution, whose mean is on the unit circle.  We then create a test vector mean, by perturbing the mean of the comparison distribution.  We can make the test vector correspond to an increase in vector length, a decrease in vector length, or head in a direction orthogonal to the test.  By default we study test perturbations whose length is 5% of the comparison mean. 

The two classes to be discriminated are specified as noisy draws from the comparison and test distributions.  Noise can be iid Gaussian, Poisson or the Gaussian approximation to the Poisson (Gaussian with standard deviation in each dimension set to the mean in that dimension).  In addition, we have a parameter that scales the size of the noise.  Setting the noise scaling parameter (k) to k=1 makes the standard deviation of the noise roughly equal to the distance between the mean of the comparison and test vectors.  The tutorial scripts themselves provide more detail.

##Distance based classifier

The distance based classifier models an experiment where a draw from the comparison is provided, along with another draw from the comparison and a draw from the test.  The classifier tries to decide which of the latter two is from the comparison distribution and works in a memoryless fashion.  On each trial, the distance between the known (first) comparison and the other two stimuli is computed, and the classifier chooses the one that has the smallest distance.  It is correct if this is the second draw from the comparison.  We have only explored the Euclidean distance metric in any detail, although the code implements other metrics as well.

For the Euclidian measure, across all three directions for the test
vector (positive, negative, orthogonal) the draw from the Gaussian
distribution approached fifty percent as the noise factor k increased.
In all three directions, this happened at k >= 1000 (p > 0.05) with the
exception of Orthogonal k = 1000 dimensionality = 10000.  The draw from
the Poisson and the Poisson approximation were agreeable to each other
across all three directions and will be referred to together in this
summary.  With the Poisson noise, only the orthogonal direction showed
convergence to fifty percent in high k. 

In the case of the positive and negative directions, results differed
from fifty percent significantly.  In the positive dimension, increase in
dimensionality resulted in an increase of classification accuracy in high
k, approximately 90% at 10000 dimensions.  The reverse occurred in the
negative direction, where accuracy reached apprixmately 10% for high k in
10000 dimensions.

Here are the links to the full figures of percents and p values:
[Full Figures](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Full-Figures-for-Euclidian-Distance)

Here is a comparison of when the dimensionality is 10000:
[10000 Dimensions](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Euclidian-Distance-for-10000-Dimensions)

These results make sense when considering that the Poisson distribution
scales with the length of the mean.  In the orthogonal case, especially
in high dimensions, the test vector was not perturbed in a manner that
would increase its vector length significantly.  This is analogous to
picking two points on a unit circle.  However, when the test vector was
either a positive or negative extension of the comparison, its length is
also scaled according.  Therefore, when the Poisson noise is multiplied by the
noise factor k, one of the noise distributions must grow faster than the
other.  This results in extremely skewed accuracy results in high
dimensions where the growth of the noise is amplified due to the
dimensionality.

For the SVM, there were to methods to training.  One was to train the SVM
with data at the adjusted k = 1 value and use the same SVM for
classifying data from all noise levels.  The second method was to train a
new SVM for each noise level for classification.  In both the positive
and negative perturbation directions, the method of training a new SVM
for each noise level (TpN) performed worse in high dimensions of 1000 and
10000.  This is noticeable at k = 100 and k = 10000.  Both the TpN and
non-TpN show a pattern of increasing classification accuracy as the
dimensionality increases.  The behavior of the TpN method relative to the
non-TpN method is different for the orthogonal case.  Here, the TpN
performs with high classification accuracy at k <= 100 for all
dimensions, a behavior not present in the positive and negative cases.
Additionally, while the TpN accuracy increases with dimensionality, the
non-TpN accuracy actually decreases with increased dimensionality.

Figures for SVM Trained per Noise Level: [Full Figures](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Figures-for-SVM-Trained-per-Noise-Level)

Figures for SVM NOT Trained per Noise Level: [Full Figures](https://github.com/isetbio/BLIlluminationDiscriminationCalcs/wiki/Full-Figures-for-SVM-NOT-Trained-per-Noise-Level)
