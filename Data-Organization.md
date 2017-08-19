### Directory Structure
Running the `setUpDirectories` function should have created new subdirectories in whatever folder you have designated to be the shared root for the data storage for this project (see [[Installation Guide|Installation Guide]] if you have not yet done so). In case anything ever breaks and re-running the function does not fix it, below is the expected directory structure:

```
root
  |- IBIO_analysis
    |- BLIlluminationDiscriminationCalcs
      |- OpticalImageData
      |- SimpleChooserData
  |- IBIO_data
    |- BLIlluminationDiscriminationCalcs
      |- CalData
      |- ImageData
      |- SceneData
```
**Note:** `root` here refers to the designated shared root directory for data.

Within the folders `ImageData`, `SceneData`, and `OpticalImageData` lie sets of images used for the calculation cached at various points of the processing pipeline. Each complete set of images must reside in a subdirectory for each of the folders mentioned. The structure is identical for the three folders and, using `ImageData` as an example, would be as follows:

```
ImageData
  |- ImageSet
    |- BlueIllumination
    |- GreenIllumination
    |- RedIllumination
    |- Standard
    |- YellowIllumination
```
**Note:** the `ImageSet` directory can be a name of your choosing and is only serving as an example here.

### File naming conventions
There are some constraints placed on the file naming scheme for the stimulus images and other data files down the processing pipeline for both coding convenience and to allow checking in case files are misplaced.

Within each of the five subdirectories (e.g. `BlueIllumination`) of a set of images, the file names must be in alphanumerical order (image1, image2, etc.). Furthermore, each image must be stored as a Matlab .mat file. If the image is not the only variable contained in the .mat file, then the image variable name must end in 'RGB'.

In the case that you starting with either ISETBIO scene or optical image files (which are created from the image files), there is a slight changed to the file naming requirements. The files must still be in alphanumerical order, but now there is the additional requirement that the files end in 'Scene.mat' or 'OpticalImage.mat', respectively. Furthermore, the processing code will not accept any .mat file that contains additional variables beyond the scene or optical image struct.

If you are starting with just the RGB images, then the naming schema will be automatically taken care of by the code when the scene and optical image files are created. Note that any scene generated from an image in this project will have the same filename with the addition of 'Scene.mat', and any optical image generated from a scene file in this project will have 'OpticalImage.mat' instead of 'Scene.mat' at the end.
