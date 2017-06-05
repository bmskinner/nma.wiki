The signals tab contains information on FISH signals in the selected dataset, and has further sub-tabs:

* Overview
* Boxplots
* Histograms
* Shells
* Detection settings
* Scatter
* Colocalisation


**Overview**

This shows a table with average information about each signal group that has been detected, and a chart with the outline of the consensus nucleus (if refolded) and approximate positions of each signal.

The signals from each nucleus are drawn as a translucent circle at the measured distance and bearing, with an equal area to the measured signal. Each signal centre of mass is marked by a darker dot.

A more accurate but more time-consuming mapping of signals onto the consensus can be achieved using the ['Warp signals'](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Signal%20warping) button.

![signals_overview.png](https://bitbucket.org/repo/eA585a/images/1866775461-signals_overview.png)

**Boxplots**

This shows boxplots for each of the [signal statistics](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Signal%20statistics) measured.

![signals_boxplots.png](https://bitbucket.org/repo/eA585a/images/1754262963-signals_boxplots.png)

**Histograms**

This shows the signal statistics as histograms or probability density functions.

![signals_histograms.png](https://bitbucket.org/repo/eA585a/images/2718219288-signals_histograms.png)

**Shells**

Once a shell analysis has been run, the proportion of signal within each concentric shell is shown, plus the results of a chi-square test against a random distribution of signal in the nucleus.

The shell results can be show as 'Within signals' or 'Within nuclei'. This shows either only the pixels that are within the detected signal borders, or pixels that are anywhere in the nucleus:

![shell_types.png](https://bitbucket.org/repo/eA585a/images/1857162341-shell_types.png)

A DAPI normalisation is applied to the shell analysis to correct for flattening of the nucleus during slide preparation. This can be turned on or off via the 'DAPI normalise' option.

![signals_shells.png](https://bitbucket.org/repo/eA585a/images/3436530571-signals_shells.png)

**Detection settings**

This shows the settings that were used to detect each signal group in the dataset. Double click the signal group colour to change the colour.

![signals_settings.png](https://bitbucket.org/repo/eA585a/images/3748775778-signals_settings.png)

**Scatter**

This allows scatter plot comparisons between signal statistics, with Spearman's rank correlation coefficients shown at the left.

![signals_scatter.png](https://bitbucket.org/repo/eA585a/images/4133756532-signals_scatter.png)

**Colocalisation**

This shows the distances between closest signal pairs. For each signal group within a dataset, signal pairs are calculated using the following method:

1) Signals within a nucleus are identified

2) The distances between all signals of different groups is calculated as the distance between the centres of mass.

3) The pair with the shortest distance is recorded and removed.

4) The process repeats with the remaining signals

5) Any remaining unpaired signals are ignored and the paired distances are reported.

![colocalisation_method.png](https://bitbucket.org/repo/eA585a/images/1612713153-colocalisation_method.png)

![signal_colocalisation.png](https://bitbucket.org/repo/eA585a/images/1818973338-signal_colocalisation.png)