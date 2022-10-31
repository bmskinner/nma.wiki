Question | Answer
---------|-------
How do I cite the program? | [See here](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Citing)
Why does the program produce an error message on launch saying "ClassLoadException on major.minor version"? | The Java version is too low. The program needs at least Java 16; if you are using the version bundled with Java, check that you don't have another older Java version taking precedence.
How can I save my preferred UI settings? | Some options can be saved in a configuration file. See [the config options](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/ui/Config%20options) for the available settings.
How do I map FISH data to pre-FISH nuclei? | See the guide [here](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/methods/Post-FISH%20remapping)
What values are calculated for nuclei? | See the list [here](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/data/Nuclear%20statistics)
Microns and pixels have the same value. How do I get microns to show properly? | Select a dataset in the [populations panel](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/ui/Populations%20Panel). Choose 'Dataset' > 'Set scale'. Enter the pixels per micron for your images. Click OK. The charts will be updated.
I want to download an old version, but it's not in the downloads page. | The patch version number (z in x.y.z) only fixes bugs. Other behaviour should be the same. If you really want an exact older version, get in touch and I'll give you the files.
How do I get in touch? | You can find my contact details on my [university webpage](https://www.essex.ac.uk/people/skinn19306/benjamin-skinner)
I'm using a Mac and can't access my folders | Recent versions of MacOS have changed how file permissions work. You need to launch the jar file from the Terminal rather than double clicking. Open the Terminal, navigate to the directory containing the jar file, and launch the jar using `java -jar Nuclear_Morphology_Analysis_x.y.z.jar`, changing x, y and z to the appropriate numbers for your version.
How do I build NMA myself from the source code? | See the guide [here](https://bitbucket.org/bmskinner/nuclear_morphology/wiki/Building_from_source.md)
Can I contribute to this project? | I'm happy to discuss new ideas, suggestions or contributions. Get in touch with me to talk further.