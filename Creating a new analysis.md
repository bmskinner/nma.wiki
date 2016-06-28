To run a new morphology analysis, click 'New analysis' in the top panel.

The following setup screen is shown:

![new_analysis.png](https://bitbucket.org/repo/eA585a/images/2793912002-new_analysis.png)

This contains the following sections:

**Nucleus type**

A dropdown list to select the type of nucleus being analysed. Defaults to rodent sperm nuclei. The choice of nucleus type determines the rules that will be used to identify points of interest in the nucleus.

**Detection methods**

These determine the method used to find the edges of the nuclei in the input images.

*Threshold* 

![detection_threshold.png](https://bitbucket.org/repo/eA585a/images/1734830503-detection_threshold.png)

Uses an absolute signal intensity cutoff to decide what is a nucleus and what is not.

*Edge detection*

![detection_edge.png](https://bitbucket.org/repo/eA585a/images/2464943921-detection_edge.png)

Uses the [Canny edge detection](https://en.wikipedia.org/wiki/Canny_edge_detector) method to find edges in the image. 

* Auto-threshold: will attempt to calculate optimal low and high thresholds for each image. Not as robust as setting them manually.

* Low threshold: Suppress weak edge pixels due to noise lower than this value. The default value was empirically chosen to work on mouse sperm images.

* High threshold: Suppress weak edge pixels due to noise higher than this value. The default value was empirically chosen to work on mouse sperm images.

* Kernel radius: The radius for [Gaussian blurring](https://en.wikipedia.org/wiki/Gaussian_blur?searchDepth=1). The radius of the Gaussian convolution kernel used to smooth the source image prior to gradient calculation. The default value is 16.

* Kernel width: The number of pixels across which the Gaussian kernel is applied. The included implementation will reduce the radius if the contribution of pixel values is deemed negligable, so this is actually a maximum radius. Must be at least 2.

* Closing radius: The radius of the circle used for [morphological closing](https://en.wikipedia.org/wiki/Closing_%28morphology%29).

* Use Kuwahara filter: [This smoothing filter](https://en.wikipedia.org/wiki/Kuwahara_filter) is better at preserving edges than the standard Gaussian filter. If enabled, the kernel size must be an odd number.

* Flatten chromocentres: Bright internal structures can cause the edge detector to pick the wrong feature as the nucleus outline. This option sets any pixels brighter than the threshold value to equal the threshold, thereby removing bright peaks.

**Detection settings**

Once potential nuclei have been detected by thresholding or edge detection, it must be decided whether they are really nuclei. These settings filter the objects on size and shape.

![detection_settings.png](https://bitbucket.org/repo/eA585a/images/3815420323-detection_settings.png)

* Image channel: the colour channel containing the nuclei

* Min and max size: constraints on area. Defaults are for unswelled nuclei imaged at 100x magnification

* Min and max circ: constraint on [circularity](https://en.wikipedia.org/wiki/Roundness_%28object%29). A value of 1 is a perfect circle; a value of zero is entirely non-circular.

* Profile window: The window size used to generate morphology profiles. Too low, and you won't detect any features of interest. Too high, and you get enough resolution. The profile window is set as a faction of the perimeter of each nucleus, from zero to one. The default value is 5% of the perimeter, 0.05. The effect of the window size can be seen in the description of the angle window explorer [here](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Angle%20window%20size%20explorer). The angle window can be altered after an analysis has been run.

* Scale: allows the real size of images to be entered, so statistics can be presented in microns as well as in pixels. This can be updated after an analysis is complete.

* Keep filtered nuclei: if this is ticked, any objects that fail the detection parameters here will not be thrown out, but will be kept as a separate collection of nuclei.

**Refold settings**

![refold_settings.png](https://bitbucket.org/repo/eA585a/images/887555528-refold_settings.png)

Choose whether or not to refold a consensus nucleus during the analysis. This can also be run after an analysis is complete.

**Copying settings**

At the bottom of the window is a 'Copy' button. If another dataset is open in the software when you are creating the new analysis, you can copy its detection parameters.

![copy_button.png](https://bitbucket.org/repo/eA585a/images/1161114636-copy_button.png)

**Run the analysis**

When you click 'OK' you are asked to choose a folder of images (or a folder of folders of images).

![new_analysis_dir.png](https://bitbucket.org/repo/eA585a/images/449301451-new_analysis_dir.png)

To help you choose appropriate settings, a preview will open, showing the pipeline for detecting objects in the first image of the folder selected. Each image enlarge when clicked.  If you are happy with the result, select 'Proceed with analysis', otherwise return to the settings and make adjustments. The 'Prev' and 'Next' buttons allow nucleus detection to be run on successive images in the folder(s).

![ImageProberPipline.png](https://bitbucket.org/repo/eA585a/images/4067627327-ImageProberPipline.png)

Once you have finished the setup, The analysis will begin. 

![running_new_analysis.png](https://bitbucket.org/repo/eA585a/images/755912788-running_new_analysis.png)

A progress bar in the upper left of the screen (above the log panel) shows the progress through the images in the selected folder. 

Each file processed is listed in the log window, and details whether a nucleus was found or not. If no nuclei are found in any of the images, no datasets will be returned after the 'All done' message appears. If nuclei were detected, the new population will appear in the populations panel.

