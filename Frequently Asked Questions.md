Question | Answer
---------|-------
It doesn't work. | Be more specific. Also, that was not a question.
Why does the program produce an error message on launch saying "ClassLoadException on major.minor version"? | The Java version is incorrect. Update your system to Java 8 (or download ImageJ bundled with Java 8)
How can I save my preferred settings? | Some options for new analyses and display can be saved in a configuration file. See [the config options](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Config%20options) for the available settings.
I loaded a dataset and got a message saying 'Corruption in dataset...'. Not cool, dude. What gives? | There was a bug in versions earlier than 1.13.6 which can affect segmentation in child datasets. The easiest solution is to redetect the nuclei (i.e. a new analysis), then import the ```.cell``` file containing the descriptions of the child datasets. The ```.cell``` file has been saved automatically to the current dataset folder.
How do I map FISH data to pre-FISH nuclei? | See the guide [here](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Post-FISH%20remapping)