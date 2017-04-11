The signals overview tab shows an aggregate of the positions of nuclear signals. However, this is just based on drawing circles of about the right size at the position of the signal centre of mass. Irregularly shaped signals may look different. Signal warping can be used to fit the signals from one nucleus onto the shape of another nucleus.

When warping signals, there are a number of choices:

* the dataset to take nuclei from - this is the dataset with the signals
* the dataset to warp the signals onto - this is a dataset with a consensus nucleus. It can be the same as the source dataset
* the signal group to be warped - these are the particular FISH signals you want to warp


Info | Image
-----|------
The Nuclear signals overview tab. The consensus nucleus with basic signal positions and sizes from each nucleus in the dataset | ![basic_signals.png](https://bitbucket.org/repo/eA585a/images/1202302500-basic_signals.png)
The signal warping dialog window. | ![new_signal_warp.png](https://bitbucket.org/repo/eA585a/images/3578873728-new_signal_warp.png)
A warp in progress, mapping the signals in a dataset onto the consensus of the same dataset. As each signal is processed, the image will update. The average pixel intensity across all the warped nuclei is drawn; hence background noise generally fades away even without thresholding of signals | ![warp_in_progress.png](https://bitbucket.org/repo/eA585a/images/2723672613-warp_in_progress.png) 
The final result of the signal warping. All signals have been aggregated onto the consensus. The result is a heat-map of where signals were observed in the population of nuclei | ![warp_finished.png](https://bitbucket.org/repo/eA585a/images/353288323-warp_finished.png)
Choosing a different target dataset can allow an estimation of how signals are organised across different cells. Here, the signals from the swollen nuclei above have been warped to fit onto the consensus nucleus from an unswelled dataset. This requires both datasets to have the same segmentation pattern, and caution should be taken when interpreting such drastic transformations | ![warp_different_datasets.png](https://bitbucket.org/repo/eA585a/images/3830363712-warp_different_datasets.png)