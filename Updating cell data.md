After segmentation, the calculated border index positions and segments can be updated on a per-cell basis if needed. This is accomplished through the Cells panel. [Border tags](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Terminology) are drawn on the cell profile chart: [orientation points](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Terminology) are blue, and [reference points](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Terminology) are yellow. Other points are black. Lines are also drawn on the cell outline, from the nuclear centre of mass to the tagged border point.

In the cell below, the segmentation has misaligned the purple segment Seg_3 and the tail position.

![update_needed.png](https://bitbucket.org/repo/eA585a/images/4245452992-update_needed.png)

The tail position is updated by double clicking the 'tail' entry in the cell info table (circled 1 in the image above). A dialog asks for the new index position:

![choosing.png](https://bitbucket.org/repo/eA585a/images/2154538352-choosing.png)

After clicking ok, the border point has been updated to the new index position:

![chosen.png](https://bitbucket.org/repo/eA585a/images/350255326-chosen.png)

In the same way, segment endpoints are updated by double clicking the appropriate endpoint in the segment table (circled 2 in the top image). Note: segments are linked, so updating the end index of one segment will automatically update the start index of the next segment.

