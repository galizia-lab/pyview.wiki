This guide will briefly introduce the effect of different [Overview flags](Overview-flags) on the overview generated

**TIP:** Click on flag names in blue color to read further usage information about the flag.

# Contents
- [Flags with behavior similar to that for exporting movies](#flags-with-behavior-similar-to-that-for-exporting-movies)
- [Flags for marking ROI/Area](#flags-for-marking-roi-area)
   - [Mark ROI from `.roi` file](#mark-roi-from-roi-file)
   - [Mark ROI from `.coor` file](#mark-roi-from-coor-file)
   - [Remove overview and show ROIs in different colors](#remove-overview-and-show-rois-in-different-colors)
   - [Mark Area from `.area/.area.tif` file](#mark-area-from-areaareatif-file)

# Flags with behavior similar to that for exporting movies
The behavior of many functions are exactly the same as that for exporting movies: [adding a colorbar](Guide-to-exporting-movies#adding-a-scalebar), [scaling data](Guide-to-exporting-movies#contents), [applying spatial filter](Guide-to-exporting-movies#apply-spatial-filter), [excluding pixels](Guide-to-exporting-movies#exclude-pixel-from-all-sides-of-the-movie-frame), [rotating the frame](Guide-to-exporting-movies#contents), [focusing of specific regions based on thresholding](Guide-to-exporting-movies#contents) and [changing annotation colors](Guide-to-exporting-movies#annotation-color-flags). The only **important thing to note** is that the corresponding flags for overviews begin with **"SO_.." instead of "mv_..."**. Please click on each on the name of a function in the previous sentence to be redirected to the illustration of the corresponding function for exporting movies.

# Flags for marking ROI/Area
## Mark ROI from `.roi` file
|![defaults](uploads/41f26be9cf26bb20028acd692b7a9fda/defaults.png)|![showROIs1_roifile](uploads/f43da55aba462fcd43a5173249a138a0/showROIs1_roifile.png)|
|----------|-------|
|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=0|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=1|

**Note:** An appropriately named `.roi` file should be present in the "Coor" folder.

## Mark ROI from `.coor` file
|![defaults](uploads/41f26be9cf26bb20028acd692b7a9fda/defaults.png)|![showROIs1_coorfile](uploads/3dced1652ebfe9a1583f438df5f746d0/showROIs1_coorfile.png)|
|----------|-------|
|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=0, [RM_Radius](Report-generation-flags#rm-radius)=5|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=1, [RM_Radius](Report-generation-flags#rm-radius)=5|

**Notes:** 
1. An appropriately named `.coor` file should be present in the "Coor" folder.
2. The size of the squares are equal to the value of flag `RM_Radius`.
3. If an appropriately named `.area/.area.tif` file is present, it will take precendence.

## Remove overview and show ROIs in different colors
|![defaults](uploads/41f26be9cf26bb20028acd692b7a9fda/defaults.png)|![showROIs4_roifile](uploads/182ae752ec7b865369249cc8d7dbc49f/showROIs4_roifile.png)|
|----------|-------|
|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=0|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=4|


**Note:** An appropriately named `.roi` file should be present in the "Coor" folder.

## Mark Area from `.area/.area.tif` file
|![defaults](uploads/41f26be9cf26bb20028acd692b7a9fda/defaults.png)|![showROIs5](uploads/8e42fce8c5e046450cc75d7b0b819b1a/showROIs5.png)|
|----------|-------|
|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=0|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=4|


**Note:** An appropriately named `.area/.area.tif` file should be present in the "Coor" folder.