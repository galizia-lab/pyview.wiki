This guide will briefly introduce the effect of different [movie flags](Movie-flags) on movie output using synthetic data.

# Contents
1. [Colorbar Flags](#colorbar-flags)
2. [Frame time Flags](#frame-time-flags)
3. [Stimulus marking Flags](#stimulus-marking-flags)
4. [Scaling Flags](#scaling-flags)
5. [Filter Flags](#filter-flags)
6. [Exclusion Flags](#exclusion-flags)
7. [Rotating Flags](#rotation-flags)
8. [Thresholding Flags](#thresholding-flags)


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
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [scalemin](Report-generation-flags#scalemin)=0, [scalemax](Report-generation-flags#scalemax)=1|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=2, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1,[scalemin](Report-generation-flags#scalemin)=0, [scalemax](Report-generation-flags#scalemax)=1|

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
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=0, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1,[scalemin](Report-generation-flags#scalemin)=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=4, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1,[scalemin](Report-generation-flags#scalemin)=-0.1|

# Filter Flags
## Apply spatial filter
|![indiscale3factor20](uploads/e12077185f455284de655d0370cbf0ee/indiscale3factor20.png)|![spaceFilter3](uploads/2d903e6bf4702554df016684c3772613/spaceFilter3.png)|
|----------|-------|
|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [FilterSpaceFlag](Report-generation-flags#filterspaceflag)=0, [FilterSpaceSize](Report-generation-flags#filterspacesize)=3|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, [mv_individualScale](Movie-flags#mv_individualscale)=3, [CTV_scalebar](Report-generation-flags#ctv_scalebar)=1, [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)=0.2, [FilterSpaceFlag](Report-generation-flags#filterspaceflag)=1, [FilterSpaceSize](Report-generation-flags#filterspacesize)=3|

# Exclusion Flags

# Rotation Flags

# Thresholding Flags





