# Building NMA from source

If you want to build the software from source code yourself, you should be familiar with Maven projects. Most of the dependencies are installed automatically, but there are a couple in the POM that need to be downloaded manually. When reading, bear in mind the project has been developed on Windows using the Eclipse IDE and you may need to adjust

## Dependencies

Two dependencies for NMA (JEBL and MorphoLibJ) are not available on Maven Central. You should download the jars from the links below, and add them to your local Maven repository.


Dependency | Version | Used for | External link 
-----------|----------|----------|--------------
jebl  | 0.4 | Displaying dendrograms from hierarchical clustering |  https://sourceforge.net/projects/jebl/
MorphoLibJ | 1.3.2 | Morphological image operators (e.g. erosion, dilation) | https://github.com/ijpb/MorphoLibJ/releases/tag/v1.3.2


Sample command to add jebl to Maven:
```
mvn install:install-file -Dfile="/path/to/jebl-0.4.jar" -DgroupId=jebl -DartifactId=jebl -Dversion=0.4 -Dpackaging=jar -DlocalRepositoryPath="/path/to/local/maven/repo"
```

Sample command to add MorphoLibJ to Maven:
```
mvn install:install-file -Dfile="/path/to/ MorphoLibJ_-1.3.2.jar" -DgroupId=fr.inra.ijpb -DartifactId=MorphoLibJ_ -Dversion=1.3.2 -Dpackaging=jar -DlocalRepositoryPath="/path/to/local/maven/repo"
```

Running `mvn install ` should now complete successfully.

### Full dependency list

These are the other main dependencies listed in the POM and their reason for inclusion. For exact versions, see the POM directly.

Dependency (groupId.artifactId) | Used for 
-----------|---------
com.github.lejon.T-SNE-Java | Creating t-SNEs
net.imagej.ij | Core ImageJ functions
org.apache.commons.commons-math3 | Core mathematical operators
org.eclipse.jdt.annotation | Java class annotations
org.swinglabs.swingx.swingx-al | TreeTable used in datasets panel
nz.ac.waikato.cms.weka.weka-stable | Clustering methods
org.jfree.jfreechart | Charting library
org.jfee.svg | SVG exports
junit.junit | Unit testing
org.assertj.assertj-swing-junit | Unit testing
org.mockito.mockito-core | Unit testing
org.jdom.jdom2 | XML parsing
net.sf.doolin.javadocking | Dockable tab interface
org.hamcrest.hamcrest.core | Unit testing
com.google.code.gson.gson | JSON parser
org.apache.maven.plugins.maven-jar-plugin | Creating runnable jars
org.apache.xmlgraphics.batik-transcoder | Creating export PNGs at arbitrary resolution
org.apache.xmlgraphics.batik-codec | PNG transcoding

## Testing

NMA comes with a set of unit tests. These don't just test the internal functions - they also test that images and output files can be created and then read properly. To ensure all the required output files are created before beginning the rest of the test suite, run the JUnit test suite file `com.bmskinner.nma.RunAllTests.java` directly.

Running `mvn test` will run this test suite, but will first launch the UI and open some test datasets to capture screenshots for the user guide. If you just want to run the tests, it's easier to do it directly through the `RunAllTests` suite.

## Documentation

The user guide included in the software is created from template R-markdown files in the `templates` folder. In order for the user guide to be compiled, you will need Rscript on your `PATH`, and the following R packages installed:
`bookdown, tidyverse`

The user guide is rendered during the `prepare-package` Maven lifestyle phase via a script file, `renderUserGuide.bat`. This is a Windows batch file. If you are using Linux or Mac, an equivalent shell script is provided as-of branch 2.1.0 (`renderUserGuide.sh`); update the POM to use this script instead.

## Packaging with the Java runtime

The runnable jar file can be used directly, but the platform-specific versions (such as the Windows installer) must be packaged separately. This uses the `packageAppImage.bat` script for Windows and the `packageAppImage.sh` script for Linux. These create a minimal Java runtime, package the jar with it, and zip them up with 7zip. This runs during the Maven `verify` lifecycle phase. It requires `jlink`, `jpackage` and `7z` to be on the `PATH`. If you are using Linux, adjust the POM as needed to run the correct script.

## Contributing

If you have ideas for improving NMA, you are very welcome to contribute - get in touch with me to discuss further (https://www.essex.ac.uk/people/skinn19306/benjamin-skinner). Right now there is no formal process since I'm the only person working on it.
