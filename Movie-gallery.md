This page illustrates the effect of different [movie flags](Movie-flags) on movie output using synthetic data.

**TIP:** Click on flag names in blue color to read further usage information about the flag.

# Contents
1. [Colorbar Flags](#colorbar-flags)
   - [Adding a scalebar](#adding-a-scalebar)
2. [Frame time Flags](#frame-time-flags)
   - [Remove frame time](#remove-frame-time)
3. [Stimulus marking Flags](#stimulus-marking-flags)
   - [Adding a white square](#adding-a-white-square)
   - [Adding text](#adding-text)
   - [Adding a red square](#adding-a-red-square)
4. [Scaling Flags](#scaling-flags)
   - [Scale data between maximum and minimum of all data](#scale-data-between-maximum-and-minimum-of-all-data)
   - [Scale data between 20th percentile and 80th percentile of all data](#scale-data-between-20th-percentile-and-80th-percentile-of-all-data)
   - [Scale data between minimum and maximum of a central rectangular region](#scale-data-between-minimum-and-maximum-of-a-central-rectangular-region)
   - [Scale data between user-specified lower limit and data dependent upper limit](#scale-data-between-user-specified-lower-limit-and-data-dependent-upper-limit)
   - [Others](#others)
5. [Filter Flags](#filter-flags)
   - [Apply spatial filter](#apply-spatial-filter)
   - [Apply temporal filter](#apply-temporal-filter) 
6. [Exclusion Flags](#exclusion-flags)
   - [Exclude pixel from all sides of the movie frame](#exclude-pixel-from-all-sides-of-the-movie-frame)
   - [Exclude frames at start and end of movie](#exclude-frames-at-start-and-end-of-movie)
7. [Rotating Flags](#rotation-flags)
   - [Rotate Clockwise 90 degrees](#rotate-clockwise-90-degrees)
   - [Rotate Clockwise 180 degrees](#rotate-clockwise-180-degrees)
   - [Rotate Clockwise 270 degrees](#rotate-clockwise-270-degrees)
   - [Flip horizontally and rotate Clockwise 90 degrees](#flip-horizontally-and-rotate-clockwise-90-degrees)
   - [Flip horizontally](#flip horizontally) 
   - [Flip vertically and rotate Clockwise 90 degrees](#flip-vertically-and-rotate-clockwise-90-degrees)
   - [Flip vertically](#flip-vertically)
8. [Thresholding Flags](#thresholding-flags)
9. [Annotation Color Flags](#annotation-color-flags)

# Colorbar Flags
## Adding a scalebar
|![internal_defaults](uploads/58d4adf85c6d417898e11c1a8d56a63a/internal_defaults.png)|![with_colorbar](uploads/9a874c064bac5c595ea423d7c6828769/with_colorbar.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=0, [mv_ygap](Movie-flags#mv_ygap)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1|

Note: frame time is printed by default

# Frame Time Flags
## Remove frame time
|![internal_defaults](uploads/58d4adf85c6d417898e11c1a8d56a63a/internal_defaults.png)|![no_time](uploads/e860024453ff6b62fa5047915d554a64/no_time.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=0, [mv_ygap](Movie-flags#mv_ygap)=0, [mv_displayTime](Movie-flags#mv_displaytime)=1|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_displayTime](Movie-flags#mv_displaytime)=0|

# Stimulus marking Flags
## Adding a white square
|![internal_defaults](uploads/58d4adf85c6d417898e11c1a8d56a63a/internal_defaults.png)|![stimulus_1](uploads/cf281e2dad8d4b1286037b320cba932b/stimulus_1.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=0, [mv_ygap](Movie-flags#mv_ygap)=0, [mv_markStimulus](Movie-flags#mv_markstimulus)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_markStimulus](Movie-flags#mv_markstimulus)=1|

## Adding text
|![internal_defaults](uploads/58d4adf85c6d417898e11c1a8d56a63a/internal_defaults.png)|![stimulus_2](uploads/3a9c4156bca48850bdc1324250877f5d/stimulus_2.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=0, [mv_ygap](Movie-flags#mv_ygap)=0, [mv_markStimulus](Movie-flags#mv_markstimulus)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_markStimulus](Movie-flags#mv_markstimulus)=2|

## Adding a red square
|![internal_defaults](uploads/58d4adf85c6d417898e11c1a8d56a63a/internal_defaults.png)|![stimulus_3](uploads/f75ab928d5d1c2996621e7abfae019ec/stimulus_3.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=0, [mv_ygap](Movie-flags#mv_ygap)=0, [mv_markStimulus](Movie-flags#mv_markstimulus)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_markStimulus](Movie-flags#mv_markstimulus)=3|

# Scaling Flags
## Scale data between maximum and minimum of all data
|![with_colorbar](uploads/9a874c064bac5c595ea423d7c6828769/with_colorbar.png)|![indiscale2](uploads/6fd40a75d4bb7af8f4d69564cb5b9a4a/indiscale2.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [SO_MV_scalemin](Report-generation-flags#SO_MV_scalemin)=0, [SO_MV_scalemax](Report-generation-flags#SO_MV_scalemax)=1|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=2, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1,[SO_MV_scalemin](Report-generation-flags#SO_MV_scalemin)=0, [SO_MV_scalemax](Report-generation-flags#SO_MV_scalemax)=1|

## Scale data between 20th percentile and 80th percentile of all data
|![with_colorbar](uploads/9a874c064bac5c595ea423d7c6828769/with_colorbar.png)|![indiscale2pc20](uploads/3581f0f5ee2ee2f93200c560ff524cb0/indiscale2pc20.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=0, [mv_individualScale](Movie-flags#mv_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_percentileScale](Movie-flags#mv_percentilescale)=0, [mv_percentileValue](Movie-flags#mv_percentilevalue)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=2, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_percentileScale](Movie-flags#mv_percentilescale)=1, [mv_percentileValue](Movie-flags#mv_percentilevalue)=0.2|

## Scale data between minimum and maximum of a central rectangular region
|![with_colorbar](uploads/9a874c064bac5c595ea423d7c6828769/with_colorbar.png)|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0 |[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2|

**NOTE:** Here as well, data can be scaled to be within a range of percentile values instead of being with minimum and maximum values as above. To do this, specify the flags [mv_percentileScale](Movie-flags#mv_percentilescale) and [mv_percentileValue](Movie-flags#mv_percentilevalue).

## Scale data between user-specified lower limit and data dependent upper limit
|![with_colorbar](uploads/9a874c064bac5c595ea423d7c6828769/with_colorbar.png)|![indiscale4](uploads/b6800d8b8ab8152c5717f3f6058d7570/indiscale4.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1,[SO_MV_scalemin](Report-generation-flags#SO_MV_scalemin)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=4, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1,[SO_MV_scalemin](Report-generation-flags#SO_MV_scalemin)=-0.1|

## Others
Lower and upper limits for data scaling can be restricted to be with an area specified by a `.area` or `.area.tif` file by setting the flag [mv_individualScale](Movie-flags#mv_individualscale) to 5 and 6. Please click on the flag name in the previous sentence for more info. 

# Filter Flags
## Apply spatial filter
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![spaceFilter3](uploads/2d903e6bf4702554df016684c3772613/spaceFilter3.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [Signal_FilterSpaceFlag](Report-generation-flags#filterspaceflag)=0, [Signal_FilterSpaceSize](Report-generation-flags#filterspacesize)=3|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [Signal_FilterSpaceFlag](Report-generation-flags#filterspaceflag)=1, [Signal_FilterSpaceSize](Report-generation-flags#filterspacesize)=3|

## Apply temporal filter
A temporal filter can be applied to sig1 data before exporting movie using the flags [Signal_FilterTimeFlag](Report-generation-flags#filtertimeflag), [Signal_FilterTimeSize](Report-generation-flags#filtertimesize). Please click on the flag names in the previous sentence for more info.

# Exclusion Flags
## Exclude pixel from all sides of the movie frame
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![cutborder15](uploads/fa0e11929c96b594cdc9545e280986e9/cutborder15.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_cutborder](Movie-flags#mv_cutborder)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_cutborder](Movie-flags#mv_cutborder)=15|

## Exclude frames at start and end of movie
Frames can be excluded from start and end of movie using the flags [mv_FirstFrame](Movie-flags#mv_firstframe), [mv_LastFrame](Movie-flags#mv_lastframe). Please click on the flag names in the previous sentence for more info.

# Rotation Flags
## Rotate Clockwise 90 degrees
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![rotate1](uploads/fa877c364ce6f98cb9a77bad595abc8c/rotate1.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=1|

## Rotate Clockwise 180 degrees
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![rotate2](uploads/c6dbea7148a9da805ac019613dd3559f/rotate2.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=2|

## Rotate Clockwise 270 degrees
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![rotate3](uploads/a886be888199139beafa20cbf5adbcaf/rotate3.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=3|

## Flip horizontally and rotate Clockwise 90 degrees
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![rotate4](uploads/73d9d5c9b64088c0d37730bafccfa0dd/rotate4.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=4|

## Flip horizontally
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![rotate5](uploads/ed1a86a0ce578b0e973d6b820302fb8f/rotate5.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=5|

## Flip vertically and rotate Clockwise 90 degrees
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![rotate6](uploads/563e05809e27498e708cf46947dc800b/rotate6.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=6|

## Flip vertically
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![rotate7](uploads/7e245858192871d2a4a1076df1082b2a/rotate7.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [mv_rotateImage](Movie-flags#mv_rotateImage)=7|

# Thresholding Flags
TODO

# Annotation Color Flags
|![with_colorbar](uploads/9a874c064bac5c595ea423d7c6828769/with_colorbar.png)|![fgColorRedbgColorYellow](uploads/29ff82d6f9b11d74f41e07c5cf419284/fgColorRedbgColorYellow.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_fgColor](Movie-flags#mv_fgcolor)=w, [mv_bgColor](Movie-flags#mv_bgcolor)=k|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_fgColor](Movie-flags#mv_fgcolor)=r, [mv_bgColor](Movie-flags#mv_bgcolor)=y|

**Note:** See [here](https://matplotlib.org/3.1.0/tutorials/colors/colors.html) for valid values for colors.
