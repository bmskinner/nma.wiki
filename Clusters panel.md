This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Tab%20panel)

It allows clustering to be run on a dataset, and shows information on clustering analyses that have been run previously. When a cluster groups are available, the analysis parameters for the groups are shown in the table.

![clustering_tab.png](https://bitbucket.org/repo/eA585a/images/4174153730-clustering_tab.png)

To run a new clustering analysis, click 'Cluster population'

Clustering is carried out on selectable parameters, as shown in the setup dialog.

![new_clustering.png](https://bitbucket.org/repo/eA585a/images/1260095208-new_clustering.png)

The default clustering is on the profile angles within each nucleus. Checkboxes allow selection of other nucleus parameters. For each parameter, the probability is shown that that parameter is unimodal in the population. This aids choosing parameter combinations that will distinguish biologically meaningful clusters.


There is a choice is between [hierarchical clustering](https://en.wikipedia.org/wiki/Hierarchical_clustering) and [expectation maximisation](https://en.wikipedia.org/wiki/Expectation%E2%80%93maximization_algorithm) clustering.

For hierarchical clustering, the following options can be set:

* Method 
* Target number of clusters

For EM clustering, the following options can be set:

* Iterations


**Manual clustering**

If hierarchical clustering was selected, the cluster groups table will show the cluster tree for the dataset. Double click the tree to open the tree viewer.

![tree_viewer.png](https://bitbucket.org/repo/eA585a/images/2176389688-tree_viewer.png)

To manually extract a group of nuclei as a cluster, click the desired node (e.g. node marked 1 in the image below). All selected nodes become highlighted. Click the button 'Extract selected as cluster' to make the new cluster (marked 2 in the image below). Repeat as needed to make all desired clusters. When finished, click 'Analyse new clusters'. The tree viewer will close, and the new clusters will be analysed. If all cells were extracted once, and once only, you will be given the option to join the new clusters into a cluster group.

![manualcluster.png](https://bitbucket.org/repo/eA585a/images/214021012-manualcluster.png)

