`void CUDASignatures::compute_histogram_on_cuda(pix_data **images, int *widths, int *heights, int *depths, double *outputs, long *sizes, int *bits)`

Accepts cuda allocated variables of cPixels, cWidths, cHeights, cDepths, cOutputs, cSizes, cBits.

* cPixels is an array of pixel_data for each image to be processed.
* cWidths is an array of ints containing image widths for each image to be processed.
* cHeights is an array of ints containing image heights for each image to be processed.
* cDepths is an array of ints containing image depths for each image to be processed.
* cOutputs is the output array of doubles for each image, this will be populated by the function for each image and will include the histogram data for intensity of the pixels in the images
* cSizes is an array of long type containing the size of the images
* cBits is an array of ints containing the bit size of the images

This function launches the kernel which will run the function:

`__device__ void multiscalehistogram(pix_data *data, double *out, int *width, int *height, int *depth, int *bits)`

This accepts all of the same variables that the `compute_histogram_on_cuda` accepts.

This function will run through each set of pixel data passed to it and run the  function:

`__device__ void histogram(pix_data *data, double *bins, unsigned short bins_num, int imhist, int *width, int *height, int *depth, int *bits)`

This function accepts:
* data an array of pix_data
* bins an array of doubles which are temporary containers for the histogram data
* bins_num a number which denotes which bin the histogram data should be populated into
* imhist an int denoting whether or not a min and max intensity value should be calculated before running the histogram calculation
* width same as cWidth
* height same as cHeight
* depth same as cDepth
* bits same as cBits

This function will loop through all of the pixels and find the min and max intensity it will then allocate the remaining pixels into a histogram which shows the count of pixels with the same intensity.

