# Atlas Merger

A script for merging volumetric segmentations from multiple NIfTI images.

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

The Merger works by adding the new regions on top of each other, layer by layer, overwriting previously defined regions in the process (unless otherwise specified). In the example above, we import all delineations from the latest atlas release, including e.g. the thalamus. In step 2, we add new regions that belong to the basal ganglia. Then in step 3, we erase those parts of the thalamus that have been further subdivided, and replace them with the new, more detailed version. 

The question then arises, what to do when you run into conflicting boundaries. Newer, more refined delineations of a given anatomical region may be smaller or larger compared to the first version of that region. This may result in extra material "sticking out" from below the new delineation, or the new delineation overflowing to neighboring regions. Therefore it is important to carefully consider the order of the merging layers, and looking into collisions between regions.



## Merging Procedure / Workflow

The Merger requires the following **inputs**:

- NIfTI volumes: **base file** (also known as the root file, or original atlas file), and **segmentation files** for each layer (e.g. new atlas versions)
- **mapping file**: this is the configuration file describing the order in which merging should take place

<u>How to run the Merger:</u> once all parameters are set up (see below), the Merger can be started from a batch file (merge.bat). This file needs to be edited according to the needs of the actual merging procedure.

The Merger's **output** is a new NIfTI volume containing the merged version of the specified inputs, according to the recipe provided in the mapping file.

File handling: the Merger looks for files in the folder it is started from. It is best if you copy all the files you need in here and follow a sensible naming convention.



### Preparing the mapping file

The mapping file contains all the settings for how the merging process should happen and what to do in case of conflicts. It is a sort of recipe describing each merging step.

To set up the mapping file, the most convenient option is to use a spreadsheet editor such as Excel, OpenOffice Calc or Google Sheets, and when all set, save the result in a text file (the format must be .txt).

You can use [this example file]() as a starting point.

#### 1. Base file

The first column in the mapping file represents the first step of the process, before any merging takes place. This will open the atlas file you want to use as the basis of your merging operation (typically your latest released atlas version, or "ground truth").

The mapping of the base file will usually be 1:1, that is, map every label onto itself (unless you want to omit/delete some labels on purpose).

#### 2. Merging steps

For each consecutive merging step, create a new column, under the name of the NIfTI file where your new anatomical delineations are stored. These delineations will then be merged on top of the base file or the result of the previous step.

#### 3. Settings

For each individual label, you can control whether you want to include it in the merging process or not, and if not, should it be transparent (keep the original label from the base file / previous step), or do you explicitly wish to delete it (resulting in zeroes, as if that region was completely empty). It is also possible to specify a list of labels you allow to be overwritten, while others should be untouched.

For details, see the [section below](#Settings).

#### 4. Creating the .txt file

Once you are finished defining all the merging steps and label settings, you need to save the file in a format the Merger can read. This will be a plain text file:

1. Create a new file in Notepad.
2. Select the first column in your spreadsheet, from the file name and all the way down the label list. Copy and paste it into Notepad.
3. Select the second, third etc. columns and add them at the end of the text file.
4. Replace tabs with spaces: select a tab character (e.g. before ->) and copy it. Go to Find - Replace (Ctrl + H) and paste the tab into the "Find what" field. Add one space in the "Replace with" field. Click Replace All.
5. Save the file (remember to use the .txt extension). Note the file name as you'll need it for the next step.

The result should look something like [this]().

### Setting up the batch file (command line parameters)

The purpose of the Merger batch file is to make it easier to start the Merger without having to type into the command line. Parameters can be added beforehand by editing the .bat file in e.g. Notepad, saved, and then the .bat file can be run simply by a double-click.

The merge.bat file contains a single line, with three parameters (root, target, script):

```cmd
@bin\java --module merger/niitools.MergeScript "root=WHS_SD_rat_atlas_v4_gamma-step1.nii.gz" "target=WHS_SD_rat_atlas_v4_gamma-step2.nii.gz" "script=mapping-WHS-v4-gamma-step2.txt"
```

- ```root```		The name of the NIfTI volume you wish to use as the base file.
- ```target```    The name of the result file at the end of the merging process, where the results should be saved. (This is a file that does not exist yet.)
- ```script```     The mapping file that defines what merging steps are to be taken, and in which order. This is a simple text file.

Note the quotation marks around each parameter. " "



### Results

The main result of the merging process is a NIfTI volume containing the merged version of the segmentations.

NOTE: The Merger does not generate label description files for the new (merged) volumes. These need to be assembled manually.





---

### Settings

https://github.com/Neural-Systems-at-UIO/Atlas-support/issues/4

- New command for script: `mask` followed by space or comma separated list of identifiers which can be overwritten by the current file
- Zeroing: mapping to 0 still means "do not do anything" for compatibility reasons, but mapping to `-1` will write zero to the output.

Example:

```
...
file something.nii.gz
mask 58 63
map 0 -> 0
map 72 -> -1
map 73 -> 80
```

will overwrite structure identifiers 58 and 63 only, remapping 72 to 0, 73 to 80 and ignoring zeros (where `something.nii.gz` contains a zero, the original 58 or 63 will be preserved). Merger still expects a mapping for all identifiers present in the input files, here they are cut away for the sake of brevity.