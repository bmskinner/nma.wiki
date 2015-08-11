To run a new morphology analysis, click 'New analysis' in the top panel.

The following setup screen is shown:

![new_analysis.png](https://bitbucket.org/repo/eA585a/images/232404220-new_analysis.png)

This contains the following:

Nucleus type: a dropdown list to select the type of nucleus being analysed. Defaults to rodent sperm nuclei.

Detection methods:

Threshold. Uses an absolute signal intensity cutoff to decide what is a nucleus and what is not.

![detection_threshold.png](https://bitbucket.org/repo/eA585a/images/1734830503-detection_threshold.png)

Edge detection. Uses the [Canny edge detection](https://en.wikipedia.org/wiki/Canny_edge_detector) method to find edges in the image. 

Low threshold: Suppress weak edge pixels due to noise lower than this value
High threshold: Suppress weak edge pixels due to noise higher than this value
Kernel radius: The radius for [Gaussian blurring](https://en.wikipedia.org/wiki/Gaussian_blur?searchDepth=1).
Kernel width:
Closing radius: The radius of the circle used for [morphological closing](https://en.wikipedia.org/wiki/Closing_%28morphology%29).

![detection_edge.png](https://bitbucket.org/repo/eA585a/images/3344539541-detection_edge.png)