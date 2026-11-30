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

## Importing

### Survey



```
rm -rf MMVII-PhgrProj/
MMVII ImportGCP data/coord.cor ANXYZSxSySz Init AddInfoFree="0" Comment='*' ChSys=["IGNF:RGF93CC48","RTL*1669720*7293662*0*IGNF:RGF93CC48"]
MMVII ImportOBS data/20260703_dh.obs esc
MMVII OriBundleAdj NONE NONE NONE TopoDirIn=esc GCP3D=[[Init,1,Topo,1]] Cond=1 UC_UK=[]
```
