The signals tab contains information on FISH signals in the selected dataset, and has further sub-tabs:

## Sub-tabs

* Overview
* Detection settings
* Signal counts
* Violin plots
* Scatter
* [**Shells**](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/ui/Signals_shells_panel)
* Colocalisation


## Overview

This shows a table with average information about each signal group that has been detected, and a chart with the outline of the consensus nucleus (if refolded) and approximate positions of each signal.

The signals from each nucleus are drawn as a dot at the centre of mass of each signal. Tick the 'Show signal radii' option to draw a translucent circle on each signal with an equal area to the measured signal. Hover the mouse over a signal to show the nucleus image from which it was detected.

A more accurate mapping of signals onto the consensus can be achieved using the ['Warp signals'](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/methods/Signal%20warping) button. This button will only be enabled if dataset(s) valid for warping are selected.

Signal groups within a dataset can be merged together using the 'Merge signal groups' button. Merged signal groups do not affect the original signal groups - they duplicate the original signals and add them to a new group.

![signals_overview.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Nuclear_signals_1_overview.png)

## Detection settings

This shows the settings that were used to detect each signal group in the dataset. Double click the signal group colour to change the colour.

![signals_settings.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Nuclear_signals_2_detection_settings.png)

## Signal counts

Displays the number of signals detected per nucleus. Datasets can be filtered to select nuclei with a given number of signals using the 'Filter' button.

![signals_settings.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Nuclear_signals_3_signal_counts.png)

## Violin plots

This shows boxplots for each of the [signal statistics](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Signal%20statistics) measured.

![signals_boxplots.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Nuclear_signals_4_violin_plots.png)

## Scatter

This allows scatter plot comparisons between signal statistics, with Spearman's rank correlation coefficients shown at the left. As with all scatter panels, the datasets can be filtered on visible values using the 'Filter visible' button.

![signals_scatter.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Nuclear_signals_5_scatter.png)

## Shells

Display and run shell analysis. See [here](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/ui/Signals_shells_panel)

![signals_scatter.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Nuclear_signals_6_shells.png)

## Colocalisation

This shows the distances between closest signal pairs. For each signal group within a dataset, signal pairs are calculated using the following method:

1) Signals within a nucleus are identified

2) The distances between all signals of different groups is calculated as the distance between the centres of mass.

3) The pair with the shortest distance is recorded and removed.

4) The process repeats with the remaining signals

5) Any remaining unpaired signals are ignored and the paired distances are reported.

![colocalisation_method.png](https://bitbucket.org/repo/eA585a/images/1612713153-colocalisation_method.png)

![signal_colocalisation.png](https://bitbucket.org/repo/eA585a/images/1818973338-signal_colocalisation.png)