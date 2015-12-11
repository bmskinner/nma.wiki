**Version 1.11.5 onwards**

The edge detection and segmentation does not always work perfectly, and so cells can be included in a dataset that have wonky outlines. This can throw off the profiling and comparisons between datasets.

Manual curation allows you to accept or reject each cell in a dataset. Acceptable cells are copied to a new dataset and reanalysed. The old dataset is not affected.

**Example**

This is a wonky cell:

![wonky_cell.png](https://bitbucket.org/repo/eA585a/images/1683079330-wonky_cell.png)

We can use the manual curation to remove such cells.

Right-click the dataset to curate, and select the 'Curate' option:

![curate_option.png](https://bitbucket.org/repo/eA585a/images/2846248832-curate_option.png)

A window opens showing a nucleus from the dataset. The original source image is shown, with the segmented outline of the nucleus overlaid. Choose whether to keep or reject the nucleus:

![keep_reject.png](https://bitbucket.org/repo/eA585a/images/1457081618-keep_reject.png)

The next nucleus will be shown; this continues until all nuclei have been accepted or rejected. At this point, the accepted nuclei are added to a new dataset, and a new morphology analysis is run.