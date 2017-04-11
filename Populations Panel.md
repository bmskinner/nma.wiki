The populations panel holds the list of datasets currently loaded, and allows sub-analyses to be run on them.
The width of the populations panel can be adjusted using the slider between the log panel and the populations panel.

![populations_panel.png](https://bitbucket.org/repo/eA585a/images/2366104558-populations_panel.png)

It lists the name of the dataset, the number of cells it contains, and the colour the dataset is represented by in multi-dataset displays. The header of the table shows the total selected number of datasets and cells.

Two types of dataset can be represented: root datasets and child datasets. A root dataset is the top-level dataset in the tree; it is not a child of any other dataset. Child datasets have a parent dataset; either a root dataset, or another child dataset.

![root_and_child.png](https://bitbucket.org/repo/eA585a/images/3570275142-root_and_child.png)

The name of the dataset can be changed by double clicking the 'name' cell. If a proposed name exists in the panel already, the software will prompt you to choose a different name.

![rename_collection.png](https://bitbucket.org/repo/eA585a/images/2617437421-rename_collection.png)

The colour of the dataset for multi-dataset displays (e.g. profiles, boxplots, consensus nucleus outlines) can be set by double clicking the colour cell. By default, a colour is selected based on the position of the dataset in the list of all selected datasets: the first is red, the second yellow, the third green etc. The default colour pattern is the same as the segment pattern colours. The default colour is overridden if a colour has been explicitly set. The colour will be remembered if the dataset is saved before the program is closed.

![change_dataset_colour.png](https://bitbucket.org/repo/eA585a/images/2827573362-change_dataset_colour.png)

Right clicking the dataset will bring up a menu with further options:

![popup_menu.png](https://bitbucket.org/repo/eA585a/images/3864527877-popup_menu.png)

**Population panel menu options**

*Move up* and *Move down* - change the position of a root dataset in the list. It has no effect on child datasets.

*Merge* - combine the cells from the selected datasets into one new dataset, and run a new morphology analysis.

*Delete* - remove the selected datasets. Deleting a parent will also delete all its children.

*Split* - **pre 1.11.5** get the cells from a collection that are not members of another child of the root dataset 

*Boolean operation* - **from 1.11.5** perform boolean algebra between this dataset and another dataset (see description below), and replaces 'Split'

*Curate* - go through cells one by one, and mark them as keep or reject. Kept cells are copied to a new dataset

*Save as* - save an nmd file of the dataset to a specific location

*Extract nuclei* - copy the images of the nuclei in this dataset to a selected folder.

*Export stats* - deprecated

*Change folder* - specify a new folder of images matching the nuclei in this dataset. Use e.g. if the nmd has been copied to a new computer

*Reapply profile* - apply the segmentation pattern from another dataset to the selected dataset.

*Add tail stain* - attempt to detect tubulin stained sperm tails in a set of provided images

*Add nuclear signal* - attempt to detect FISH signals in a set of provided images

*Run shell analysis* - perform a shell-based nuclear organisation analysis on the dataset. Requires FISH signals to be present.


**Boolean operations**

This allows a boolean operation between two datasets. A new dataset is created containing the cells that meet the boolean criterion. The available options are:

* AND - the cell is present in both datasets
* OR - the cell is present in either dataset (same as merging datasets)
* NOT - the cell is in dataset one, but not dataset two
* XOR - the cell is in either dataset one or dataset two, but not both

![boolean_options.png](https://bitbucket.org/repo/eA585a/images/261861337-boolean_options.png)