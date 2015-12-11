This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Tab%20panel), and contains its own tabs.

**The Boxplots tab**

![boxplots.png](https://bitbucket.org/repo/eA585a/images/2195947886-boxplots.png)

This tab shows information on nuclear statistics for selected datasets in a series of boxplots. The colour of each series in the boxplot reflects the dataset colour in the [populations panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Populations%20Panel). To change colours, double click the dataset colour squares in the populations panel.

The given statistics are:

*Area* - the two dimensional area of the nucleus

*Perimeter* - the length of the nuclear perimeter

*Max feret* - the maximum caliper diameter across the nucleus

*Min diameter* - the shortest diameter through the centre of mass of the nucleus

*Variabililty* - the sum of squares difference between the nuclear profile and the dataset median profile, normalised to the perimeter length of the nucleus.

*Aspect ratio* - the height divided by width of the nuclear bounding box when the orientation point is directly below the centre of mass (1.11.4) or feret / min diameter (earlier)

*Circularity* - the closeness of the nucleus to a circle, between 0 and 1, where 1 is a perfect circle.

**The Histograms tab**

This tab presents the same statistics as the boxplots tab, but as histograms.

![histograms.png](https://bitbucket.org/repo/eA585a/images/1543977682-histograms.png)

The histograms can be transformed to a [probability density function](https://en.wikipedia.org/wiki/Probability_density_function) using the 'Show probability density' checkbox.

![histograms_dsnsity.png](https://bitbucket.org/repo/eA585a/images/2769623890-histograms_dsnsity.png)

Selecting a region in a histogram will create a new population of nuclei containing only those that lie within the selected region:

![select_gate.png](https://bitbucket.org/repo/eA585a/images/3000695635-select_gate.png)