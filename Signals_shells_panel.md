The shells panel allows new shell analysis to be run, and shows their results. This analysis divides the nucleus into rings, or shells, of equal area. The proportion of signal in each shell is measured.

![shells.png](https://bitbucket.org/repo/eA585a/images/461590161-shells.png)

Once a shell analysis has been run, the proportion of signal within each concentric shell is shown, the overall position of the signal, plus the results of a chi-square test against a random distribution of signal in the nucleus.

The shell results can be show as 'Within signals' or 'Within nuclei'. This shows either only the pixels that are within the detected signal borders, or pixels that are anywhere in the nucleus:

![shell_types.png](https://bitbucket.org/repo/eA585a/images/1857162341-shell_types.png)

A DAPI normalisation is applied to the shell analysis to correct for flattening of the nucleus during slide preparation. This can be turned on or off via the 'DAPI normalise' option.

The 'Show random' checkbox displays the shell pattern expected from a random distribution of signals across the consensus nucleus.

The 'Show nuclei' button displays all the nuclei in the dataset with shells and nuclear signals overlaid. Individual nucleus images can be exported to the dataset analysis folder by double clicking.

![shell_export.png](https://bitbucket.org/repo/eA585a/images/3983405799-shell_export.png)