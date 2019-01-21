If only the minor or bugfix version number is different (the y and z in version x.y.z), a dataset created in a previous version can be opened.

Datasets saved by versions of the program with a different major numbers (the x in version x.y.z) cannot be opened in later versions. 

If however a dataset has become corrupted, and will not open properly in a newer version of the software, the cell locations can be extracted, so any manual curation is not lost.

##Extracting cell locations

Clusters and manually curated groups of nuclei can be copied over from older to newer versions. 

1) in the older version of the program, select the dataset you want to export, right click and select the 'Save cell locations' option.

![exporting_cells.png](https://bitbucket.org/repo/eA585a/images/3564372690-exporting_cells.png)

This will export a .cell file with the dataset name into the analysis folder. The '.cell' file contains a description of the nuclei in the dataset, and all the children of that dataset.

2) Update the software to the newest version, and run nucleus detection on the original images, to create a new dataset:

![new_analysis.png](https://bitbucket.org/repo/eA585a/images/3853952058-new_analysis.png)

3) From the right-click menu select 'Relocate cells':

![relocate.png](https://bitbucket.org/repo/eA585a/images/3318604377-relocate.png)

4) Choose the '.cell' file you exported earlier:

![choose_cell_file.png](https://bitbucket.org/repo/eA585a/images/4206570837-choose_cell_file.png)

The matching cells from the selected dataset will be added as new child datasets:

![new_clusters.png](https://bitbucket.org/repo/eA585a/images/1852593298-new_clusters.png)