**Version 1.11.5 onwards**

The edge detection and segmentation does not always work perfectly, and so cells can be included in a dataset that have wonky outlines. This can throw off the profiling and comparisons between datasets.

Manual curation allows you to accept or reject each cell in a dataset. Acceptable cells are copied to a new dataset and reanalysed. The old dataset is not affected.

**Example**

This is a wonky cell:

![wonky_cell.png](https://bitbucket.org/repo/eA585a/images/1683079330-wonky_cell.png)

We can use the manual curation to remove such cells.

Right-click the dataset to curate, and select the 'Curate' option. A window opens and loads images of all the nuclei in the dataset. By default, they are all aligned to the vertical, as in the left image below. Select the nuclei to keep (the table background will turn green for selected nuclei). Use the 'Select all' option as a shortcut if you only need to skip a few nuclei, as in the right image below. Finally, click 'Make new collection from selected', and the chosen nuclei will be added to a new dataset, and a new morphology analysis run.

![curate.png](https://bitbucket.org/repo/eA585a/images/1619457333-curate.png)
