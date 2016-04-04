This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Tab%20panel), and contains four tabs:

* Boxplots
* Histograms
* Stats
* Magnitude
* Overlays

**The Boxplots tab**

![nuclear_charts_boxplots.png](https://bitbucket.org/repo/eA585a/images/254487425-nuclear_charts_boxplots.png)

This tab shows information on nuclear statistics for selected datasets in a series of boxplots. The colour of each series in the boxplot reflects the dataset colour in the [populations panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Populations%20Panel). To change colours, double click the dataset colour squares in the populations panel.

The given statistics are:

*Area* - the two dimensional area of the nucleus

*Perimeter* - the length of the nuclear perimeter

*Max feret* - the maximum caliper diameter across the nucleus

*Min diameter* - the shortest diameter through the centre of mass of the nucleus

*Variabililty* - the sum of squares difference between the nuclear profile and the dataset median profile, normalised to the perimeter length of the nucleus.

*Aspect ratio* - the height divided by width of the nuclear bounding box when the orientation point is directly below the centre of mass (1.11.4) or feret / min diameter (earlier)

*Circularity* - the closeness of the nucleus to a circle, between 0 and 1, where 1 is a perfect circle.

*Bounding width* - the width of the bounding rectangle of the nucleus, after rotation to vertical

*Bounding height* - the height of the bounding rectangle of the nucleus, after rotation to vertical

*Angle between reference points* - the angle between the reference point, the centre of mass, and the orientation point

*Length of hook* [rodent sperm only] - the distance from the vertical alignment region to the x-edge of the bounding rectangle on the hook side (see image below)

*Width of body* [rodent sperm only] - the distance from the vertical region defined by the [top and bottom vertical points](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Terminology) to the x-edge of the bounding rectangle on the hump side (see image below)

![hook_length_body_width.png](https://bitbucket.org/repo/eA585a/images/1504747630-hook_length_body_width.png)


**The Histograms tab**

This tab presents the same statistics as the boxplots tab, but as histograms.

![nuclear_charts_histo.png](https://bitbucket.org/repo/eA585a/images/1169372671-nuclear_charts_histo.png)

The histograms can be transformed to a [probability density function](https://en.wikipedia.org/wiki/Probability_density_function) using the 'Show probability density' checkbox.

![histograms_dsnsity.png](https://bitbucket.org/repo/eA585a/images/2769623890-histograms_dsnsity.png)

Selecting a region in a histogram will create a new population of nuclei containing only those that lie within the selected region:

![select_gate.png](https://bitbucket.org/repo/eA585a/images/3000695635-select_gate.png)

**The Stats tab**

This tab shows the results of pairwise Mann-Whitney U-tests of population medians for each of the nuclear parameters, with Bonferroni correction for multiple testing. P-values significant at the 5% and 1% are highlighted in yellow and green respectively

![nuclear_charts_stats.png](https://bitbucket.org/repo/eA585a/images/795460034-nuclear_charts_stats.png)

**The Magnitude tab**

This shows the pairwise magnitude differences between datasets, to give a feel for the biological significance of any differences detected between samples. If a single dataset is selected, the 'Random sampling' button is active, and opens the [Random sampler](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Random%20sampler).

![nuclear_charts_magnitude.png](https://bitbucket.org/repo/eA585a/images/868965778-nuclear_charts_magnitude.png)

**The Overlays tab**

This shows an overlay of the outlines for all nuclei in the dataset, after rotation to align them by the TOP_VERTICAL and BOTTOM_VERTICAL points (if set) or by the orientation point if not set. The outlines are drawn aligned by their centres of mass by default. These charts take some time to calculate initially, so you need to click the 'Create chart' button for each dataset combination to display:

![overlays_empty.png](https://bitbucket.org/repo/eA585a/images/2972496917-overlays_empty.png)

![overlays_raw.png](https://bitbucket.org/repo/eA585a/images/3703051523-overlays_raw.png)

The checkbox 'Align nuclei to consensus' is available if the consensus nucleus has been refolded. In this case, each nucleus is moved on the x and y axes to best overlap the consensus. 

![overlays_aligned.png](https://bitbucket.org/repo/eA585a/images/3871016520-overlays_aligned.png)

The button 'Compare consensus' only activates when two or more datasets are selected, and they all have a consensus nucleus refolded. The button opens the [consensus compararator](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Consensus%20comparator)

