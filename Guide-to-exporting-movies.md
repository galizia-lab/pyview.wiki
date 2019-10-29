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
|[mv_xgap](Movie-flags#mv_xgap)=0, [mv_ygap](Movie-flags#mv_ygap)=0, CTV_scalebar=0|[mv_xgap](Movie-flags#mv_xgap)=30, [mv_ygap](Movie-flags#mv_ygap)=30, CTV_scalebar=1|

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

# Filter Flags

# Exclusion Flags

# Rotation Flags

# Thresholding Flags





