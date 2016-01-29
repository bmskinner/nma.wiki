To run a new morphology analysis, click 'New analysis' in the top panel.

The following setup screen is shown:

![new_analysis_setup.png](https://bitbucket.org/repo/eA585a/images/1357405359-new_analysis_setup.png)

This contains the following sections:

*Nucleus type*

A dropdown list to select the type of nucleus being analysed. Defaults to rodent sperm nuclei.

**Detection methods**

*Threshold* 

![detection_threshold.png](https://bitbucket.org/repo/eA585a/images/1734830503-detection_threshold.png)

Uses an absolute signal intensity cutoff to decide what is a nucleus and what is not.

*Edge detection*

![detection_edge.png](https://bitbucket.org/repo/eA585a/images/2464943921-detection_edge.png)

Uses the [Canny edge detection](https://en.wikipedia.org/wiki/Canny_edge_detector) method to find edges in the image. 

Auto-threshold: will attempt to calculate optimal low and high thresholds for each image. Not as robust as setting them manually.

Low threshold: Suppress weak edge pixels due to noise lower than this value. The default value was empirically chosen to work on mouse sperm images.

High threshold: Suppress weak edge pixels due to noise higher than this value. The default value was empirically chosen to work on mouse sperm images.

Kernel radius: The radius for [Gaussian blurring](https://en.wikipedia.org/wiki/Gaussian_blur?searchDepth=1). The radius of the Gaussian convolution kernel used to smooth the source image prior to gradient calculation. The default value is 16.

Kernel width: The number of pixels across which the Gaussian kernel is applied. The included implementation will reduce the radius if the contribution of pixel values is deemed negligable, so this is actually a maximum radius. Must be at least 2.

Closing radius: The radius of the circle used for [morphological closing](https://en.wikipedia.org/wiki/Closing_%28morphology%29).

Use Kuwahara filter: [This smoothing filter](https://en.wikipedia.org/wiki/Kuwahara_filter) is better at preserving edges than the standard Gaussian filter. If enabled, the kernel size must be an odd number.

Flatten chromocentres: Bright internal structures can cause the edge detector to pick the wrong feature as the nucleus outline. This option sets any pixels brighter than the threshold value to equal the threshold, thereby removing bright peaks.

**Detection settings**

![detection.png](https://bitbucket.org/repo/eA585a/images/2780400169-detection.png)

Once objects have been detected by thresholding or edge detection, it must be decided whether they are really nuclei. These settings filter objects on size and shape.

Min and max size: constraints on area. Defaults are for unswelled nuclei imaged at 100x magnification

Min and max circ: constraint on [circularity](https://en.wikipedia.org/wiki/Roundness_%28object%29). A value of 1 is a perfect circle; a value of zero is entirely non-circular.

Profile window: The window size used to generate morphology profiles. Too low, and you won't detect any features of interest. Too high, and you get enough resolution. The image below shows the effect of the window size from 1-30 on the profiles generated in mouse sperm:

![profile.png](https://bitbucket.org/repo/eA585a/images/2648077276-profile.png)

Scale: allows the real size of images to be entered, so statistics can be presented in microns as well as in pixels. This can be updated after an analysis is complete.

**Refold settings**

![refold_settings.png](https://bitbucket.org/repo/eA585a/images/1264473941-refold_settings.png)

Choose whether or not to refold a consensus nucleus during the analysis. This can be run later instead if desired. Only use the 'Fast' method; the others are experimental and break things.

**Run the analysis**

When you click 'OK' you are asked to choose a folder of images (or a folder of folders of images).

![new_analysis_dir.png](https://bitbucket.org/repo/eA585a/images/449301451-new_analysis_dir.png)

To help you choose appropriate settings, a preview will open, showing the pipeline for detecting objects in the first image of the folder selected. Each image enlarge when clicked.  If you are happy with the result, select 'Proceed with analysis', otherwise return to the settings and make adjustments. The 'Prev' and 'Next' buttons allow nucleus detection to be run on successive images in the folder(s).

![ImageProberPipline.png](https://bitbucket.org/repo/eA585a/images/4067627327-ImageProberPipline.png)

Once you have finished the setup, The analysis will begin. 

![running_new_analysis.png](https://bitbucket.org/repo/eA585a/images/755912788-running_new_analysis.png)

A progress bar in the upper left of the screen (above the log panel) shows the progress through the images in the selected folder. 

Each file processed is listed in the log window, and details whether a nucleus was found or not. If no nuclei are found in any of the images, no datasets will be returned after the 'All done' message appears. If nuclei were detected, the new population will appear in the populations panel.

