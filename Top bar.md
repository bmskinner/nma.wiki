# The top button row #

![header.png](https://bitbucket.org/repo/eA585a/images/2102137550-header.png)

The top row of buttons contains:

Button | Action
-------|--------
New analysis | [Create a new morphology analysis](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Creating%20a%20new%20analysis)
Load dataset | [Load a saved .nmd dataset](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Opening%20a%20saved%20dataset)
Save all | Save all the open datasets
Save workspace | Save a group of datasets as a [workspace ](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Workspaces)for reopening together later
Options | Choose display and logging options
Pixels / Microns | Choose the units for charts and tables. This requires a scale to be set for cells.

There are also two monitors on the right. The first shows the queue of tasks waiting to be performed (e.g. drawing charts). The second shows the amount of memory being used by the program. Free memory is green. Memory reserved by the Java Virtual Machine is orange, and memory actually in use is red. The percentage of memory actually in use is written.


## Program options ##

![options.png](https://bitbucket.org/repo/eA585a/images/3344295567-options.png)

The following options are available:



Option | Description | From version
------------- | ------------- | -------------
Logging level | set the logging of information to the log panel to be more or less detailed (INFO, the default, has least detail, FINEST has most detail. If (when) something goes wrong, Ben may ask you for the ERROR output)  | 1.12.0
Colour swatch | set the colour palette to use for colouring datasets and drawing segments in profiles. These swatches are:  | 1.12.0
|      1. Regular - a set of eight colours  | 
|      2. No colour - all segments are black  |
|      3. Accessible - a set of colours chosen to be distinguishable in three major types of color blindness, Deutranopia, Protanopia and Tritanopia  |
Violin plots | use [violin plots](https://en.wikipedia.org/wiki/Violin_plot) with a probability density function combined with a box and whisker plot. Untick to use regular boxplots.  | 1.13.2
Fill consensus | fill consensus nuclei with a semi-transparent version of the dataset colour, rather than just showing an outline  | 1.13.3
[Antialiasing](https://en.wikipedia.org/wiki/Spatial_anti-aliasing) | this smooths the display of charts to remove jagged edges (note this does not change the data the charts are showing). It takes more resources, so can slow the program when analysing large datasets. It is off by default.  | 1.13.3
Convert datasets | attempt to update older datasets to the latest format when opening  | 1.13.3