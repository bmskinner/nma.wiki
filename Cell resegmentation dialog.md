This dialog window is opened from the cell segment editing panel in the [Cells tab](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Cells%20panel).

![Resegment.png](https://bitbucket.org/repo/eA585a/images/366021672-Resegment.png)

It shows the nucleus of the selected cell and the corresponding angle profile. The crosshairs on the nucleus image follow the position of the mouse when the mouse is over the profile.

The following buttons are available:

* Reassign RP - change the reference point (the zero index of the profile). After clicking this button, click a position in the profile to be the new reference point. The chart will update.

* Resegment - redraw the segment boundaries. After clicking this button, the segments will be removed from the profile. Click to set the endpoint of each segment in turn. The table showing the segments will update from 'Not set' to 'OK' as each segment is set. The final segment is automatically created once the penultimate segment has been set. See the image below.

* Flip profile - reverse the profile orientation

* Undo - reset the nucleus to its state when the dialog was opened.

None of the changes you make take effect until the dialog is closed. When closing the dialog, you are asked if you want to save or discard any changes made.

![Reseg in progress.png](https://bitbucket.org/repo/eA585a/images/3660245714-Reseg%20in%20progress.png)

