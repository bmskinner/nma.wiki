To run a new morphology analysis, click 'New analysis' in the top panel.

The following setup screen is shown:

![new_analysis.png](https://bitbucket.org/repo/eA585a/images/232404220-new_analysis.png)

This contains the following:

Nucleus type: a dropdown list to select the type of nucleus being analysed. Defaults to rodent sperm nuclei.

**Detection methods:**

Threshold. Uses an absolute signal intensity cutoff to decide what is a nucleus and what is not.

![detection_threshold.png](https://bitbucket.org/repo/eA585a/images/1734830503-detection_threshold.png)

Edge detection. Uses the [Canny edge detection](https://en.wikipedia.org/wiki/Canny_edge_detector) method to find edges in the image. 

After clicking 'OK', you are asked to select a folder of images (you can also select a folder of folders of images).

![new_analysis_dir.png](https://bitbucket.org/repo/eA585a/images/326633892-new_analysis_dir.png)



Low threshold: Suppress weak edge pixels due to noise lower than this value. The default value was empirically chosen to work on mouse sperm images.

High threshold: Suppress weak edge pixels due to noise higher than this value. The default value was empirically chosen to work on mouse sperm images.

Kernel radius: The radius for [Gaussian blurring](https://en.wikipedia.org/wiki/Gaussian_blur?searchDepth=1). The radius of the Gaussian convolution kernel used to smooth the source image prior to gradient calculation. The default value is 16.

Kernel width: The number of pixels across which the Gaussian kernel is applied. The included implementation will reduce the radius if the contribution of pixel values is deemed negligable, so this is actually a maximum radius. Must be at least 2.

Closing radius: The radius of the circle used for [morphological closing](https://en.wikipedia.org/wiki/Closing_%28morphology%29).


![detection_edge.png](https://bitbucket.org/repo/eA585a/images/3344539541-detection_edge.png)


**Detection settings:**

![detection_settings.png](https://bitbucket.org/repo/eA585a/images/1015016892-detection_settings.png)

Once objects have been detected by thresholding or edge detection, it must be decided whether they are really nuclei. These settings filter objects on size and shape.

Min and max size: constraints on area. Defaults are for unswelled nuclei imaged at 100x magnification

Min and max circ: constraint on [circularity](https://en.wikipedia.org/wiki/Roundness_%28object%29). A value of 1 is a perfect circle; a value of zero is entirely non-circular.

Profile window: The window size used to generate morphology profiles. A higher value lowers noise and lowers resolution. A lower value increases noise and resolution.

**Refold settings**

![refold_settings.png](https://bitbucket.org/repo/eA585a/images/1264473941-refold_settings.png)

Choose whether or not to refold a consensus nucleus during the analysis. This can be run later instead if desired. Only use the 'Fast' method; the others are experimental and break things.

**Run the analysis**

When you click 'OK' you are asked to choose a folder of images (or a folder of folders of images).

![new_analysis_dir.png](https://bitbucket.org/repo/eA585a/images/449301451-new_analysis_dir.png)

The analysis will then begin.