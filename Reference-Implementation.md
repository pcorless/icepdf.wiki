The ICEpdf Viewer is a reference implementation of a standalone PDF viewer application. You can use it as is, or as a starting point for your own custom application.

The application uses the SwingViewBuilder object to create the GUI elements in the viewer application, such as the toolbar and menu system. These GUI elements, including the page view, are controlled by the SwingController Object which produces a rich viewer application that can be used as is in most implementations.

The source-code for the ICEpdf Viewer Application is located in the `/icepdf/viewer/viewer-awt/` directory.

### Starting the ICEpdf Viewer Application
The downloadable bundle includes a 'libs' folder that contains the following jars:

1. Ensure that JDK 1.8.0 or higher has been installed.
2. Add the relevant JAR files to the classpath. You need at least the following:
* _icepdf-core-x.x.x.jar_
* _icepdf-viewer-x.x.x.jar_

To enable encryption support:
* _bcprov-jdk15on-x.x.x.jar_
* _cprov-ext-jdk15on-x.x.x.jar_
* _bcpkix-jdk15on-x.x.x.ja_

To enable enhanced CCITTFax support via Twelve Monkeys Image API

* _imageio-tiff-x.x.x.jar_
* _common-image-x.x.x.3.jar_
* _common-io--x.x.x.jar_
* _common-lang-x.x.x.jar_
* _imageio-core-x.x.x.jar_
* _imageio-metadata-x.x.x.jar_

To enable JBIG2 Image support

* _jbig2-imageio-x.x.x.jar_

To enable ICEpdf Pro and full PDF font support, install the following:

* _icepdf-pro-x.x.x.jar_
* _icepdf-pro-intl-x.x.x.jar_

**NOTE:** This the open sourc version of the library but it will remain binary compatible with the the icepdf-pro jars until a future version 7.0 release. 

To add support for JPEG200 images:
Add the following maven dependencies to your project.
#### Maven
```
<dependency>
    <groupId>com.github.jai-imageio</groupId>
    <artifactId>jai-imageio-jpeg2000</artifactId>
    <version>1.3.0</version>
</dependency>
```
#### Gradle
```
compile 'com.github.jai-imageio:jai-imageio-jpeg2000:1.3.0'
```

#### Run Viewer
```
java org.icepdf.core.ri.viewer.Mai**n [option <value>]
```

#### Starting as an Executable JAR
The icepdf-viewer.jar file is an executable JAR file, so you can also start the Viewer Application with JDK 1.8.0 or greater as follows:
```
java -jar icepdf-viewer.jar
```

### Command Line Options
Option | Description
------ | -----------
-loadfile filename | Starts the ICEpdf Viewer and displays the specified local PDF file. Use the following syntax: `-loadfile c:/examplepath/file.pdf`
-loadurl url | starts the ICEpdf Viewer and displays the PDF file at the specified URL. Use the following syntax: `-loadurl http://www.examplesite.com/file.pdf`

To start the ICEpdf Viewer without command line options or Batik support:
`java -classpath icepdf-core.jar;icepdf-viewer.jar org.icepdf.ri.viewer.Main`
