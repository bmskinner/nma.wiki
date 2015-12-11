This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Tab%20panel), and contains its own tabs:


* **Venn** - compares overlaps in nuclei between datasets
* **Pairwise Venn** - presents the Venn data in a pairwise format, with more detailed breakdown of sharing
* **Wilcoxon** - compares parameters between datasets using Wilcoxon rank-sum tests
* **Kruskal** - compares two dataset angle profiles using a Kruskal-Wallis test


**Venn**

![venn_panel.png](https://bitbucket.org/repo/eA585a/images/3777474367-venn_panel.png)

**Pairwise Venn**

![pairwise_venn_panel.png](https://bitbucket.org/repo/eA585a/images/3931729457-pairwise_venn_panel.png)

**Wilcoxon**

![wilcoxon_panel.png](https://bitbucket.org/repo/eA585a/images/3002287074-wilcoxon_panel.png)

**Kruskal**

This chart will only display when two datasets are selected. The normalised median profiles for each dataset are displayed, plotted against the right-hand y-axis. For each position along the profiles, a [Kruskal-Wallis test](https://en.wikipedia.org/wiki/Kruskal%E2%80%93Wallis_one-way_analysis_of_variance) is performed on the individual nucleus profile angles at that position. The resulting p-values are [Bonferroni-corrected](https://en.wikipedia.org/wiki/Bonferroni_correction), and plotted on the left-hand log-scale y-axis. 

![kruskal_panel.png](https://bitbucket.org/repo/eA585a/images/1848458708-kruskal_panel.png)
