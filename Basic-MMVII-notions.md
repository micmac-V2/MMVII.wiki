## Files Organization

**MMVII** is usually used from command line, the current directory being where the image files are.

The first MMVII command will create a subdirectory named `MMVII-PhgrProj`, where all the project data are stored.

Most of MMVII files are XML/json structured files, as well as CSV files for reports or tie points.

## Data types

The main data manipulated with MMVII are:

 - images, such as JPG files
 - image files list (.xml)
 - calibrations (.xml)
 - camera poses or orientations (.xml)
 - 2D measurements on images, such as GCPs (.xml)
 - 3D coordinates of ground points, such as GCPs (xml)
 - tie points and multi tie points (.csv)
 - image metadata (.xml)
 - coordinate system definitions (.xml)
 - reports (.csv)
 - visualizations (images or .ply)
 - survey or 'topo' measurements (.obs)
 - TLS rasters (.tif)
 - instruments blocks (.xml)

These files are recored in the MMVII-PhgrProj/ directory structure:
```
MMVII-PhgrProj/
├── InitialOrientations
├── InstrBlock
├── MetaData
├── MulTieP
├── ObjCoordWorld
├── ObjMesInstr
├── Ori
├── OriRel
├── Reports
├── SIMUL
├── StaticLidarRasters
├── SysCo
├── TieP
├── Topo
└── VISU
```

For example we can have the initial set of camera poses `Init`, saved in `MMVII-PhgrProj/Ori/Init/Ori-*.xml`, along the corresponding calibration `MMVII-PhgrProj/Ori/Init/Calib-*.xml`.

When an command asks for an input orientation, we can give `Init`. The command line completion suggests the names corresponding to the possible data in MMVII-PhgrProj.

## Regular expressions

Most MMVII commands work on a set of images.
In this case the first command mandatory argument is a string corresponding to the regular expression (regex) to select the images files you want to work on. Use quotes `'...'` around your regular expressions on command lines.

Check the basics of regular expressions here: [https://en.wikipedia.org/wiki/Regular_expression#Basic_concepts](https://en.wikipedia.org/wiki/Regular_expression#Basic_concepts)

For example, if we have images files `IM_001.JPG` to `IM_100.JPG` in our working directory, we can use the following expressions to select the files we need:

 - `'IM_.*\.JPG'` to match all the images
 - `'IM_0.*\.JPG'` to match all the 99 first images
 - `'IM_0.0\.JPG'` to match the images 010, 020 ... 090
 - `'IM_00[1-5]\.JPG'` to match the images 001, 002 ... 005
 - `'IM_0[147]2\.JPG'` to match the images 012, 042, 072
 - `'IM_(095|100)\.JPG'` to match the images 095 and 100
 - `'.*JPG'` will match all the files that finish with `JPG`, it may be sufficient
 - `'.*'` will match all the files in the directory, not only the image files, it will not work 

## Example
To create a ply file to show the cameras reparation in 3D, we can use `VisuPose3D`.
It asks for a regex to select the images files and an orientation directory.
For the images `'IM_.*\.JPG'` and the orientation `Adjusted`, the command line is:

```
MMVII VisuPose3D 'IM_.*\.JPG' Adjusted
```
The output file will be `MMVII-PhgrProj/VISU/VisuPose3D/VisuPose3D_Adjusted.ply`.



## Image set files
The `EditSet` command is useful to create xml files with a list of images and give it to MMVII instead of complex regular expressions.

For example, if we need to work on all images for 001-010, even images for 020-050 and every 5 images for 050-090 but not image 34, we can create a set:

```
MMVII EditSet Select.xml =  'IM_00.\.JPG'
MMVII EditSet Select.xml += 'IM_010\.JPG'
MMVII EditSet Select.xml += 'IM_0[2-4][024568]\.JPG'
MMVII EditSet Select.xml += 'IM_0[5-8][05]\.JPG'
MMVII EditSet Select.xml += 'IM_090\.JPG'
MMVII EditSet Select.xml -= 'IM_034\.JPG'
```

This set can now be used in command lines, where regex are expected:
```
MMVII VisuPose3D Select.xml Adjusted
```

