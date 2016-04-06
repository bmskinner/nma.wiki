This is a tab in the [Tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Tab%20panel)

It displays information on individual cells within a dataset. On the left is a list of all cells within the population. Double click a cell to remove it from the dataset. 

The image channels with detected features (nucleus, FISH signals) are shown as a greyscale overlay. Switch between the channels using the box on the lower left, under the cell list.

The stats table can be interacted with:

* Image: double click the 'Image' line to see the original source image with the nucleus outline drawn over it
* Scale: double click the 'Scale (um/pixel)' line, and enter the new scale.
* Tip and tail positions: double click the 'Tip' and 'Tail' lines to enter a new tip or tail index

The cell features are shown in the outline chart to the right. Nuclei, signals and tails are displayed here. The source image is shown in greyscale.

The orientation of the nuclei can be toggled between actual (the same orientation as in the original image), and vertical (aligned with either the orientation point at the bottom, or aligned on the top and bottom vertical points if present). If looking at mouse sperm, the side of the nucleus identified as the hook can be higlighted.

![cells_tab.png](https://bitbucket.org/repo/eA585a/images/457252130-cells_tab.png)


![cell_panel_nucleus_views.png](https://bitbucket.org/repo/eA585a/images/925560493-cell_panel_nucleus_views.png)

**Updating segments**

After segmentation, the calculated border index positions and segments can be updated on a per-cell basis if needed. [Border tags](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Terminology) are drawn on the cell profile chart: [orientation points](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Terminology) are blue, and [reference points](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Terminology) are yellow. Other points are black. Lines are also drawn on the cell outline, from the nuclear centre of mass to the tagged border point. To update a segment start position, drag the corresponding vertical line on the cell angle profile chart to a new position.
