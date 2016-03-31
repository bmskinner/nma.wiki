Install [ImageJ](http://rsb.info.nih.gov/ij/) 1.48 or higher, which can be downloaded [here](http://rsb.info.nih.gov/ij/download.html).

Download the version of ImageJ for your OS labelled 'bundled with Java 1.8.0_xx' (as highlighted in the image below):

![ij_java.png](https://bitbucket.org/repo/eA585a/images/2752565761-ij_java.png)

If you have Java installed separately, ensure it is version 8. Java can be downloaded from [here](https://www.java.com/en/download/)


Put the following plugin files into the ImageJ plugins folder:
The source code for the plugins is also available:

Plugin        | Used in      | Download site | Source code
------------- | -------------|--------------|--------------
Gray_Morphology.jar  | Morphological closing | [http://imagej.net/plugins/gray-morphology.html](http://imagej.net/plugins/gray-morphology.html) | Included with jar
 swingx-all-1.6.4.jar | Structure of populations panel | [https://java.net/downloads/swingx/releases/](https://java.net/downloads/swingx/releases/) | [Download](https://java.net/downloads/swingx/releases/swingx-all-1.6.4-sources.jar)
commons-math3-3.4.1.jar | Chi-square test in shell analysis | [http://mvnrepository.com/artifact/org.apache.commons/commons-math3/3.4.1](http://mvnrepository.com/artifact/org.apache.commons/commons-math3/3.4.1) | [Download](https://archive.apache.org/dist/commons/math/source/commons-math3-3.4.1-src.zip)
jcommon-1.0.23.jar | Charting | [http://mvnrepository.com/artifact/org.jfree/jcommon/1.0.23](http://mvnrepository.com/artifact/org.jfree/jcommon/1.0.23) | [Download](https://sourceforge.net/projects/jfreechart/files/3.%20JCommon/1.0.23/jcommon-1.0.23.zip/download)
jfreechart-1.0.19.jar | Charting | [http://mvnrepository.com/artifact/org.jfree/jfreechart/1.0.19](http://mvnrepository.com/artifact/org.jfree/jfreechart/1.0.19) | [Download](https://sourceforge.net/projects/jfreechart/files/1.%20JFreeChart/1.0.19/jfreechart-1.0.19.zip/download)
jebl-0.4.jar | Tree viewer | [http://sourceforge.net/projects/jebl/](http://sourceforge.net/projects/jebl/)
weka.jar | Runs the clustering | [http://www.java2s.com/Code/Jar/w/Downloadwekadev376jar.htm](http://www.java2s.com/Code/JarDownload/weka/weka-dev-3.7.6.jar.zip) | [Download](http://www.java2s.com/Code/JarDownload/weka/weka-dev-3.7.6-sources.jar.zip)
Canny_Edge_Detector.class | Edge detection | [http://rsbweb.nih.gov/ij/plugins/canny/index.html](http://rsbweb.nih.gov/ij/plugins/canny/index.html) | Included with jar
AnalyzeSkeleton_-2.0.4.jar | Sperm tail structure | [https://github.com/fiji/AnalyzeSkeleton/releases](https://github.com/fiji/AnalyzeSkeleton/releases) | [Download](https://github.com/fiji/AnalyzeSkeleton/archive/v2.0.4.zip)
Sholl_Analysis-3.4.5.jar | Sperm tail structure | [http://fiji.sc/Sholl_Analysis](http://fiji.sc/Sholl_Analysis)
Skeleton_Intersections.jar | Sperm tail structure | [http://jvsmicroscope.uta.fi/?q=skeleton_intersections](http://jvsmicroscope.uta.fi/?q=skeleton_intersections) | Included with jar
Skeletonize3D_-1.0.1.jar | Sperm tail structure | [http://imagejdocu.tudor.lu/doku.php?id=plugin:morphology:skeletonize3d:start](http://imagejdocu.tudor.lu/doku.php?id=plugin%3Amorphology%3Askeletonize3d%3Astart#download)
Watershed_.jar | Sperm tail structure | [http://bigwww.epfl.ch/sage/soft/watershed/](http://bigwww.epfl.ch/sage/soft/watershed/)
JDistlib | statistical testing of distributions | [http://sourceforge.net/projects/jdistlib/](http://sourceforge.net/projects/jdistlib/)
Nuclear_Morphology_v.x.y.z.jar | This plugin | [https://bitbucket.org/bmskinner/nuclear_morphology/downloads](https://bitbucket.org/bmskinner/nuclear_morphology/downloads)

![ImageJ_plugins.png](https://bitbucket.org/repo/eA585a/images/973354751-ImageJ_plugins.png)

Open ImageJ. Select Plugins>Nuclear Morphology Analysis x.y.z

![ImageJ_launch.png](https://bitbucket.org/repo/eA585a/images/3019210132-ImageJ_launch.png)

The plugin window should appear:

![ImageJ_running.png](https://bitbucket.org/repo/eA585a/images/1985660361-ImageJ_running.png)

If any required plugins are missing, the program will alert you, and fail to launch (1.11.0 onwards).
