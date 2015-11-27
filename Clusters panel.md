This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Tab%20panel)

It allows clustering to be run on a dataset, and shows information on clustering analyses that have been run previously. When a cluster groups are available, the analysis parameters for the groups are shown in the table.

![clustergroups.png](https://bitbucket.org/repo/eA585a/images/3486868777-clustergroups.png)

To run a new clustering analysis, click 'Cluster population'

Clustering is carried out on the parameters:

* Area
* Circularity
* Aspect ratio

This opens the setup window:

![cluster_setup.png](https://bitbucket.org/repo/eA585a/images/1336332991-cluster_setup.png)

There is a choice is between [hierarchical clustering](https://en.wikipedia.org/wiki/Hierarchical_clustering) and [expectation maximisation](https://en.wikipedia.org/wiki/Expectation%E2%80%93maximization_algorithm) clustering.

The default clustering is on area, circularity, aspect ratio, and optionally modality points. A checkbox allows the use of a similarity matrix instead. This is the profile comparison score of every nucleus to every other nucleus. If the similarity matrix is selected, the modality points option will be disabled.

For hierarchical clustering, the following options can be set:

* Method 
* Target number of clusters

For EM clustering, the following options can be set:

* Iterations

For both, the option to include modality points is available. This allows the clusterer to use the angles within the frankenprofile in the clustering process. Dip-test p-values are calculated for each position in the frankenprofile, and the positions with the *n* lowest values are used. The value *n* is set with the 'Number of modality points' option.

**Manual clustering**

If hierarchical clustering was selected, the cluster groups table will show the cluster tree for the dataset. Double click the tree to open the tree viewer.

![tree.png](https://bitbucket.org/repo/eA585a/images/1578253418-tree.png)

To manually extract a group of nuclei as a clulster, click the desired node (e.g. node marked 1 in the image below). All selected nodes become highlighted. Click the button 'Extract selected as cluster' to make the new cluster (marked 2 in the image below). Repeat as needed to make all desired clusters. When finished, click 'Analyse new clusters'. The tree viewer will close, and the new clusters will be analysed.

![manualcluster.png](https://bitbucket.org/repo/eA585a/images/214021012-manualcluster.png)

