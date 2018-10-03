This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/ui/Tab%20panel)

It displays information on individual cells within a dataset. On the left is a list of all cells within the population. 

The image channels with detected features (nucleus, FISH signals) are shown as a greyscale overlay. Switch between the channels using the box on the lower left, under the cell list.

The information available for each cell is separated into tabs:

**Info**

This has basic statistics and information about the cell selected, and nuclear signals it contains.

![cells_info.png](https://bitbucket.org/repo/eA585a/images/3687101765-cells_info.png)


* click the 'Image' button to see the original source image with the nucleus outline drawn over it
* click the 'Change scale' button to alter the microscope scale.

**Segments**

This allows segment boundaries to be adjusted on a per-nucleus basis. Drag the sliders at segment start positions to a new location. The 'Resegment' button allows the cell to be completely resegmented and the reference point changed using the [Cell resegmentation dialog](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/ui/Cell%20resegmentation%20dialog).

![Cell_segments_panel.png](https://bitbucket.org/repo/eA585a/images/2040331157-Cell_segments_panel.png)

**Tags**

This allows border tags to be adjusted on a per-nucleus basis. Click a point and select the new border tag to apply.

![cells_tags.png](https://bitbucket.org/repo/eA585a/images/3020981291-cells_tags.png)

**Outline**

This shows cell features. Nuclei, signals and tails are displayed here. The source image is shown in greyscale.

The orientation of the nuclei can be toggled between actual (the same orientation as in the original image), and vertical (aligned with either the orientation point at the bottom, or aligned on the top and bottom vertical points if present).

Here is the outline displaying the image with the nucleus:

![cells_outline.png](https://bitbucket.org/repo/eA585a/images/1165518492-cells_outline.png)

And here a FISH signal is selected:

![cells_outline_signal.png](https://bitbucket.org/repo/eA585a/images/3088301482-cells_outline_signal.png)

The nucleus can be compared to the dataset consensus nucleus (if available) using the 'Compare to consensus' checkbox. A mesh will be displayed showing the size differences for each face. Redder faces are larger in the nucleus than in the consensus; bluer faces are smaller in the nucleus than in the consensus.

![cells_outline_compare.png](https://bitbucket.org/repo/eA585a/images/3328326789-cells_outline_compare.png)

The greyscale image of the nucleus can be warped to fit the consensus nucleus (if available) using the 'Warp to consensus' checkbox. This will redraw each pixel in the greyscale image at it's equivalent position in the consensus nucleus.

![cells_outline_warp.png](https://bitbucket.org/repo/eA585a/images/911216379-cells_outline_warp.png)







