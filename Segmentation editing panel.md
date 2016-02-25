This is a tab in the [Editing tab panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Editing%20tab). It allows segment boundaries to be moved, and segments to be merged or split in the population.

The vertical lines at segment boundaries can be dragged to a new position. The segment will be immediately updated in the median profile, but you will be asked before the segmentation pattern is copied over to each nucleus. This allows multiple edits to the median to be carried out without re-segmenting the entire dataset each time.

The buttons at the top of the panel allow segment boundaries to be created or hidden:

* *Hide segment boundary* - merge two segments, and renumber the subsequent segments appropriately. Boundaries cannot be hidden if they lie on core border tags (orientation and reference point)

* *Unhide segment boundary* - select from a list of segments which have hidden boundaries within them, and restore the original segmentation

* *Split segment* - Choose a segment to divide into two segments. The new boundary will be placed at the middle of the old segment, and can then be updated by dragging the boundary marker.

* *Window sizes* - Open the [angle window size explorer](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Angle%20window%20size%20explorer)

* *Set window size* - Change the angle profile window size for the population

![segment_editing_panel.png](https://bitbucket.org/repo/eA585a/images/1133570482-segment_editing_panel.png)