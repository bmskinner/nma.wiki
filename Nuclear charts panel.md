This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Tab%20panel), and contains further tabs:

Tab | Contains
-----|------
Average stats | Mean and 95% confidence intervals for nuclear statistics
Boxplots | This tab shows information on [nuclear statistics](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Nuclear%20statistics) for selected datasets in a series of boxplots. The colour of each series in the boxplot reflects the dataset colour in the [populations panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Populations%20Panel). To change colours, double click the dataset colour squares in the populations panel. ![nuclear_boxplots.png](https://bitbucket.org/repo/eA585a/images/3644181749-nuclear_boxplots.png)


* Histograms
* Stats
* Magnitude
* Overlays
* Scatter

**Average stats**

This shows the

**Boxplots**





**Histograms**

This tab presents the same statistics as the boxplots tab, but as histograms.

![nuclear_histo.png](https://bitbucket.org/repo/eA585a/images/239289842-nuclear_histo.png)

The histograms can be transformed to a [probability density function](https://en.wikipedia.org/wiki/Probability_density_function) using the 'Show probability density' checkbox.

![nucleus_pdf.png](https://bitbucket.org/repo/eA585a/images/1117801902-nucleus_pdf.png)

Selecting a region in a histogram will create a new population of nuclei containing only those that lie within the selected region:

![select_gate.png](https://bitbucket.org/repo/eA585a/images/3000695635-select_gate.png)

**Wilcoxon stats**

This tab shows the results of pairwise Mann-Whitney U-tests of population medians for each of the nuclear parameters, with Bonferroni correction for multiple testing. P-values significant at the 5% and 1% are highlighted in yellow and green respectively

![nuclear_charts_stats.png](https://bitbucket.org/repo/eA585a/images/795460034-nuclear_charts_stats.png)

**Magnitude**

This shows the pairwise magnitude differences between datasets, to give a feel for the biological significance of any differences detected between samples. If a single dataset is selected, the 'Random sampling' button is active, and opens the [Random sampler](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Random%20sampler).

![nuclear_charts_magnitude.png](https://bitbucket.org/repo/eA585a/images/868965778-nuclear_charts_magnitude.png)

**Overlays**

This shows an overlay of the outlines for all nuclei in the dataset, after rotation to align them by the TOP_VERTICAL and BOTTOM_VERTICAL points (if set) or by the orientation point if not set. The outlines are drawn aligned by their centres of mass by default. These charts take some time to calculate initially, so you need to click the 'Create chart' button for each dataset combination to display:

![overlays_empty.png](https://bitbucket.org/repo/eA585a/images/2972496917-overlays_empty.png)

![overlays_raw.png](https://bitbucket.org/repo/eA585a/images/3703051523-overlays_raw.png)

The checkbox 'Align nuclei to consensus' is available if the consensus nucleus has been refolded. In this case, each nucleus is moved on the x and y axes to best overlap the consensus. 

![overlays_aligned.png](https://bitbucket.org/repo/eA585a/images/3871016520-overlays_aligned.png)

The button 'Compare consensus' only activates when two or more datasets are selected, and they all have a consensus nucleus refolded. The button opens the [consensus comparator](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Consensus%20comparator)

**Scatter**

This allows comparisons between two statistics, via the drop down lists at the top of the tab. The Spearman's rank correlation coefficient for each selected dataset is given in the table to the left. The nuclei can be subdivided using the 'Filter visible' button. Zoom to a region on the chart so only a subset of the nuclei are visible, then click the 'Filter visible' button. A new child dataset will be created containing only the nuclei currently visible on the graph.

![nucleus_scatter.png](https://bitbucket.org/repo/eA585a/images/1517966909-nucleus_scatter.png)