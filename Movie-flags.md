# mv_exportFormat

### What does it do?
Specifies the type of movie output 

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


# mv_realTime

### What does it do?
(auto-generated; needs revision)



**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_SpeedFactor

### What does it do?
Specifies the factor by which the output movie is to be speedup. When set to 1, the frame rate of the output movie will be the same as during camera acquisition. When set to 2, twice as fast and when set to 0.5, half as fast. 

**Default value:** 1

### What values can it take?
(auto-generated; needs revision)
Floats. Must be greater than 0.

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_reverseIt

### What does it do?
Specifies whether to flip vertically each movie frame

**Default value:** False

### What values can it take?
Boolean values. Valid values for True are: ("TRUE", "True", "true", "1") and valid values for False are: ("False", "FALSE", "false", "0").

### Are values expected to be in specific units?
No

### Special Notes
None


# mv_rotateImage

### What does it do?
Specifies the rotation to be applied to each movie frame. When set to 0, no rotation is applied. [This](https://www.harrisgeospatial.com/docs/ROTATE.html.) page contains specifys the mapping between numbers and rotations.

**Default value:** 0

### What values can it take?
Integers among (0, 1, 2, 3, 4, 5, 6, 7)

### Are values expected to be in specific units?
No

### Special Notes
None


# mv_cutborder

### What does it do?
Specifies the number of pixels to remove (cut) from all sides of each movie frame. When set to 0, no pixels are removed.

**Default value:** 0

### What values can it take?
Integers. Must be greater than or equal to 0.

### Are values expected to be in specific units?
Yes. Pixels.

### Special Notes
None


# mv_morphoThreshold

### What does it do?
(auto-generated; needs revision)



**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_withinMask

### What does it do?
(auto-generated; needs revision)



**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_sdSignificanceCut

### What does it do?
(auto-generated; needs revision)



**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_markStimulus

### What does it do?
Specifies the kind of stimulus marking to include. Use 0 for no marking, 1 for a square, 2 for the text 'STIMULUS ON!'

**Default value:** 0

### What values can it take?
Integer among (0, 1, 2)

### Are values expected to be in specific units?
No

### Special Notes
None


# mv_percentileScale
Specifies what minimum and maximum mean during movie scaling. When False, minumum means the lowest value and maximum means the highest value. When True, percentiles are used in conjunction with the flag "mv_percentileValue". If "mv_percentileValue" is 5, then minimum would mean the value at 5th percentile from the bottom and maximum would mean the value at the 5th percentile from the top.

**Default value:** False

### What values can it take?
Boolean values. Valid values for True are: ("TRUE", "True", "true", "1") and valid values for False are: ("False", "FALSE", "false", "0").

### Are values expected to be in specific units?
No

### Special Notes
Related flags: [mv_individualScale](#mv_individualScale), [mv_percentileValue](#mv_percentileValue)

None


# mv_individualScale

### What does it do?
(auto-generated; needs revision)



**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_indiScale3factor

### What does it do?
(auto-generated; needs revision)



**Default value:** 0.2

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_percentileValue

### What does it do?
(auto-generated; needs revision)



**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

0 <= {flag} <= 100

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_xgap

### What does it do?
(auto-generated; needs revision)



**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_ygap

### What does it do?
(auto-generated; needs revision)



**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_correctStimulusOnset

### What does it do?
(auto-generated; needs revision)

time delay between stimulus time and imaging time. If more than 1000 interpreted as ms, else as frames

**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_displayTime

### What does it do?
(auto-generated; needs revision)

if true, sampling times will be added to the bottom of the movie output

**Default value:** True

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_suppressMilliseconds

### What does it do?
(auto-generated; needs revision)

if true, milliseconds will be excluded when printing time on movie frames

**Default value:** False

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_minimumBrightness

### What does it do?
(auto-generated; needs revision)



**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

0 <= {flag} <= 1

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_FirstFrame

### What does it do?
(auto-generated; needs revision)

integer indicating the frame number of the data to use as the first frame of output movie

**Default value:** 0

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_LastFrame

### What does it do?
(auto-generated; needs revision)

integer indicating the frame number of the data to use as the last frame of output movie

**Default value:** -1

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_bgColor

### What does it do?
(auto-generated; needs revision)

string indicating the color of border of the output movie. Valid values are those which can be interpreted as matplotlib colors

**Default value:** k

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_fgColor

### What does it do?
(auto-generated; needs revision)

string indicating the color of annotations to be added onto the border of the output movie. Valid values are those which can be interpreted as matplotlib colors

**Default value:** w

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None


# mv_bitrate

### What does it do?
(auto-generated; needs revision)

string indicating the bitrate for exporting movies. E.g.: 100k is 100 kilobits/s, 1M is 1 megabits/s

**Default value:** 1024k

### What values can it take?
(auto-generated; needs revision)

**TODO**

### Are values expected to be in specific units?
(auto-generated; needs revision)

No

### Special Notes
(auto-generated; needs revision)

None
