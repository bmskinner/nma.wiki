## Angle profiling

The method for morphological analysis, described in [our paper](https://academic.oup.com/biolreprod/advance-article/doi/10.1093/biolre/ioz013/5315749)), allows us to automatically identify nuclei in microscopy images, and then find key landmarks for orientation and measurement. This is performed by generating an _angle profile_, that describes the shape of the nucleus by measuring internal angles around its perimeter:

![img/gifs/Angle_profiling.gif](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/gifs/Angle_profiling.gif)

No matter the orientation of the nucleus in the image, we can see features such as the hook and the tail attachment point show up show up in the profile:

![img/Profiles.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Profiles.png)

Local minima and maxima define corners in the nuclear outline, and allow the key landmarks of interest to be found no matter the orientation of the nucleus. These profiles can then be aligned against each other. Here, we have angle profiles from ~400 mosue sperm nuclei aligned against each other, shown in grey, with the median of these values in the black line.

![Nuclear-Morphology-Analysis-User-Guide_files/figure-html/unnamed-chunk-3-1.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Normalised_profiles.png)

The median profile lets us get a good idea of the overall shape of the nuclei in a sample. We also get some idea of the variation in a population of sperm. If most nucleus profiles are very similar, there is little variation in shapes. If most nucleus profiles are very different to each other, there is a lot of variation in shapes. This can be visualised more easily by drawing the interquartile range of the angles, instead of every profile:

![Nuclear-Morphology-Analysis-User-Guide_files/figure-html/unnamed-chunk-4-1.png](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/img/Median_profile.png)