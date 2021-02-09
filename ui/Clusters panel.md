This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/ui/Tab%20panel)

It allows clustering and tree-building to be run on a dataset, and shows information on clustering analyses that have been run previously. When a cluster groups are available, the analysis parameters for the groups are shown in the table.

![clustering_tab.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Clusters_panel_overview.png)

There are three ways to generate clusters

* Manually
* Automatically using a clustering algorithm
* [Importing clusters created in another program](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/ui/Manually%20assign%20clusters.md)


To build a hierarchical tree, or to run a new clustering analysis, click 'Cluster automatically'

Both tree-building and clustering are carried out on selectable parameters, as shown in the setup dialog.

*Tree building:*

![clustering_options.png](https://bitbucket.org/repo/eA585a/images/573667086-clustering_options.png)

*Clustering:*

![full_clustering.png](https://bitbucket.org/repo/eA585a/images/1670654273-full_clustering.png)

The default clustering is on the profile angles within each nucleus. Checkboxes allow selection of other nucleus parameters. For each parameter, the probability is shown that that parameter is unimodal in the population. This aids choosing parameter combinations that will distinguish biologically meaningful clusters.


When performing a clustering analysis there is a choice is between [hierarchical clustering](https://en.wikipedia.org/wiki/Hierarchical_clustering) and [expectation maximisation](https://en.wikipedia.org/wiki/Expectation%E2%80%93maximization_algorithm) clustering.

For hierarchical clustering, the following options can be set:

* Method 
* Target number of clusters

For EM clustering, the following options can be set:

* Iterations


**Manual clustering**

If hierarchical clustering was selected, the cluster groups table will show the [Newick format](https://en.wikipedia.org/wiki/Newick_format) cluster tree for the dataset, and a 'Show tree' button will be available. 

![show_tree.png](https://bitbucket.org/repo/eA585a/images/1355758369-show_tree.png)

Clicking this button will launch the tree viewer:

![tree_viewer.png](https://bitbucket.org/repo/eA585a/images/2176389688-tree_viewer.png)

The tree can be highlighted to show cluster memberships. The first dropdown list selects individual clusters to highlight. The second selects cluster groups to highlight. If the dataset has merge sources, these can be applied as a highlight using the "Show merge sources" button.

To manually extract a group of nuclei as a cluster, click the desired node. All selected nodes become highlighted. Click the button 'Extract selected as cluster' to make the new cluster. Repeat as needed to make all desired clusters. When finished, click 'Analyse new clusters'. The tree viewer will close, and the new clusters will be analysed. If all cells were extracted once, and once only, you will be given the option to join the new clusters into a cluster group.

![select_node.png](https://bitbucket.org/repo/eA585a/images/1073859118-select_node.png)


![extracted_node.png](https://bitbucket.org/repo/eA585a/images/353976224-extracted_node.png)

