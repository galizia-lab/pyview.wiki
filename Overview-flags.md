# List of flags
[SO_reverseIt](Overview-flags#so_reverseit), [SO_rotateImage](Overview-flags#so_rotateimage), [SO_cutborder](Overview-flags#so_cutborder), [SO_withinmask](Overview-flags#so_withinmask), [SO_percentileScale](Overview-flags#so_percentilescale), [SO_individualScale](Overview-flags#so_individualscale), [SO_indiScale3factor](Overview-flags#so_indiscale3factor), [SO_percentileValue](Overview-flags#so_percentilevalue), [SO_xgap](Overview-flags#so_xgap), [SO_bgColor](Overview-flags#so_bgcolor), [SO_fgColor](Overview-flags#so_fgcolor), [SO_fontName](Overview-flags#so_fontname), [SO_thresholdOn](Overview-flags#so_thresholdon), [SO_thresholdOnValue](Overview-flags#so_thresholdonvalue), [SO_thresholdShowImage](Overview-flags#so_thresholdshowimage), [SO_thresholdScale](Overview-flags#so_thresholdscale)

# SO_reverseIt

### What does it do?
Specifies whether to flip vertically (i.e. left-right) the overview frame. Is identical to SO_rotateImage eq 7.

**Default value:** libx264

### What values can it take?

Can be one of the following:

- an integer: for backward compatibility with IDL legacy code.
- a string: can be on of the following values:
    - single_tif: exports to single layer tif file
    - stack_tif: exports to multi layer tif file
    - <video_codec>: exports to a video file.

Valid values for <video_codec> (with their video formats) are: libx264 (.mp4), mpeg4 (.mp4), rawvideo (.avi), png (.avi), libvorbis (.ogv), libvpx (.webm)


### Are values expected to be in specific units?
No

### Special Notes
None
