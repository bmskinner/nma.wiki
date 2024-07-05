## What we measure in nuclei {#measurements}

In addition to the shape profiles, these values are automatically calculated for nuclei and displayed in the Nuclear charts tab.

Measurement | Dimension | Formula | Description
----------|------|------|------------
Area | Area | | the two dimensional area of the nucleus
Perimeter | Length | | the length of the nuclear perimeter
Max feret | Length | | the maximum caliper diameter across the nucleus
Min diameter | Length | | the shortest diameter through the centre of mass of the nucleus
Difference from median | Angle | | the square root of the sum-of-squares difference at each index between between the nuclear profile and the dataset median profile, normalised to the length of the median profile. See below for a more detailed explanation.
Ellipticity | None | `H/W` | the height divided by width of the nuclear bounding box in the vertically oriented nucleus
Aspect ratio | None | `W/H` | the inverse of ellipticity
Elongation | None | (`H-W`)/(`H+W`) | the bounding height minus the bounding width, divided by the bounding height plus the bounding width
Regularity | None | (`pi*H*W`)/(`4*area`) | A measure of how regular the shape is; does it have rotational symmetry
Circularity | None | ```(4*pi*area)/(perimeter^2)``` | the closeness of the nucleus to a circle, between 0 and 1, where 1 is a perfect circle.
Bounding width | Length | | the width of the bounding rectangle of the nucleus, after rotation to vertical
Bounding height | Length | | the height of the bounding rectangle of the nucleus, after rotation to vertical
Length of hook [rodent sperm only] | Length | | the distance from the vertical region defined by the top and bottom vertical points to the lower x-edge of the bounding rectangle of the vertically oriented nucleus
Width of body [rodent sperm only] | Length | | the distance from the vertical region defined by the top and bottom vertical points to the upper x-edge of the bounding rectangle of the vertically oriented nucleus

![Parameters.png](https://bitbucket.org/repo/eA585a/images/563367209-Parameters.png)

### Difference from median

The difference from median is a measure of how variable the shapes of the nuclei in a dataset are.

All of the nuclei have slightly different profile lengths (some may have *e.g.* 300 angle measurements, some may have 310); this is because they are different sizes, so their perimeters are longer or shorter, and the angle profile is generated from measurements around the perimeter. This also depends on the magnification and camera pixel density on the microscope.
When generating the median profile, we interpolate (normalise) the individual cell profiles to a consistent length. In the normalised profile charts shown in the Profiles tab, this is 1000.
The median angle profile for a dataset is calculated as the median of the real cell angles at each position.

For each cell, we can now calculate the difference between the median profile and the cell profile at any position. If we do this along the entire profile, we can calculate the root-mean-square difference between the nucleus profile and the median profile. (square the differences so that nucleus values greater than the median or less than the median do not cancel out; take the mean of these because we care about the average difference across the whole nucleus; square root that mean to reverse the squaring step earlier). This gives us the difference to median value for a single nucleus.

One thing to note - since this is calculated against the median profile of a dataset, the measurement is relative, not absolute. If you filter the dataset to remove all the outlier nuclei, the median profile of that filtered dataset would change slightly, and so the differences to median in that filtered dataset would also change. This means that if you have distinct populations of shapes in a dataset, and you then cluster the nuclei into these groups, the difference from median can be used to assess how consistent or variable each group is.