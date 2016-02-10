**From the 1.11.x series onwards, clusters and manually curated groups of nuclei can be copied over to newer versions; see Importing saved cell locations below.**


In short, don't if the major or revision version numbers have changed. 

If only the minor version number is different (the z in version x.y.z), a dataset created in a previous version can be opened.

Datasets saved by versions of the program with different major or revision numbers (the x and y in version x.y.z) cannot be opened in later versions. 

If you created datasets such as clusters or merges that you want to reanalyse in a new version, you can export the nuclei from the dataset to a new folder from the old version, and then run a new analysis on that folder in the new version. To do this, right click the dataset in the population panel, select 'Extract nuclei', then choose a folder to save the images into.

**Importing saved cell locations**

If you are on the 1.11.x series, upgrade to 1.11.6. This adds the necessary export function.

Select a dataset, and from the right-click menu choose 'Save cell locations':

![exporting_cells.png](https://bitbucket.org/repo/eA585a/images/3564372690-exporting_cells.png)

This will export a .cell file with the dataset name into the analysis folder. The '.cell' file contains a description of the nuclei in the dataset, and all the children of that dataset.

Once you have upgraded the software to the newest version (1.12.0 minimum), run the nucleus detection on the original images, to create a new dataset:

![new_analysis.png](https://bitbucket.org/repo/eA585a/images/3853952058-new_analysis.png)

From the right-click menu select 'Relocate cells':

![relocate.png](https://bitbucket.org/repo/eA585a/images/3318604377-relocate.png)

Choose the '.cell' file you exported earlier:

![choose_cell_file.png](https://bitbucket.org/repo/eA585a/images/4206570837-choose_cell_file.png)

The matching cells and from the selected dataset will be added as new child datasets:

![new_clusters.png](https://bitbucket.org/repo/eA585a/images/1852593298-new_clusters.png)