# Signatures #

```C
compute_haarlick_on_cuda(cPixels, cWidths, cHeights, cDepths, cOutputs, cSizes, cBits);
haarlick(pix_data *pixels, double *distance, double *out, int *height, int *width, int *depth, unsigned short int *bits);
BasicStatistics(pix_data *color_data, double *min, double *max, int bins, int num_pixels);
Extract_Texture_Features(int distance, int angle, register u_int8_t **grays, int rows, int cols, int max_val);
```

# Usage #

Accepts CUDA-allocated variables of `cPixels`, `cWidths`, `cHeights`, `cDepths`, `cOutputs`, `cSizes`, and `cBits`. 

* `cPixels` is an array of `pixel_data` for each image to be processed.
* `cWidths` is an array of ints containing image widths for each image to be processed.
* `cHeights` is an array of ints containing image heights for each image to be processed.
* `cDepths` is an array of ints containing image depths for each image to be processed.
* `cOutputs` is the output array of doubles for each image. This will be populated by the function for each image and will include the data for:
 * Angular Second Moment
 * Contrast
 * Correlation
 * Variance
 * Inverse Difference Moment
 * Sum Average
 * Sum Variance
 * Sum Entropy
 * Entropy
 * Difference Variance
 * Difference Entropy
 * Measure of Correlation 1
 * Measure of Correlation 2
 * Max Correlation Coefficient
 * Information on these functions are available here: http://murphylab.web.cmu.edu/publications/boland/boland_node26.html

* `cSizes` is an array of `long` type containing the size of the images.
* `cBits` is an array of `int`s containing the bit size of the images.

This function calls 

`haarlick` 

This function accepts:
* `pixels`: Same as `cPixels`.
* `distance`: A global variable declared in `compute_haarlick_on_cuda`, set to 0.
* `out`: Same as `cOutputs`.
* `height`: Same as `cHeights`.
* `width`: Same as `cWidths`.
* `depth`: Same as `cDepths`.
* `bits`: Same as `cBits`.

This is the main Haarlick function which actually performs the calculations. First it calls:

`BasicStatistics`

which accepts:

* `color_data`: Same as `cPixels`.
* `min`: An array of `double`s.
* `max`: An array of `double`s.
* `bins`: An `int`, set to 0 always.
* `num_pixels` An `int` which is set to the amount of pixels in the image (`height*width*depth`).

This function will return the average min/max intensity values of the images in the arrays of `min` and `max`.

The `haarlick` function will now call the 

`ExtractTextureFeatures`

function which computes the values listed above (Angular Second Moment, Contrast, Correlation, etc.).

After these values are computed and set, the `out` variable is populated with the calculated values and the function ends. 
The `compute_haarlick_on_cuda` function will now place the values placed into `out` into the output file that the program generates.