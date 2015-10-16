This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Tab%20panel)

It allows clustering to be run on a dataset, and shows information on clustering analyses that have been run previously. When a cluster groups are available, the analysis parameters for the groups are shown in the table.

![clusters_panel.png](https://bitbucket.org/repo/eA585a/images/2739884478-clusters_panel.png)

To run a new clustering analysis, click 'Cluster population'

Clustering is carried out on the parameters:

* Area
* Circularity
* Aspect ratio

This opens the setup window:

![cluster_setup.png](https://bitbucket.org/repo/eA585a/images/412391648-cluster_setup.png)

The choice is between hierarchical clustering and expectation maximisation.

For hierarchical clustering, the following options can be set:

* Method 
* Target number of clusters

For EM clustering, the following options can be set:

* Iterations

For both, the option to include modality points is available. This allows the clusterer to use the angles within the frankenprofile in the clustering process. Dip-test p-values are calculated for each position in the frankenprofile, and the positions with the *n* lowest values are used. The value *n* is set with the 'Number of modality points' option.