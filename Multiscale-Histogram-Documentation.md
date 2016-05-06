`void CUDASignatures::compute_histogram_on_cuda(pix_data **images, int *widths, int *heights, int *depths, double *outputs, long *sizes, int *bits)`

Accepts cuda allocated variables of cPixels, cWidths, cHeights, cDepths, cOutputs, cSizes, cBits.

* cPixels is an array of pixel_data for each image to be processed.
* cWidths is an array of ints containing image widths for each image to be processed.
* cHeights is an array of ints containing image heights for each image to be processed.
* cDepths is an array of ints containing image depths for each image to be processed.
* cOutputs is the output array of doubles for each image, this will be populated by the function for each image and will include the histogram data for intensity of the pixels in the images
* cSizes is an array of long type containing the size of the images
* cBits is an array of ints containing the bit size of the iamges