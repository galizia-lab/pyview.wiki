**This resource provides a detailed information about flags and their usage**

Developmental versions might have minor changes in what the flags do. Please consult [this](https://github.com/galizia-lab/pyview/blob/master/view/flags_and_metadata_definitions/view_flags_definition.csv) internal csv file for the most up-to-date information.

## System
| | | | |
| --- | --- | --- | --- |
| [VIEW_batchmode](System-flags#VIEW_batchmode)| [SO_MV_colortable](System-flags#SO_MV_colortable)|||
## Background frames
| | | | |
| --- | --- | --- | --- |
|[LE_StartBackground](Background-Flags#le_startbackground)|[LE_PrestimEndBackground](Background-Flags#le_prestimendbackground)|[LE_DefaultBackgroundRange](Background-Flags#le_defaultbackgroundrange)|[LE_StimulusBasedBackground](Background-Flags#le_stimulusbasedbackground)|
## Artifact Correction of Raw Data
| | | | |
| --- | --- | --- | --- |
|[LE_BleachCorrMethod](Artifact-Correction-Flags#le_bleachcorrmethod)|[LE_BleachCutBorder](Artifact-Correction-Flags#le_bleachcutborder)|[LE_BleachExcludeArea](Artifact-Correction-Flags#le_bleachexcludearea)|[LE_BleachExcludeStimulus](Artifact-Correction-Flags#le_bleachexcludestimulus)|
|[LE_BleachStartFrame](Artifact-Correction-Flags#le_bleachstartframe)|[LELog_ExcludeSeconds](Artifact-Correction-Flags#le_logexcludeseconds)|[LELog_InitialFactor](Artifact-Correction-Flags#le_loginitialfactor)||
|[LE_ScatteredLightFactor](Artifact-Correction-Flags#le_scatteredlightfactor)|[LE_ScatteredLightRadius](Artifact-Correction-Flags#le_scatteredlightradius)|||
|[Data_Median_Filter](Artifact-Correction-Flags#data_median_filter)|[Data_Median_Filter_space](Artifact-Correction-Flags#data_median_filter_space)|[Data_Median_Filter_time](Artifact-Correction-Flags#data_median_filter_time)||
|[Data_Mean_Filter](Artifact-Correction-Flags#data_mean_filter)|[Data_Mean_Filter_space](Artifact-Correction-Flags#data_mean_filter_space)|[Data_Mean_Filter_time](Artifact-Correction-Flags#data_mean_filter_time)|[Data_ReplaceInitFrames](Artifact-Correction-Flags#data_replaceinitframes)|
## Loading Raw Data
| | | | |
| --- | --- | --- | --- |
| [LE_labelColumns](Loading-data-flags#view_labelcolumns) | [LE_loadExp](Loading-data-flags#view_loadexp)| |||
## Calculating Signals: 
| | | | |
| --- | --- | --- | --- |
|[LE_CalcMethod](Signal-calculation-Flags#view_calcmethod)||||
## Paths
| | | | |
| --- | --- | --- | --- |
|[STG_MotherOfAllFolders](Paths-flags#Motherofallfolders)|[STG_Datapath](Paths-flags#stg_datapath)|[STG_OdorInfoPath](Paths-flags#stg_odorinfopath)|[STG_OdormaskPath](Paths-flags#stg_odormaskpath)|
|[STG_OdorReportPath](Paths-flags#stg_odorreportpath) |[STG_TempArchivePath](Paths-flags#stg_temparchivepath)|[STG_ProcessedDataPath](Paths-flags#stg_processeddatapath) ||
## Report Generation Flags
| | | | |
| --- | --- | --- | --- |
|[CTV_scalebar](Report-generation-flags#ctv_scalebar) | [CTV_firstframe](Report-generation-flags#ctv_firstframe)| [CTV_lastframe](Report-generation-flags#ctv_lastframe)| [CTV_Method](Report-generation-flags#ctv_method)| 
|[CTV_MethodFile](Report-generation-flags#ctv_methodfile)|[Signal_FilterSpaceFlag](Report-generation-flags#filterspaceflag)|[Signal_FilterSpaceSize](Report-generation-flags#filterspacesize) | [Signal_FilterTimeFlag](Report-generation-flags#filtertimeflag)|
|[Signal_FilterTimeSize](Report-generation-flags#filtertimesize)|[SO_MV_scalemin](Report-generation-flags#SO_MV_scalemin) | [SO_MV_scalemax](Report-generation-flags#SO_MV_scalemax)|[RM_Radius](Report-generation-flags#rm_radius)|
|[RM_ROITrace](Report-generation-flags#rm_roitrace) |[RM_ROIThreshold](Report-generation-flags#rm_roithreshold) | | |


## Overview
| | | | |
| --- | --- | --- | --- |
| [SO_bgColor](Overview-flags#so_bgcolor)| [SO_cutborder](Overview-flags#so_cutborder)| [SO_fgColor](Overview-flags#so_fgcolor)| [SO_fontName](Overview-flags#so_fontname)|
| [SO_indiScale](Overview-flags#so_indiscale)| [SO_indiScale3factor](Overview-flags#so_indiscale3factor)| [SO_individualScale](Overview-flags#so_individualscale)| [SO_lowerThreshPositiveResps](Overview-flags#so_lowerthreshpositiveresps)|
| [SO_Method](Overview-flags#so_method)|[SO_percentileScale](Overview-flags#so_percentilescale) |[SO_percentileValue](Overview-flags#so_percentilevalue) | [SO_reverseIt](Overview-flags#so_reverseit)|
| [SO_rotateImage](Overview-flags#so_rotateimage)|[SO_scaleLegendFactor](Overview-flags#so_scalelegendfactor) |[SO_showROIs](Overview-flags#so_showrois) |[SO_thresholdOn](Overview-flags#so_thresholdon)|
| [SO_thresholdOnValue](Overview-flags#so_thresholdonvalue)| [SO_thresholdScale](Overview-flags#so_thresholdscale)|[SO_thresholdShowImage](Overview-flags#so_thresholdshowimage) | [SO_upperThreshNegativeResps](Overview-flags#so_upperthreshnegativeresps)|
|[SO_withinArea](Overview-flags#so_withinarea)|[SO_withinMask](Overview-flags#so_withinmask)|[SO_xgap](Overview-flags#so_xgap) | |
## Movie
| | | | |
| --- | --- | --- | --- |
| [mv_bgColor](Movie-flags#mv_bgcolor)|[mv_bitrate](Movie-flags#mv_bitrate) |[mv_correctStimulusOnset](Movie-flags#mv_correctstimulusonset) | [mv_cutborder](Movie-flags#mv_cutborder)|
|[mv_displayTime](Movie-flags#mv_displaytime) | [mv_exportFormat](Movie-flags#mv_exportformat)|[mv_fgColor](Movie-flags#mv_fgcolor) | [mv_FirstFrame](Movie-flags#mv_firstframe)|
|[mv_fontName](Movie-flags#mv_fontname) | [mv_indiScale3factor](Movie-flags#mv_indiscale3factor)|[mv_individualScale](Movie-flags#mv_individualscale) |[mv_LastFrame](Movie-flags#mv_lastframe) |
|[mv_lowerThreshPositiveResps](Movie-flags#mv_lowerthreshpositiveresps) | [mv_markStimulus](Movie-flags#mv_markstimulus)| [mv_minimumBrightness](Movie-flags#mv_minimumbrightness)| [mv_morphoThreshold](Movie-flags#mv_morphothreshold)|
|[mv_percentileScale](Movie-flags#mv_percentilescale)|[mv_percentileValue](Movie-flags#mv_percentilevalue)| [mv_reverseIt](Movie-flags#mv_reverseit)| [mv_rotateImage](Movie-flags#mv_rotateimage)|
|[mv_scaleLegendFactor](Movie-flags#mv_scalelegendfactor)|[mv_SpeedFactor](Movie-flags#mv_speedfactor) |[mv_suppressMilliseconds](Movie-flags#mv_suppressmilliseconds) | [mv_thresholdOn](Movie-flags#mv_thresholdon)|
|[mv_thresholdOnValue](Movie-flags#mv_thresholdonvalue) | [mv_thresholdScale](Movie-flags#mv_thresholdscale)|[mv_thresholdShowImage](Movie-flags#mv_thresholdshowimage) | [mv_upperThreshNegativeResps](Movie-flags#mv_upperthreshnegativeresps)|
|[mv_withinArea](Movie-flags#mv_withinarea) |[mv_withinMask](Movie-flags#mv_withinmask) | [mv_xgap](Movie-flags#mv_xgap)|[mv_ygap](Movie-flags#mv_ygap) |