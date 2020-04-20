# Contents
- [What are CTVs](#what-are-ctvs)
- [For what are CTVs used in VIEW?](#for-what-are-ctvs-used-in-view)
- [How do I specify the CTV that VIEW should use?](#how-do-i-specify-the-ctv-that-view-should-use)
- [Which CTVs are currently available?](#which-ctvs-are-currently-available)
  - [CTV_Method=0](#ctv_method-0)
  - [CTV_Method=22](#ctv_method-22)
  - [CTV_Method=35](#ctv_method-35)
  - [CTV_Method=300](#ctv_method-300)
  - [CTV_Method=301](#ctv_method-301)
  - [CTV_Method=302](#ctv_method-302)
  - [CTV_Method=303](#ctv_method-303)
  - [CTV_Method=300](#ctv_method-330)
  - [CTV_Method=301](#ctv_method-331)
  - [CTV_Method=302](#ctv_method-332)
  - [CTV_Method=303](#ctv_method-333)

- [Can I specify a custom CTV method?](#can-i-specify-a-custom-ctv-method)


# What are CTVs?

CTV stands for "Curve to Value". It essentially is a function that converts a time trace ("Curve") to a scalar ("Value") and is used to convert a calcium imaging recording, which is essentially a collection of pixel-wise time trace data into a an overview frame, in which each pixel is represented by a scalar value.

# For what are CTVs used in VIEW?

CTVs are used to generate overviews and tapestries.

# How do I specify the CTV that VIEW should use?
The method used for CTV calculation is be specified primarily using the flag [CTV_Method](Report-generation-flags#ctv_method). For specific cases, specification of other flags are also required, as detailed in the following subsections.

## Internally implemented CTVs

When the flag [CTV_Method](Report-generation-flags#ctv_method) is set to be a number, VIEW uses an internal CTV. The list of internally implemented CTVs is available in the next section. Some CTV methods, like 22, may use further parameters like [CTV_firstframe](Report-generation-flags#ctv_firstframe) and [CTV_lastframe](Report-generation-flags#ctv_lastframe). Other CTV methods, like 35, might require the stimulus onset and offset values to be specified in measuerement list files.

## Custom CTVs

A custom CTV is expected to be in the form of a python function in a file on the filesystem. Here is a guide to creating it. The flag [CTV_Method](Report-generation-flags#ctv_method) must then be set to the name of the python function and the flag [CTV_MethodFile](Report-generation-flags#ctv_methodfile) to the path of the file containing the python function.

# Which CTVs are currently available?
## [CTV_Method](Report-generation-flags#ctv_method) = 0
### Definition
This is an alias for [CTV_Method = 303](#ctv_method-303)

## [CTV_Method](Report-generation-flags#ctv_method) = 22
### Definition
A - B, where<br>A=average of three frames around the frame specified by [CTV_lastframe](Report-generation-flags#ctv_lastframe)<br>B=average of three frames around the frame specified by [CTV_firstframe](Report-generation-flags#ctv_firstframe).
### Illustration
![ctv22](uploads/c1873a421968e11d914c8e04bc665755/ctv22.png)


## [CTV_Method](Report-generation-flags#ctv_method) = 35
### Definition
A - B, where<br>A=three-frame-average around the maximum response in an interval of 3 seconds after the onset of the first stimulus<br>B=mean of 3 frames before the onset of the first stimulus
### Illustration
![ctv35_1](uploads/1b2019952e3222757e77d24c34385a38/ctv35_1.png)
![ctv35_2](uploads/321458459530efb9289507447de604ae/ctv35_2.png)

## [CTV_Method](Report-generation-flags#ctv_method) = 300
### Definition
Mean of all frames (useful for simulated photographs)

## [CTV_Method](Report-generation-flags#ctv_method) = 301
### Definition
Mean of frames 5 to 10, which is generally before stimulus onset. Useful for morphological views.

## [CTV_Method](Report-generation-flags#ctv_method) = 302
### Definition
Mean of frames between flags values <first_frame> and <last_frame>. One possible use: calculate morphological image by specifying manually the range of frames to average.

## [CTV_Method](Report-generation-flags#ctv_method) = 303
### Definition
Mean of background frames, calculated using first stimulus onset and the flags LE_StartBackground and LE_PrestimEndBackground. Can be useful to visualize and compare baseline values of signals.
### Illustration
![ctv0](uploads/88e871ca993f72dd8af7950194ace55c/ctv0.png)

## [CTV_Method](Report-generation-flags#ctv_method) = 330
### Definition
Median of all frames (useful for simulated photographs)

## [CTV_Method](Report-generation-flags#ctv_method) = 331
### Definition
Median of frames 5 to 10, which is generally before stimulus onset.

## [CTV_Method](Report-generation-flags#ctv_method) = 332
### Definition
Median of frames between flags values <first_frame> and <last_frame>. 

## [CTV_Method](Report-generation-flags#ctv_method) = 333
### Definition
Same as [CTV_Method](Report-generation-flags#ctv_method) = 303, but using median instead of mean.