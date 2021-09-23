This page illustrates the effect of different [Overview flags](Overview-flags) on the overview generated, using synthetic data.

**TIP:** Click on flag names in blue color to read further usage information about the flag.

# Contents
- [Colorbar Flags](#colorbar-flags)
   - [Adding a scalebar](#adding-a-scalebar)
- [Scaling Flags](#scaling-flags)
   - [Scale data between maximum and minimum of all data](#scale-data-between-maximum-and-minimum-of-all-data)
   - [Scale data between 20th percentile and 80th percentile of all data](#scale-data-between-20th-percentile-and-80th-percentile-of-all-data)
   - [Scale data between minimum and maximum of a central rectangular region](#scale-data-between-minimum-and-maximum-of-a-central-rectangular-region)
   - [Scale data between user-specified lower limit and data dependent upper limit](#scale-data-between-user-specified-lower-limit-and-data-dependent-upper-limit)
   - [Others](#others)
   - [Place 0 at center, scale postive and negative values differently](#place-0-at-center-scale-positive-and-negative-values-differently)
   - [Place 0 at center, scale positive and negative values equally, changing data limits](#place-0-at-center-scale-positive-and-negative-values-equally-changing-data-limits) 
- [Filter Flags](#filter-flags)
   - [Apply spatial filter](#apply-spatial-filter) 
- [Exclusion Flags](#exclusion-flags)
   - [Exclude pixel from all sides of the movie frame](#exclude-pixel-from-all-sides-of-the-movie-frame)
- [Rotating Flags](#rotation-flags)
   - [Rotate Clockwise 90 degrees](#rotate-clockwise-90-degrees)
   - [Rotate Clockwise 180 degrees](#rotate-clockwise-180-degrees)
   - [Rotate Clockwise 270 degrees](#rotate-clockwise-270-degrees)
   - [Flip horizontally and rotate Clockwise 90 degrees](#flip-horizontally-and-rotate-clockwise-90-degrees)
   - [Flip horizontally](#flip horizontally) 
   - [Flip vertically and rotate Clockwise 90 degrees](#flip-vertically-and-rotate-clockwise-90-degrees)
   - [Flip vertically](#flip-vertically)
- [Thresholding Flags](#thresholding-flags)
   - [Threshold on foto1, focussing on pixels in foto1 higher than 1000 and lower than 400](#threshold-on-foto1-focussing-on-pixels-in-foto1-higher-than-1000-and-lower-than-400)
   - [Threshold on foto1, focussing on pixels in overview frame in top 50% and bottom 30%](#threshold-on-foto1-focussing-on-pixels-in-foto1-with-values-in-top-50-and-bottom-30)
   - [Threshold on overview frame, focussing on pixels in overview frame higher than 0.05 and lower than -0.05](#threshold-on-overview-frame-focussing-on-pixels-in-overview-frame-higher-than-005-and-lower-than-005)
   - [Threshold on overview frame, focussing on pixels in overview frame in top 50% and bottom 30%, additionally restricting focus to area in .area/.area.tif file](#threshold-on-overview-frame-focussing-on-pixels-in-overview-frame-in-top-50-and-bottom-30)
   - [Threshold on overview-frame, focussing on pixels in overview frame in top 50% and bottom 30%, additionally restricting focus to area in .area/.area.tif file](#threshold-on-overview-frame-focussing-on-pixels-in-overview-frame-in-top-50-and-bottom-30-additionally-restricting-focus-to-area-in-areaareatif-file)
- [Annotation Color Flags](#annotation-color-flags)
- [Flags for marking ROI/Area](#flags-for-marking-roi-area)
   - [Mark ROI from `.roi` file](#mark-roi-from-roi-file)
   - [Mark ROI from `.coor` file](#mark-roi-from-coor-file)
   - [Remove overview and show ROIs in different colors](#remove-overview-and-show-rois-in-different-colors)
   - [Mark Area from `.area/.area.tif` file](#mark-area-from-areaareatif-file)


# Colorbar Flags
## Adding a scalebar
|![FakeData_raw666_00_no_scalebar](uploads/c9417a4b25b64864daa1543736758dcc/FakeData_raw666_00_no_scalebar.png)|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=0|[SO_xgap](Overview-flags#so_xgap)=30, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1|

# Scaling Flags
## Scale data between maximum and minimum of all data
|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|![FakeData_raw666_00SO_individualScale2](uploads/b828521572b57767abd7d889255a387b/FakeData_raw666_00SO_individualScale2.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_MV_scalemin](Report-generation-flags#SO_MV_scalemin)=0, [SO_MV_scalemax](Report-generation-flags#SO_MV_scalemax)=1|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=2, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1,[SO_MV_scalemin](Report-generation-flags#SO_MV_scalemin)=0, [SO_MV_scalemax](Report-generation-flags#SO_MV_scalemax)=1|

## Scale data between 20th percentile and 80th percentile of all data
|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|![FakeData_raw666_00SO_individualScale2_percentileValue20](uploads/10a16f5f950e627500aea14ac1c95da1/FakeData_raw666_00SO_individualScale2_percentileValue20.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_percentileScale](Overview-flags#so_percentilescale)=0, [SO_percentileValue](Overview-flags#so_percentilevalue)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=2, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_percentileScale](Overview-flags#so_percentilescale)=1, [SO_percentileValue](Overview-flags#so_percentilevalue)=0.2|

## Scale data between minimum and maximum of a central rectangular region
|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0 |[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25|

**NOTE:** Here as well, data can be scaled to be within a range of percentile values instead of being with minimum and maximum values as above. To do this, specify the flags [SO_percentileScale](Overview-flags#so_percentilescale) and [SO_percentileValue](Overview-flags#so_percentilevalue).

## Scale data between user-specified lower limit and data dependent upper limit
|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|![FakeData_raw666_00SO_individualScale4](uploads/246f7233652f18cf7ebed87d4f672207/FakeData_raw666_00SO_individualScale4.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1,[SO_MV_scalemin](Report-generation-flags#SO_MV_scalemin)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=4, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1,[SO_MV_scalemin](Report-generation-flags#SO_MV_scalemin)=0|

## Others
Lower and upper limits for data scaling can be restricted to be with an area specified by a `.area` or `.area.tif` file by setting the flag [SO_individualScale](Overview-flags#so_individualscale) to 5 and 6. Please click on the flag name in the previous sentence for more info. 

## Place 0 at center, scale positive and negative values differently
|![FakeData_raw666_00SO_individualScale2](uploads/b828521572b57767abd7d889255a387b/FakeData_raw666_00SO_individualScale2.png)|![FakeData_raw666_00SO_individualScale12](uploads/e3f7a693507a67a85863eafec351fe15/FakeData_raw666_00SO_individualScale12.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=2, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, |[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=12, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1|

**NOTE:** [SO_individualScale](Overview-flags#so_individualscale) = 13, 14, 15 and 16
have the same effect relative to [SO_individualScale](Overview-flags#so_individualscale) = 3, 4, 5 and 6

## Place 0 at center, scale positive and negative values equally, changing data limits
|![FakeData_raw666_00SO_individualScale2](uploads/b828521572b57767abd7d889255a387b/FakeData_raw666_00SO_individualScale2.png)|![FakeData_raw666_00SO_individualScale22](uploads/6a5460fef1728ce00876b913e0a578cb/FakeData_raw666_00SO_individualScale22.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=2, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, |[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=22, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1|

**NOTE:** [SO_individualScale](Overview-flags#so_individualscale) = 23, 24, 25 and 26
have the same effect relative to [SO_individualScale](Overview-flags#so_individualscale) = 3, 4, 5 and 6
# Filter Flags

## Apply spatial filter
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00space_filter_3](uploads/e578854b509db49b354adb23cc902ff9/FakeData_raw666_00space_filter_3.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [Signal_FilterSpaceFlag](Report-generation-flags#filterspaceflag)=0, [Signal_FilterSpaceSize](Report-generation-flags#filterspacesize)=3|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [Signal_FilterSpaceFlag](Report-generation-flags#filterspaceflag)=1, [Signal_FilterSpaceSize](Report-generation-flags#filterspacesize)=3|

# Exclusion Flags
## Exclude pixel from all sides of the movie frame
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_individualScale3_factor0p25_cutborder5](uploads/91aab9838ba8aa3f1c46b2111cdc95c7/FakeData_raw666_00SO_individualScale3_factor0p25_cutborder5.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_cutborder](Overview-flags#so_cutborder)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_cutborder](Overview-flags#so_cutborder)=5|


# Rotation Flags
## Rotate Clockwise 90 degrees
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_rotateImage_1](uploads/51c618a45f2e86e7ecb9f0e40ee8e360/FakeData_raw666_00SO_rotateImage_1.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=1|

## Rotate Clockwise 180 degrees
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_rotateImage_2](uploads/772acfeb9ddcf6881521964c2b15713a/FakeData_raw666_00SO_rotateImage_2.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=2|

## Rotate Clockwise 270 degrees
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_rotateImage_3](uploads/455d00fd39a30ff4aa205c35e2ea5e51/FakeData_raw666_00SO_rotateImage_3.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=3|

## Flip horizontally and rotate Clockwise 90 degrees
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_rotateImage_4](uploads/e7e117403eebe9642799d82c0edec5b7/FakeData_raw666_00SO_rotateImage_4.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=4|

## Flip horizontally
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_rotateImage_5](uploads/eba9defc1e72ae9d4a8f058bf21b1364/FakeData_raw666_00SO_rotateImage_5.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=5|

## Flip vertically and rotate Clockwise 90 degrees
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_rotateImage_6](uploads/07cab2c1e71c0346e95ff621a72731c4/FakeData_raw666_00SO_rotateImage_6.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=6|

## Flip vertically
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_rotateImage_7](uploads/c46f9c9a72cfa2f44013913022beb344/FakeData_raw666_00SO_rotateImage_7.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_rotateImage](Overview-flags#so_rotateimage)=7|

# Thresholding Flags
## Threshold on foto1, focussing on pixels in foto1 higher than 1000 and lower than 400
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_thresholdOn_foto1_vals_a1000a400_withinArea_False](uploads/ea1f93d47ff724e2aa8dcbe4684c89ec/FakeData_raw666_00SO_thresholdOn_foto1_vals_a1000a400_withinArea_False.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=none, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=a0, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=a0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=foto1, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=a1000, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=a400|

## Threshold on foto1, focussing on pixels in foto1 with values in top 50% and bottom 30% 
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_thresholdOn_foto1_vals_r50r30_withinArea_False](uploads/68b78a95a3366e9e1d7af225b4c622c1/FakeData_raw666_00SO_thresholdOn_foto1_vals_r50r30_withinArea_False.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=none, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=a0, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=a0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=foto1, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=r50, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=r30|

## Threshold on overview frame, focussing on pixels in overview frame higher than 0.05 and lower than -0.05
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_thresholdOn_overview_vals_a0.05a-0.05_withinArea_False](uploads/c01f3c9997dfb160bc8abfed96088c6c/FakeData_raw666_00SO_thresholdOn_overview_vals_a0.05a-0.05_withinArea_False.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=none, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=a0, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=a0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=overview, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=a0.05, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=a-0.05|

## Threshold on foto1, focussing on pixels in overview frame in top 50% and bottom 30%
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|![FakeData_raw666_00SO_thresholdOn_overview_vals_r50r30_withinArea_False](uploads/369ff020631dbf421ae4fc8eabfa1770/FakeData_raw666_00SO_thresholdOn_overview_vals_r50r30_withinArea_False.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=none, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=a0, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=a0|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=overview, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=r50, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=r30|

## Threshold on foto1, focussing on pixels in overview frame in top 50% and bottom 30%, additionally restricting focus to area in `.area/.area.tif` file
|![FakeData_raw666_00SO_individualScale3_factor0p25](uploads/11673dad7984f1b5e44c4f4ef8cd9a84/FakeData_raw666_00SO_individualScale3_factor0p25.png)|!![FakeData_raw666_00SO_thresholdOn_overview_vals_r50r30_withinArea_True](uploads/004afa98ba112a3326abf3971c43c07f/FakeData_raw666_00SO_thresholdOn_overview_vals_r50r30_withinArea_True.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=none, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=a0, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=a0, [SO_withinArea](Overview-flags#so_withinArea)=False|[SO_xgap](Overview-flags#so_xgap)=30, [SO_individualScale](Overview-flags#so_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_indiScale3factor](Overview-flags#so_indiscale3factor)=0.25, [SO_thresholdOn](Overview-flags#so_thresholdon)=overview, [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)=r50, [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)=r30, [SO_withinArea](Overview-flags#so_withinArea)=True|

**NOTE:** [SO_withinArea](Overview-flags#so_withinArea)=True can also be used together with other thresholding above to restrict similarly the area of focus.

# Annotation Color Flags
|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|![FakeData_raw666_00_bgColor_yellow_fg_color_red](uploads/dd188f3467155f7b4a19c91541239b3b/FakeData_raw666_00_bgColor_yellow_fg_color_red.png)|
|----------|-------|
|[SO_xgap](Overview-flags#so_xgap)=30, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_fgColor](Overview-flags#so_fgcolor)=w, [SO_bgColor](Overview-flags#so_bgcolor)=k|[SO_xgap](Overview-flags#so_xgap)=30, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_fgColor](Overview-flags#so_fgcolor)=r, [SO_bgColor](Overview-flags#so_bgcolor)=y|

**Note:** See [here](https://matplotlib.org/3.1.0/tutorials/colors/colors.html) for valid values for colors.

<!---
- [Flags with behavior similar to that for exporting movies](#flags-with-behavior-similar-to-that-for-exporting-movies)

# Flags with behavior similar to that for exporting movies
The behavior of many functions are exactly the same as that for exporting movies: [adding a colorbar](Guide-to-exporting-movies#adding-a-scalebar), [scaling data](Guide-to-exporting-movies#contents), [applying spatial filter](Guide-to-exporting-movies#apply-spatial-filter), [excluding pixels](Guide-to-exporting-movies#exclude-pixel-from-all-sides-of-the-movie-frame), [rotating the frame](Guide-to-exporting-movies#contents), [focusing of specific regions based on thresholding](Guide-to-exporting-movies#contents) and [changing annotation colors](Guide-to-exporting-movies#annotation-color-flags). The only **important thing to note** is that the corresponding flags for overviews begin with **"SO_.." instead of "mv_..."**. Please click on each on the name of a function in the previous sentence to be redirected to the illustration of the corresponding function for exporting movies.
--->
# Flags for marking ROI/Area
## Mark ROI from `.roi` file
|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|![FakeData_raw666_00animal_only_roi_showROIs1_cutborder5](uploads/001b9af020d9e8f0487673092749d0d5/FakeData_raw666_00animal_only_roi_showROIs1_cutborder5.png)|
|----------|-------|
|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=0|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=11|

**Note:** An appropriately named `.roi` file should be present in the "Coor" folder.

## Mark ROI from `.coor` file
|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|![FakeData_raw666_00animal_coor_showROIs1](uploads/765722cf0187da7cbd6f9fe6bbaac0af/FakeData_raw666_00animal_coor_showROIs1.png)|
|----------|-------|
|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=0, [RM_Radius](Report-generation-flags#rm_radius)=5|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=10, [RM_Radius](Report-generation-flags#rm_radius)=5|

**Notes:** 
1. An appropriately named `.coor` file should be present in the "Coor" folder.
2. The size of the squares are equal to the value of flag `RM_Radius`.
3. If an appropriately named `.area/.area.tif` file is present, it will take precendence.

## Remove overview and show ROIs in different colors from .roi file
|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|![FakeData_raw666_00animal_only_roi_showROIs4](uploads/e4602cb7bfb79ffa1f42d482d2428f69/FakeData_raw666_00animal_only_roi_showROIs4.png)|
|----------|-------|
|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=0|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=21|


**Note:** An appropriately named `.roi` file should be present in the "Coor" folder.

## Mark Area from `.area.tif` file
|![FakeData_raw666_00_defaults](uploads/16797ea899e20b2894201f50f9de78ef/FakeData_raw666_00_defaults.png)|![FakeData_raw666_00showROIs5](uploads/e7fa16ab96092740edab2295b4c26fd9/FakeData_raw666_00showROIs5.png)|
|----------|-------|
|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=0|[CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_showROIs](Overview-flags#so_showrois)=15|


**Note:** An appropriately named `.area.tif` file should be present in the "Coor" folder.