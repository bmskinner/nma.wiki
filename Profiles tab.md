The profiles tab has four sub-tabs:

* Profile
* FrankenProfile
* Variability
* Modality

**Profile**

If a single dataset is selected in the populations panel, the profile tab displays the profiles for all nuclei in the dataset in light grey, the segmented median profile in the chosen swatch colours, and the interquartile range about the median in dark grey.

If multiple datasets are selected in the populations panel, the profile tab displays the median profile in the chosen dataset colour, and the interquartile range about the median in a lighter shade of the dataset colour.

At the top of the chart are display options:

*Normalised* - when ticked, all profiles are stretched to the same length. When unticked, nucleus profiles are shown at their actual length (the median profile length is set to the median of the lengths of the nuclei in the dataset)

*Left* - if the displayed dataset(s) are not normalised, they are aligned to the left edge of the chart

*Right* - if the displayed dataset(s) are not normalised, they are aligned to the right edge of the chart

*Reference point* - set the chart to begin from the [reference point](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Terminology)

*Orientation point* - set the chart to begin from the [orientation point](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Terminology)

*Show markers* - toggle the display of vertical lines at the orientation and reference points

![profiles_tab.png](https://bitbucket.org/repo/eA585a/images/1927399002-profiles_tab.png)

**FrankenProfile**

The FrankenProfile display has the same format and options as the profile display. What is displays is slightly different. Rather than showing each nucleus' basic profile, each segment detected within the nucleus is stretched or squeezed to match the length of that segment in the median profile.

This has the effect of reducing variation in the median profile due to regional differences in the nuclei, and thus the interquartile ranges shown are tighter than in the regular profiles tab. It's mainly an internal test of the quality of segment fitting.

![profiles_tab_frankenprofile.png](https://bitbucket.org/repo/eA585a/images/977542382-profiles_tab_frankenprofile.png)

**Variability**

The variability plot shows the size of the interquartile range along the median profile, and therefore shows the regions of the profile that are most variable within the dataset. Segments are coloured as in the median profiles. A [dip-test](https://projecteuclid.org/euclid.aos/1176346577) of unimodality is performed for each position along the profile, and positions with a p-value below the selected value are marked with a vertical line. 

![variabililty_tab.png](https://bitbucket.org/repo/eA585a/images/3788421481-variabililty_tab.png)

**Modality**

This plot takes a section through the normalised angle profile at a point selected on the left list, and shows the individual profile angles in that region as dots along the x-axis, and the corresponding probability density function. It also shows the p-value from a dip test on these values. The plot can be used to examine potentially bimodal regions of the profile.

![modality_panel.png](https://bitbucket.org/repo/eA585a/images/1415451768-modality_panel.png)