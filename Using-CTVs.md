# Contents
- [What are CTVs](#what-are-ctvs)
- [For what are CTVs used in VIEW?](#for-what-are-ctvs-used-in-view)
- [How do I specify the CTV that VIEW should use?](#how-do-i-specify-the-ctv-that-view-should-use)
- [Which CTVs are currently available?](#which-ctvs-are-currently-available)
  - [CTV_Method=22](#ctv_method-22)
  - [CTV_Method=35](#ctv_method-35)
  - [CTV_Method=0](#ctv_method-0)
- [Can I specify a custom CTV method?](#can-i-specify-a-custom-ctv-method)


# What are CTVs?

CTV stands for "Curve to Value". It essentially is a function that converts a time trace ("Curve") to a scalar ("Value") and is used to convert a calcium imaging recording, which is essentially a collection of pixel-wise time trace data into a an overview frame, in which each pixel is represented by a scalar value.

# For what are CTVs used in VIEW?

CTVs are used to generate overviews and tapestries.

# How do I specify the CTV that VIEW should use?

The method CTVs is calculated can be specified in the flag [CTV_Method](Report-generation-flags#ctv_method). Some CTV methods, like 22, may use further parameters like [CTV_firstframe](Report-generation-flags#ctv_firstframe) and [CTV_lastframe](Report-generation-flags#ctv_lastframe). Other CTV methods, like 35, might require the stimulus onset and offset values to be specified in measuerement list files.

# Which CTVs are currently available?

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

## [CTV_Method](Report-generation-flags#ctv_method) = 0
### Definition
Average of the values from the third frame to the onset of the first stimulus. Can be useful to visualize and compare baseline values of signals.
### Illustration
![ctv0](uploads/7d994b562e32f158369d7b6ec9c60277/ctv0.png)

# Can I specify a custom CTV method?
Yes! Coming soon!