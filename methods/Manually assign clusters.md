## Import clusters from a file

Sometimes you may want to run clustering on exported data, for example in R, and then create the average shape of each cluster.

```{r}
# This assumes you have created a column "ClusterID" in your data frame
# with the cluster assignments. The ClusterID column should contain
# only integers from 1.
# Syntax is CellID<\t>ClusterID
  map.data <- sample.data %>% dplyr::select(CellID, ClusterID)

  write.table(map.data, file = "cluster_map.tsv", sep = "\t", row.names = F, col.names = F, quote = F)
```

The mapping file created should be a tab-separated file, containing the cell id, and the cluster number to which the cell is assigned. No column headers are needed.

The clustering tab has an option 'Import from file', which allows you to link cells to cluster groups. Select the mapping file, and the clusters will be applied as a new cluster group.

![Filter_collection.gif](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/gifs/Import_clusters.gif)