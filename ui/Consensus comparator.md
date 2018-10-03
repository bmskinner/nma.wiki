This is accessed from the Overlays panel in the [Nuclear charts tab](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/ui/Nuclear%20charts%20panel).

It shows comparisons between consensus nuclei of populations. Specifically, it generates a mesh or wireframe for each nucleus with equivalent vertex positions, and shows the length differences in the edges between vertices as a log2 ratio.

**This should help highlight regions of the nucleus that differ most between populations**

A red line means the edge is longer in the drawn nucleus than the nucleus it has been compared to; a blue line means the edge is shorter in the drawn nucleus than the nucleus it has been compared to. The colours fade towards black as the edges approach equal length. The scale of the colour gradient can be set using the 'Log2 ratio max' option, which sets the log2 ratio at which an edge will be fully red or fully blue.

The mesh distance option sets the distance between vertices around the perimeter of the nucleus. Decreasing this number creates a finer mesh.

Since two nuclei are compared being against each other, the comparison is show from the perspective of each.

Below each mesh diagram are two additional charts showing data for all pairwise edge lengths. Pairwise edges means the complete set of edges that join every vertex to every other vertex. This is not displayed in the mesh because it would be too cluttered to make sense. The two lower charts show the distribution of log2 ratios across the pairwise edges, and a chart showing dots at the midpoints of all pairwise edges.

![consensus_comparator.png](https://bitbucket.org/repo/eA585a/images/567834159-consensus_comparator.png)

![consensus_comparator_fine.png](https://bitbucket.org/repo/eA585a/images/3476325862-consensus_comparator_fine.png)

