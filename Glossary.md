# Analysis pipelines

## Shift correction
Correction applied to remove transformation (translation, rotation, shearing etc) differences between measurements that were acquired in series from an animal. This process involves reducing the movie of each measurement to a summary background image, finding transforms to remove transformation differences between these summary background images and applying the resulting transforms to all frames of a movie.

## Maximum-Correlation summary image
This summary image is calculated by dividing all the frames into batches, calculating pixel-wise correlation within each batch and then calculating the maximum of the correlations across batches. 

**Original reference:** Pnevmatikakis, E. A., Soudry, D., Gao, Y., Machado, T. A., Merel, J., Pfau, D., … Paninski, L. (2016). Simultaneous Denoising, Deconvolution, and Demixing of Calcium Imaging Data. Neuron, 89(2), 285. https://doi.org/10.1016/j.neuron.2015.11.037

# Tapestries

## Tapestry
A report in HTML format. Contains a tabular arrangement of images. Sometimes contains plots, tables and other information as well.

