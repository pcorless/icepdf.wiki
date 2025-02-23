The ICEpdf Viewer is a reference implementation of a standalone PDF viewer application. You can use it as is, or as a starting point for your own custom application.

The application uses the SwingViewBuilder object to create the GUI elements in the viewer application, such as the toolbar and menu system. These GUI elements, including the page view, are controlled by the SwingController Object which produces a rich viewer application that can be used as is in most implementations.

### Maven dependencies
```xml
<dependency>
    <groupId>com.github.pcorless.icepdf</groupId>
    <artifactId>icepdf-core</artifactId>
    <version>x.y.z</version>
</dependency>
<dependency>
    <groupId>com.github.pcorless.icepdf</groupId>
    <artifactId>icepdf-viewer</artifactId>
    <version>x.y.z</version>
</dependency>
```
### Launching the Viewer RI
To start the ICEpdf Viewer via any maven project with the ICEpdf dependencies:

`mvn exec:java -Dexec.mainClass=org.icepdf.ri.viewer.Launcher`

### Command Line Options
Option | Description
------ | -----------
-loadfile filename | Starts the ICEpdf Viewer and displays the specified local PDF file. Use the following syntax: `-loadfile c:/examplepath/file.pdf`
-loadurl url | starts the ICEpdf Viewer and displays the PDF file at the specified URL. Use the following syntax: `-loadurl http://www.examplesite.com/file.pdf`

## Customizing the Viewer (ViewerPropertiesManager)
The viewer Reference Implementation can be configured using properties defined at runtime. These properties allow for easy manipulation of the Viewer RI functionality without having to modify and compile the viewer source code.

When the Viewer RI is run for the first time settings are persisted using the Java Preferences API. The location of backing file is platform dependent.

## General Properties
Property	| Type | Description
------- | ---- | -----------	 
application.viewerpreferences.hidemenubar | boolean | Hides the menubar. Default value false.
application.viewerpreferences.hidetoolbar | boolean | Hides the top toolbar. Default value false.
application.viewerpreferences.fitwindow | boolean | When enabled shows the document with fit to width if the document does not already specify a default view. Default value, true.
application.menuitem.show.keyboard.shortcuts | boolean | Enables/disables menubar key events, default is true.
application.alwaysShowImageSplashWindow | string | Enables/disables the splash window, default is no
application.chromeOnStartup | string | Start with with chrome look and feel, default value is yes.
application.showLocalStorageDialogs | string | Yes is default value. Show dialog to use before writing properties to disk.
application.datadir| string| Directory to write properties file to in users home, default .icesoft/icepdf-viewer.

## Toolbar Properties
Property	| Type | Description
------- | ---- | -----------	 
application.toolbar.show.pagenav | boolean|Show page navigation controls; first, previous, next and last. Default is true.
application.toolbar.show.fit | boolean | Shows page fit controls; normal, hight and width. Default is true.
application.toolbar.show.zoom | boolean | Shows page zoom controls. Default is true.
application.toolbar.show.rotate | boolean | Shows page rotation controls. Default is true.
application.toolbar.show.pagenav | boolean | Shows page navigation controls, next, previous, etc. Default is true.
application.toolbar.show.tool | boolean | Hide all toolbars. Default is false.
application.toolbar.show.annotation | boolean | Shows annotation creation controls. Default is true.
application.toolbar.show.utility | boolean | Shows utility pane control to show/hide utility pane. Default is true.
## Zoom Toolbar Properties
Property	| Type | Description
------- | ---- | -----------
application.zoom.factor.default | number | Float value of default page zoom. Default if 1.0
application.zoom.range.default | string | Comma separate list of float values of zoom combo box. Default value is 0.05,0.1,0.25,0.5,0.75,1.0,1.5,2.0,3.0,4.0,8.0,16.0,24.0,32.0,64.0
## Utility Toolbar Properties
Property	| Type | Description
------- | ---- | -----------
application.toolbar.show.utility | boolean | show utility toolbar and children. Default is true.
application.toolbar.show.utility.save | boolean | Show the save control, default is true.
application.toolbar.show.utility.open | boolean | Show the open control, default is true.
application.toolbar.show.utility.search | boolean | Show the search control, default is true.
application.toolbar.show.utility.pane | boolean | Show the utility pane control, default is true.
application.toolbar.show.utility.print  | boolean | Show the print control, default is true.
## Tools Toolbar Properties
Property	| Type | Description
------- | ---- | -----------
pplication.toolbar.show.tool | boolean | Show the tools toolbar and children. Default is true.
application.toolbar.show.annotation | boolean | Show the annotation toolbar and children. Default is true.
## Utility Pane Properties
Property	| Type | Description
------- | ---- | -----------
pplication.utilitypane.show.bookmarks | boolean | Show the document outline panel tab, default is true.
application.utilitypane.show.search | boolean | Show the search panel tab, default is true.
application.utilitypane.show.annotation | boolean | Show the annotation properties pane, default is true.
application.utilitypane.show.thumbs | boolean | Show the thumbnail view pane, default is true.
application.utilitypane.show.layers | boolean | Show the layers view pane, default is true.
## Utility Pane Properties
Property | Type | Description
------- | ---- | -----------
application.statusbar | boolean | Show the status bar and child component, default is true.
application.statusbar.show.statuslabel | boolean | Show the status label, default is true.
application.statusbar.show.viewmode | boolean | Show the view mode controls, default is true.

## Customization the Viewer (SwingViewBuilder)
The `org.icepdf.ri.common.SwingViewBuilder` class constructs a set of GUI components which are pre-configured to work with the `org.icepdf.ri.common.SwingController` class to manipulate and reflect the status of view of a rendered PDF document.

The `SwingViewBuilder` methods, `buildViewerFrame` and `buildViewerPanel`, provide the high-level entry points for the GUI construction process, with each constructing complete PDF Viewer user interfaces. In addition, numerous other build... methods are available that construct specific components and subcomponents.

See the JavaDoc for the `SwingViewBuilder` class for an overview of the various build... methods.

For example, the `buildCompleteMenubar()` method will construct and return a complete application menu bar, including File, View, Document, Window, and Help menus. The `buildFileMenu()` method will construct and return the File menu, including menu items for Open, Close, Save As, Export, Print, etc. You may use the `SwingViewBuilder` methods at any level that is appropriate for your application to construct the various user interface components that you require.

If you prefer to customize the GUI components that the `SwingViewBuilder` creates, you will need to adopt one of the following strategies:

1. Directly modify the `SwingViewBuilder` source code, or copy the `SwingViewBuilder` class into a new class of your own and make required changes to the new class. Using this approach will ensure that any changes or enhancements made to the default Viewer user interface in future versions of ICEpdf will not impact your application. You will need to integrate any changes you wish to adopt manually.

2. Subclass the `SwingViewBuilder` class and override the build... methods that you need to modify. The advantage of this approach is that your application will automatically incorporate any changes or additions to the Viewer user interface provided in subsequent releases of ICEpdf for those methods that you haven't overridden. For example, if you are satisfied with the default Viewer Component user interface, but need to modify the Help->About menu-item to display a custom About dialog for your application, you would extend the SwingViewBuilder class and override the buildAboutMenuItem() method to return a menu item that displays your custom About dialog. If a future version of ICEpdf includes additional Tools, such as a Text Selection Tool, your user interface will automatically adopt the new toolbar and menu changes to add support for the new Tool without requiring any manual integration of the new code.

## Digital Signatures
### Validation
### Creation

### Annotation Tools
#### Markup
#### Redaction
#### Text
#### Shapes

### Destinations and Outlines Editing
#### Destinations
#### Outlines

