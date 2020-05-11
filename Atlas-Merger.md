This wiki page describes the use of the Merger script for merging volumetric segmentations from multiple NIfTI images.

[\\\win-evs\nesys\NESYS_Tools\Merger](\\win-evs\nesys\NESYS_Tools\Merger)



## Background

Volumetric brain atlases such as the [Waxholm Space atlas of the Sprague Dawley rat brain](https://www.nitrc.org/projects/whs-sd-atlas) are developed by adding new anatomical delineations to the NIfTI segmentation file, and thereby changing existing boundaries in the atlas. When such developments are carried out in a collaborative manner, multiple atlas versions co-exist during the delineation phase, which then have to be merged to create a new atlas release. 

While all atlas versions are based on the same MRI template, and consequently have the same dimensions, conflicts may arise between the boundaries of individual anatomical regions. The Merger is a command-line script developed for resolving such conflicts and merging several atlas versions into one final segmentation.



## Installation

Copy the entire Merger folder to a place on your local hard disk where you have write permissions. The folder contains all files required for running the Merger, including the Java Virtual Machine.

**Compatibility note**: The current version of the Merger is for Windows only.



## How to use the Merger

The Merger works only with NIfTI volumes that have the same voxel dimensions (width, height, depth, and voxel size). Different versions of the same atlas segmentation will always match this criteria.

To get started with the Merger, you first have to understand its working logic, and prepare the necessary parameter files describing what the Merger should do when conflicts arise between different anatomical boundaries. 

Note that once the merging process is complete, a thorough validation of the resulting merged atlas file should be carried out, as manual corrections may be required in some regions.



### Working logic

When several versions of the same atlas have to be merged, priorities for importing boundaries from each individual file have to be set before the merging process is initialized. Typically, the last major release of the atlas can be taken as a starting point (base file), as most anatomical regions will not have changed compared to this version, and can thus directly be imported. New anatomical boundaries from multiple collaborators (or atlas versions) can then be added step by step on top of this base file.

The logic behind the merging process can be illustrated by building several layers on top of each other, and from each layer taking those anatomical regions that have been improved in the corresponding atlas file.

**For example:**

1. Base layer: latest atlas release (v3)
2. First layer: new delineations in the basal ganglia
3. Second layer: new subdivisions of the thalamus
4. Third layer: new anatomical regions added to a previously uncharted area of the atlas

The Merger works by adding the new regions layer by layer, overwriting previously defined regions in the process (unless otherwise specified). In the example above, we import all delineations from the latest atlas release, including e.g. the thalamus. Then in step 3, we erase those parts of the thalamus that have been further subdivided, and replace them with the new, more detailed version.

(...)

