The signals overview tab shows an aggregate of the positions of nuclear signals. However, this is just based on drawing circles of about the right size at the position of the signal centre of mass:

![Unwarped_signals.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Warping_1_signal_overview.png)

 Irregularly shaped signals may look different. Signal warping can be used to fit the signals from one nucleus onto the shape of another nucleus. The method is described in more detail in [our paper](https://www.ncbi.nlm.nih.gov/pubmed/30717218).

When warping signals, there are a number of choices:

* the dataset to take nuclei from - this is the dataset with the signals
* the dataset to warp the signals onto - this is a dataset with a consensus nucleus. It can be the same as the source dataset
* the signal group to be warped - these are the particular FISH signals you want to warp

## How to warp signals

* Select the datasets to ba available in the populations panel. This means select the datasets you want to take signals from, and any datasets you want to warp signals onto. All selected datasets must have a consensus nucleus. All selected datasets must have the same segmentation pattern.

* Switch to the nuclear signals overview tab, and click the 'Warp signals' button. The button will be greyed out if the selected datasets are not suitable for warping.

* The signal warping dialog will open. Configure the warping you want to run.

![Warping_dialog_header.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Warping_dialog_header.png)

Option | Affects
-----|------
Source dataset | The dataset that FISH signals are taken from
Signal group | The FISH signal group to use
Target dataset | The consensus shape to warp signals onto
Min threshold | Threshold signal images before warping; removes any signal below the given threshold. This can help to remove background if the images are very noisy. The default value is the threshold initially used for signal detection.
Binarise | Should images be converted to binary before warping. This can help avoid skewing due to different signal intensities in the images.
Only include cells with signals | Tick to only warp nuclei for which signals were detected, and are drawn in the nuclear signal overview chart. This allows an extra level of background filtering. Untick if you know your signals were difficult to detect.

* Once you have set up the analysis, click 'Run'. A progress bar will show the warping progress. When the warping is complete, the warped result will be added to the left table.

## Visualising warped signals

* Click a row in the table to load the warped image. Images can be adjusted via the 'Display' options.


Option | Affects
-----|------
Pseudocolour signals | If ticked, the warped signal will be pseudocoloured with the signal group colour (this can be changed in the signal overview tab by double clicking the signal group colour). If unticked, the warped signal will be drawn in greyscale, with black representing the most intense signal. If multiple warped signals are selected, pseudocolours help show the overlap of territories.
Threshold | Apply a minimum threshold to a warped signal to explore the region of greatest signal intensity. The default is to have no threshold

* Select multiple rows to see a composite image of the warped signals

* If at least two warped images onto the same target shape are present, the  multi-scale structural similarity index between them will be calculated and displayed at the bottom of the window.

## Exporting warped signals

Images can be exported in two ways using the buttons in the display settings panel:

1) 'Export without consensus' will save a TIFF file of the warped image without the nuclear outline. 

2) 'Export with consensus' will save a TIFF file of the warped image including the nuclear outline.

In either case, if two warped signals are selected, the default option is to assign each warped image a colour designed to highlight similarities and differences between the images. These colours are different to the image displayed in the warper, which use the signal group pseudocolours.

## Screenshots

Info | Image
-----|------
The Nuclear signals overview tab. The consensus nucleus with basic signal positions from each nucleus in the dataset | ![basic_signals.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Warping_1_signal_overview.png)
The signal warping dialog window. | ![new_signal_warp.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Warping_2_warp_dialog.png)
The final result of the signal warping. All signals have been aggregated onto the consensus. The result is a heat-map of where signals were observed in the population of nuclei | ![warp_finished.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Warping_3_warp_result.png)
Resulting image exported using the 'Export with consenus' button | ![export_image.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Warped_image_consensus_export.PNG)
Resulting image exported using the 'Export without consensus' button | ![export_image.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Warped_image_noconsensus_export.PNG)

## Comparing warped images

If two warped images with the same target shape are selected, the multi-scale structural similarity index (MS-SSIM) will be calculated between them. This is a value between 0 and 1, in which identical images have a value of 1, and images with no similarities have a value of 0.

An existing implementation of MS-SSIM is used for this; see the [paper by Renieblas _et al._, 2017](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5527267/).

The MS-SSIM is displayed at the bottom of the signal warping dialog:  

![image.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Warping_5_dual_images_selected.png)


More detail can also be found by clicking the 'MS-SSIM' button, which will open a new dialog displaying the full breakdown of components making up the MS-SSIM score (luminance, contrast, structure). 

Within the MS-SSIM dialog, it is also possible to generate per-cell MS-SSIM scores. This applies to cells with more than one signal group (e.g. a Cy3 and a FITC signal in the same cell). An MS-SSIM score will be calculated between the two signal images in every cell, and the resulting range of MS-SSIM scores will be displayed.

![image.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Warping_6_MSSSIM_dialog.png)