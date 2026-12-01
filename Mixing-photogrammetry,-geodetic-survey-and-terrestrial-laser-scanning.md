## Introduction

### Constraints

MMVII global adjustment can mix many sorts of constraints:

 * classical photogrammetry with tie points abd GCPs
 * geodetic survey to determine GCPs
 * terrestrical laser scanning
 * rigid camera blocks, wires on photos etc., not covered here

We will illustriate the TLS-photo-survey mixing on a small section of a staircase.

### Dataset

The geodetic survey and TLS scans can be found here:
[doi.org/10.5281/zenodo.23017421](https://doi.org/10.5281/zenodo.23017421)

We will use only the scans LE03 and LE04.
The files to download are:

 * `20260703_dh.obs` (the geodetic survey file in Comp3D format)
 * `coord.cor` (the initial coordinates for survey points)
 * `IGNIndoor\_Nbb14\_Freq2\_Hamm3\_Run4\_4\_SpecEncoding\_FullSpecif.xml` (the coded targets description)
 * `LE03.e57`, `LE04.e57` (the two scans used here)

We add some photogrammetric data, that can be downloaded in [MMVII-UseCaseDataSet/Staircase](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Staircase):

 * `TPv1/*` (tie points in MMVII format, created by MMv1)
 * `FG0A0405.JPG` - `FG0A0408.JPG` (4 fish-eye photos)


All those files and directories have to be copied in our working directory.

## Initialization

### Initial Coordinates

First, clean MMVII working directory `MMVII-PhgrProj/`:

```
rm -rf MMVII-PhgrProj/
```

Import starting points coordinates for survey. `coord.cor` contains the coordinates of the minimal constraints in `IGNF:RGF93CC48` projection:
```
MMVII ImportGCP coord.cor ANXYZSxSySz Init AddInfoFree=0 Comment='*' ChSys=['IGN:RGF93CC48','RTL*1669720*7293662*0*IGNF:RGF93CC48']
```

The .cor file format is `ANXYZSxSySz`, meaning that the fields correspond to Additional info, Name, X, Y, Z, Sigma X, Sigma Y and Sigma Z.
The additional info is a code: 1 is for constrained points, 0 for free points. Thus the `AddInfoFree=0` option.
The .cor format allows comments starting with `*`, Thus the `Comment='*'` option.

The coordinates will be directly converted into a local tangent frame with its origin in `(1669720,7293662,0)` in `IGNF:RGF93CC48`.
These local coordinates will be recorded as `Init` coordinates.

### Survey
We import the geodetic survey measurements obs file `20260703_dh.obs`, as `Survey`:
```
MMVII ImportOBS 20260703_dh.obs Survey
```

We compute GCP coordinates from survey for future poses initializations:
```
MMVII OriBundleAdj NONE NONE NONE TopoDirIn=Survey GCP3D=[[Init,1,SurveyGCPs]]
```
`OriBundleAdj` is the generic global adjustment function. Here we use no pictures and no input nor output orientations, thus the `NONE NONE NONE` parameters. We give our survey measurements and the initial GCP 3D coordinates, `Init`, with a `1` factor on its weights and we save the output coordinates (with the new points from survey) in `SurveyGCPs`.

### TLS




