* 1.0.0 First working version. Used for demo at Kent and first pass analysis
* 1.4.0 Restructured into separate classes. This version sent to Maryam for pig analysis
* 1.4.1 All three plugins added to one jar: Nuclear_Analysis.jar
* 1.5.0 Added a GUI for analysis settings.
* 1.6.0 Major refactor to add defensive copying, index based profiling and sliding window fitting.
* 1.6.1 IQR added to consensus nucleus border. Reanalysis images are individually aligned. Greyscale images converted to RGB. Shell analysis.
* 1.6.2 Added full chi square abillity to shell analysis and fixed Nucleus Detector bug
* 1.7.0 Converted to module style. Segmentation of nuclei, basic cluster reprofiling within analysis session. Given to Kara.
* 1.8.0 Graphical interface added. Given to Peter & Maryam.
* 1.8.1 Numerous bugfixes. Not given out; frozen in favour of 1.9.0
* 1.9.0 Overhaul to allow sperm tail detection and reverse signal detection. UI rearranged. Given to Kate's students Lisa and Beth.
* 1.9.1 Migrated new analysis to progressable. Given to Peter to run in parallel with 1.8.0
* 1.9.2 Fixes numerous bugs and moves display code for future expansion. Given to Peter for Octochrome analysis.
* 1.10.0 Replaced the segment fitter with a more robust version. Graphical improvements.

** 1.10.1** 

* Bug fixes. 

* Improved merging of datasets. 

* Circularity and aspect ratio charts. 

* Fixed aspect of cell chart.

**1.10.2** 

* Added ability to merge segments

* Added multi-dataset view to segment boxplot panel

* Added segment colouring options via 'Set swatch' option in top panel

* Added toggle-able display of border tags in profiles

* Added optional Kuwahara filter in analysis setup

* Added optional chromocentre flattening in analysis setup

* Added preview of nuclei detected with analysis options before committing to full analysis

* Bugfixes to consensus panel rendering in multi-dataset view
