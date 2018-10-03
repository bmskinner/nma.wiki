Released versions are in **bold**. Versions in development are in *italics*

*1.14.0*

* Added: Workflows defined by xml files
* Added: Shell analysis comparison of multiple datasets
* Added: Dockable UI
* Added: FISH signal counts chart and filtering
* Added: Filtering of cells based on shell results
* Altered: Segmentation uses a new method for segment fitting
* Altered: Shell analysis random distributions are calculated from cells, not estimated
* Altered: Workspace file format changed to xml to include metadata
* Fixed: Signal angles calculated correctly

**1.13.8**

* Added: Refold override added to global options
* Added: Dataset names in consensus nucleus SVG exports
* Added: Ability to refold multiple consensus nuclei at once
* Added: Image folder name included as column in dataset stats export
* Added: Workspaces displayed in populations panel
* Added: Coefficient of variability to nuclear stats table
* Added: Ability to change image source folder from Images tab
* Altered: Better detection and alerting of old version numbers
* Altered: Shell analysis random testing is limited to 100,000 pixels
* Altered: Performance improvements with >10000 cells
* Fixed: Random sampling updated to new analysis method
* Fixed: Drag and drop of workspaces works on log panel
* Fixed: Hook length calculation for stubby nuclei
* Fixed: Crescent moon consensus for round nuclei
* Fixed: 'Copy from dataset' analysis setup does not replace folder selection
* Fixed: Merge sources can be highlighted in the cluster tree viewer

**1.13.7**

* Added: Tree selection of signal groups in signal warper
* Added: Colocalisation visualisation in signal warper
* Added: Shells tab can show shells overlaid on nuclei
* Added: Memory and task monitors
* Altered: Images tab can show multiple datasets
* Fixed: Merges of merges now remember all merge sources
* Fixed: Signal visibility toggle now affects shells tab
* Fixed: Wilcoxon tests use pixel or micron as set in global options

**1.13.6**

* Added: Multiple signal groups displayed in signal warper
* Added: Validation of dataset segmentation on dataset load
* Altered: Image probers have grey background to make image boundaries clearer
* Fixed: Bug copying segments to curated collections
* Fixed: Bug calculating segment stats

**1.13.5**

* Altered: **Program requires libraries MorphoLibJ and JFreeSVG** - these are included in the complete install file
* Added: Profile samples added to stats export
* Added: Images tab to show all cells annotated in an analysed image
* Added: Ability to export SVG of consensus nucleus
* Altered: Profile refolder uses median points for non-lobed cells rather than best-fit nucleus .Can be overridden in config file options
* Altered: Image prober does not display irrelevant filters
* Fixed: Bug calculating bounding rectangle of vertical nuclei
* Fixed: Bug converting old dataset versions

**1.13.4**

* Added: Combined analysis setup and image prober
* Added: Consensus nucleus with shells overlaid in shells panel
* Added: Signals>Colocalisation tab to show distances between closest signal pairs between channels
* Added: Ability to export dataset statistics for external analysis (Right click dataset(s)>Export stats)
* Added: Total number of selected cells are shown in dataset table header
* Added: Config file for global options and default analysis parameters
* Added: Program error log file in jar directory
* Altered: Reordered tabs to separate cell versus nucleus data
* Altered: Improved speed of signal warping
* Fixed: Correct export of shell bar chart data
* Fixed: Consensus nucleus refolds correctly

**1.13.3**

* Added: Charts and tables load in background to reduce UI freezing with large datasets.
* Added: Workspaces to allow multiple nmd files to be reopened in one go.
* Added: Ability to choose chart dataset order by Ctrl-clicking in populations panel
* Added: Ability to set missing border tags via the border tag editing panel without using the Ruleset dialog
* Altered: Improved memory efficiency of the program
* Altered: Ruleset dialog displays cumulative effect of rules
* Altered: Shell analysis can be re-run at will.
* Altered: If a consensus nucleus is present, a simulated random shell result is calculated
* Altered: Pairwise Venn table has dataset colours
* Altered: Pig sperm reference point detection ruleset changed to be more robust.
* Altered: Segments cannot be split or merged for child datasets; changes must be made to the root dataset
* Fixed: New cluster group numbering corrected

**1.13.2**

* Added: Ruleset dialog to visualise rules used to identify points in a profile, change existing rules, and create new rules
* Added: Ability to create custom BorderTags via the Ruleset dialog
* Added: Violin plots to optionally replace boxplots (toggle via main options)
* Added: Ability to cluster based on profiles of all types, not just angle profiles
* Added: Ability to cluster based on nucleus mesh face sizes
* Added: Program warns on exit if datasets have changed since last save
* Added: Dialog for cell complete resegmentation
* Added: Loading bars to ImageProber windows
* Altered: Cluster groups show in populations tree
* Altered: Clustering options are greyed out when false or N/A in clusters tab
* Altered: Hidden the control panel in  cluster tree viewer
* Altered: Replaced cell curation interface to allow looking over of the entire dataset
* Altered: Drag-and-drop to open nmd files works across entire interface
* Altered: Drag-and-drop of folders will begin a new analysis
* Fixed: Variability not displaying in scatter plots
* Fixed: Merged datasets with the same cells from different analyses not displaying in tree viewer
* Fixed: Signal warper hanging when comparison meshes cannot be created

**1.13.1**

* Added: Ability to open nmd file by drag-and-drop onto populations panel
* Added: Mean and standard error of the mean to nucleus stats table
* Altered: Cell component selection is maintained when cells changed in the cell detail tab
* Altered: 'Change scale' and 'Show source image' actions moved from cell info table into buttons
* Altered: Redundant options removed from populations popup menu
* Altered: Measurement scale (pixels or microns) moved to a global option in the top panel, rather than per chart
* Fixed: Bounding rectangles not recached on top and bottom vertical point change
* Fixed: Signal warper cell counter now counts properly
* Fixed: Consensus nucleus scale is now updated with individual cells

**1.13.0**

* Added: Ability to copy analysis options from an open dataset when running a new analysis
* Added: Ability to change border tags in the population via Editing>Border tags tab
* Added: Border tags can be set on individual cells via the Editing>Cells tab
* Added: Rulesets for identifying features in a profile 
* Added: Nucleus mesh has faces as well as edges
* Added: Nucleus mesh comparisons to consensus in Cells tab
* Added: Warp image to match consensus in cells tab
* Added: Warp nuclear signal images onto a consensus nucleus in Signals overview tab
* Added: Scatter plots for Nucleus Statistics and Signal Statistics
* Added: Option to reverse nucleus profiles via Editing>Cells>Segments tab
* Altered: Angle profiles are calculated with a window size proportional to perimeter, not fixed
* Altered: Vertical nucleus and head/hook calculations occur on dataset load, rather than first chart caching
* Altered: Signal groups are identified by a unique id
* Altered: Cells tab has sub-tabs to allow better view of profiles and tables
* Altered: Log panel wraps lines to fit horizontal space
* Altered: 'Average stats' tab moved to Nucleus stats tab from Analysis info
* Altered: Segments editing tab has range chart and detailed point-by-point chart
* Altered: Logging levels include FINER
* Altered: Images are no longer exported by default
* Altered: Scales are in pixels/micron, not microns/pixel by default
* Altered: FISH remapping nucleus highlights changed to solid fills
* Fixed: Signal angle boxplots not taking an accurate median when signals cross 359-0 angle boundary
* Fixed: ImageProber full scale images had non-functional Yes and No buttons - buttons removed
* Fixed: ImageProber shows signal channels when appropriate
* Fixed: Profile charts now have auto-range on y-axis for profile types that are not angles
* Fixed: Histogram bin size selection does not produce empty bins in integer-stepped datasets
* Fixed: Bug calculating hook lengths and body widths in rodent sperm


**1.12.1**

* Added: Overlay of vertically oriented nucleus outlines aligned by centre of mass in 'Nuclear charts':'Overlays' tab
* Added: Segment start positions annotated against consensus nuclei in 'Segments':'Start positions' tab
* Added: Comparison of consensus nucleus meshes
* Added: Splash screen to cover long loading times
* Fixed: Morpological closing occasionally failed to close single pixel gaps
* Fixed: Orientation point not assigned to a segment boundary if median profiles have no obvious features
* Fixed: Program does not warn if Java version is incorrect
* Fixed: Analysis options not displaying for merged datasets when equal

**1.12.0**

* Altered: **Program requires Java version >=1.8**
* Altered: Moved Mann-Whitney nuclear tests to the Nuclear boxplots panel from Inter-dataset comparisons tab
* Altered: Speed improvements in single-threaded segmentation
* Altered: Analysis setup options no longer has refold modes - fast is set as default
* Added: Program can use multiple threads for nucleus detection and segmentation
* Added: segment length Mann-Whitney U-tests in Segments panel
* Added: Use segment lengths as clustering or tree-building parameters
* Added: Highlighting of identical analysis setup options across datasets in Nucleus detection tab
* Added: Pairwise magnitude tab in Nucleus charts tab and segments tab
* Added: random sampling of populations to assess significance of sub-population magnitude differences
* Added: data export from charts via right-click menu
* Added: analysis setup option to keep 'failed' nuclei as a separate round cell population
* Added: Testing of angle profile window size changes to a dataset
* Added: all profile types are represented in the profiles and cells tabs
* Added: Ability to perform Kruskal-Wallis tests on franken-normalised median profiles.
* Added: Ability to generate child datasets based on an imported list of cells
* Fixed: FISH remapping panel header and cancel button text was showing default ImageProber heading text
* Fixed: Hook and hump assignment was occasionally incorrect for new analyses of rodent sperm
* Fixed: Background images in cells tab render above the segmented outline
* Fixed: Segmentation problems with large nuclei
* Fixed: Populations panel folders expand when panel updates
* Fixed: Copy button missing from consensus nucleus chart right click menu

**1.11.6**

* Added: Export the cells in a dataset to allow clusters and curated groups to be imported in future versions

**1.11.5**

* Altered: clustering options dialog reordered for clarity; better customisation of clustering variables
* Altered: Comparisons between datasets (Venn, Wilcoxon, Kruskal) have been moved to a single tab, called 'Inter-dataset comparisons'
* Altered: The Venn and pairwise Venn tables have been split to separate tabs
* Altered: Tabs that allow modification of data have been placed in a new tab called 'Editing'. These are 'Cells' and 'Segmentation'
* Altered: Program options are combined into one window
* Added: Kruskal-Wallis comparison of dataset profiles
* Added: Manual cell curator, to remove poorly detected nuclei
* Added: Annotated source image display from Cells tab
* Added: Draggable segment boundary markers to the nucleus profile in the Cells tab, and the median profile in the 'Segmentation' tab
* Added: Cluster group creation for manual clusters
* Added: nucleus tree individual cluster or cluster group highlighting via dropdown menu
* Added: nucleus tree builder without clustering
* Added: tables can be exported to tab-separated text file via right-click menu
* Added: new nucleus statistics - [all] angle between reference and orientation point, [mouse sperm] hook length, body width
* Added: dataset boolean operations
* Added: segment splitting
* Added: Alignment of mouse sperm by the flat region below the hook, and rotation option in the Cells tab
* Added: Ability to update signal source file paths from Signals overview tab
* Fixed: image paths not recognised when datasets are moved between computers
* Fixed: log file not being written after initial profiling
* Fixed: Mouse sperm hook and hump sides mis-assigned causing signal angles to calculate incorrectly


**1.11.4**

* Altered aspect ratio nuclear stat; uses bounding box height / width, replaces feret / min diameter
* Altered Image Prober to display greyscale images
* Added confidence intervals about the mean to nuclear statistics tab
* Added scaling factors for 'full scale' images in title bar in Image Prober
* Added multi-dataset stats table in segments tab
* Added histograms and density plots in segments tab
* Added border tag update when segment boundaries changed in individual nuclei
* Added newick tree viewer for hierarchical clusters
* Added manual clustering based on hierarchical tree
* Added clustering by similarity matrix, as alternative to area, circularity, aspect
* Fixed MacOS resource fork files analysed as images in Windows
* Fixed bug in pig segmentation (reference point not at tail)
* Fixed histogram display bug
* Fixed bug displaying null data when errors occur in segments tab

**1.11.3**

* Added bounding box measures to nuclear statistics
* Added pairwise table to Venn tab
* Added option to re-refold consensus nuclei
* Added cross-profile dip-test p-value chart to modality panel
* Added confirm dialog to collection filtering using histograms
* Fixed bug in swatch selection
* Fixed bug in cell duplication across clusters
* Fixed bug in cluster group numbering

**1.11.2**

* Added image prober for nuclear signal detection
* Added new logging system 
* Added caching of some charts to improve speed with large datasets
* Fixed bug in colouring of histogram datasets
* Fixed bug in duplicate checking of new dataset names
* Fixed bug in consensus refolding
* Fixed bug in deleting clusters

**1.11.1**

* Added images showing the process of nucleus detection to the image prober
* Fixed bug in chromocentre flattening
* Fixed bug in morphological closing

**1.11.0**

* Added ability to merge and unmerge segments
* Reworked segments display panel for better display of multiple datasets
* Added micron/pixel display option to charts based on scale set for each cell
* Added unimodality testing via Hartigan's Dip Test on profile values to the 'Variability'  profile panel
* Added 'Modality' panel to Profiles panel to display the range of values in the profile at each point
* Added unimodality testing for nuclear statistics to 'Analysis info' tab
* Added unimodality testing for segment lengths to 'Segments' stats table
* Added probability density function to histograms for mode estimation
* Added manual population filtering from the histograms panel
* Split clusters and merges to separate tabs for future expansion
* Allowed multiple clusterings for a dataset; results are stored as cluster groups
* Revised the clustering setup options interface for clarity and future expansion
* Added external required plugin check on launch
* Fixed bugs in segmentation assignment

**1.10.2** 

* Added ability to merge segments
* Added multi-dataset view to segment boxplot panel
* Added segment colouring options via 'Set swatch' option in top panel
* Added toggle-able display of border tags in profiles
* Added optional Kuwahara filter in analysis setup
* Added optional chromocentre flattening in analysis setup
* Added preview of nuclei detected with analysis options before committing to full analysis
* Bugfixes to consensus panel rendering in multi-dataset view

** 1.10.1** 

* Bug fixes. 
* Improved merging of datasets. 
* Added circularity and aspect ratio charts. 
* Fixed aspect of cell chart.

** 1.10.0 **

* Replaced the segment fitter with a more robust version.
* Improvements to the charting.
* Added ability to read 16 bit greyscale images

** Older **

* 1.9.2 Fixes numerous bugs and moves display code for future expansion.
* 1.9.1 Migrated new analysis to progressable.
* 1.9.0 Overhaul to allow sperm tail detection and reverse signal detection. UI rearranged.
* 1.8.1 Numerous bugfixes. Not given out; frozen in favour of 1.9.0
* 1.8.0 Graphical interface added
* 1.7.0 Converted to module style. Segmentation of nuclei, basic cluster reprofiling within analysis session.
* 1.6.2 Added full chi square abillity to shell analysis and fixed Nucleus Detector bug
* 1.6.1 IQR added to consensus nucleus border. Reanalysis images are individually aligned. Greyscale images converted to RGB. Shell analysis.
* 1.6.0 Major refactor to add index based profiling and sliding window fitting.
* 1.5.0 Added a GUI for analysis settings.
* 1.4.1 All three plugins added to one jar: Nuclear_Analysis.jar
* 1.4.0 Restructured into separate classes. This version sent to Kent for pig analysis
* 1.3.0 Internal only
* 1.2.0 Internal only
* 1.1.0 Internal only
* 1.0.0 First working version. Used for demo at Kent and first pass analysis