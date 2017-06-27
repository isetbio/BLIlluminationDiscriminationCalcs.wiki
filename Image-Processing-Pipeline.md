The image processing pipeline involves three steps: RGB to scenes, scenes to optical images, and optical images to isomerizations. The outputs of the first two steps are cached on the disk in the interest of saving compute time and because the output files can be rather large. The isomerizations are calculated during runtime. Although it is possible to cache the isomerizations, there may be use cases where we would want to perform the calculation with the same spatial densities but different spatial distributions. Therefore, it seemed to most sensible to keep this part within runtime.

### RGB to ISETBIO Scenes
To generate ISETBIO scenes from a set of RGB images use the `runAllFirstOrderCalcs` script. There is a `CACHE_SCENES` flag at the start of the for loop. Additionally, there is a flag to set whether to overwrite any existing scenes previously cached for that particular set of parameters. 

### Scenes to Optical Images

### Optical Images to Isomerizations