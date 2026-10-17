The icepdf Viewer is a reference implementation of a standalone PDF viewer application. You can use it as is, or as a starting point for your own custom application.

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
To start the icepdf Viewer via any maven project with the icepdf dependencies:

`mvn exec:java -Dexec.mainClass=org.icepdf.ri.viewer.Launcher`

### Command Line Options
Option | Description
------ | -----------
-loadfile filename | Starts the icepdf Viewer and displays the specified local PDF file. Use the following syntax: `-loadfile c:/examplepath/file.pdf`
-loadurl url | starts the icepdf Viewer and displays the PDF file at the specified URL. Use the following syntax: `-loadurl http://www.examplesite.com/file.pdf`

## Customizing the Viewer 

### ViewerPropertiesManager
The viewer Reference Implementation can be configured using properties defined at runtime. These properties allow for easy manipulation of the Viewer RI functionality without having to modify and compile the viewer source code.

When the Viewer RI is run for the first time settings are persisted using the Java Preferences API. The location of backing file is platform dependent.

#### General Properties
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

#### Toolbar Properties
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
#### Zoom Toolbar Properties
Property	| Type | Description
------- | ---- | -----------
application.zoom.factor.default | number | Float value of default page zoom. Default if 1.0
application.zoom.range.default | string | Comma separate list of float values of zoom combo box. Default value is 0.05,0.1,0.25,0.5,0.75,1.0,1.5,2.0,3.0,4.0,8.0,16.0,24.0,32.0,64.0
#### Utility Toolbar Properties
Property	| Type | Description
------- | ---- | -----------
application.toolbar.show.utility | boolean | show utility toolbar and children. Default is true.
application.toolbar.show.utility.save | boolean | Show the save control, default is true.
application.toolbar.show.utility.open | boolean | Show the open control, default is true.
application.toolbar.show.utility.search | boolean | Show the search control, default is true.
application.toolbar.show.utility.pane | boolean | Show the utility pane control, default is true.
application.toolbar.show.utility.print  | boolean | Show the print control, default is true.
#### Tools Toolbar Properties
Property	| Type | Description
------- | ---- | -----------
pplication.toolbar.show.tool | boolean | Show the tools toolbar and children. Default is true.
application.toolbar.show.annotation | boolean | Show the annotation toolbar and children. Default is true.
#### Utility Pane Properties
Property	| Type | Description
------- | ---- | -----------
pplication.utilitypane.show.bookmarks | boolean | Show the document outline panel tab, default is true.
application.utilitypane.show.search | boolean | Show the search panel tab, default is true.
application.utilitypane.show.annotation | boolean | Show the annotation properties pane, default is true.
application.utilitypane.show.thumbs | boolean | Show the thumbnail view pane, default is true.
application.utilitypane.show.layers | boolean | Show the layers view pane, default is true.
#### Utility Pane Properties
Property | Type | Description
------- | ---- | -----------
application.statusbar | boolean | Show the status bar and child component, default is true.
application.statusbar.show.statuslabel | boolean | Show the status label, default is true.
application.statusbar.show.viewmode | boolean | Show the view mode controls, default is true.

### SwingViewBuilder
The `org.icepdf.ri.common.SwingViewBuilder` class constructs a set of GUI components which are pre-configured to work with the `org.icepdf.ri.common.SwingController` class to manipulate and reflect the status of view of a rendered PDF document.

The `SwingViewBuilder` methods, `buildViewerFrame` and `buildViewerPanel`, provide the high-level entry points for the GUI construction process, with each constructing complete PDF Viewer user interfaces. In addition, numerous other build... methods are available that construct specific components and subcomponents.

See the JavaDoc for the `SwingViewBuilder` class for an overview of the various build... methods.

For example, the `buildCompleteMenubar()` method will construct and return a complete application menu bar, including File, View, Document, Window, and Help menus. The `buildFileMenu()` method will construct and return the File menu, including menu items for Open, Close, Save As, Export, Print, etc. You may use the `SwingViewBuilder` methods at any level that is appropriate for your application to construct the various user interface components that you require.

If you prefer to customize the GUI components that the `SwingViewBuilder` creates, you will need to adopt one of the following strategies:

1. Directly modify the `SwingViewBuilder` source code, or copy the `SwingViewBuilder` class into a new class of your own and make required changes to the new class. Using this approach will ensure that any changes or enhancements made to the default Viewer user interface in future versions of icepdf will not impact your application. You will need to integrate any changes you wish to adopt manually.

2. Subclass the `SwingViewBuilder` class and override the build... methods that you need to modify. The advantage of this approach is that your application will automatically incorporate any changes or additions to the Viewer user interface provided in subsequent releases of icepdf for those methods that you haven't overridden. For example, if you are satisfied with the default Viewer Component user interface, but need to modify the Help->About menu-item to display a custom About dialog for your application, you would extend the SwingViewBuilder class and override the buildAboutMenuItem() method to return a menu item that displays your custom About dialog. If a future version of icepdf includes additional Tools, such as a Text Selection Tool, your user interface will automatically adopt the new toolbar and menu changes to add support for the new Tool without requiring any manual integration of the new code.

## Digital Signatures
Digital signatures are an important features in the PDF specification allowing producers to digitally sign PDF content which in turn make is possible to verify if a document has been altered since it was signed.   
### Validation
The library supports validating digital signatures as well as viewing certificate details.  A signature annotation can be right clicked to expose a context menu that will launch a signature properties dialog or a certificate properties dialog. 
### Creation
The library also support the creation of digital signatures via the Signature Annotation Tool in the main tool bar of the viewer RI.  A user can use the tool to create a signature annotation field.  Once created the annotation's context menu can be used to add a a signature. The document must be exported for the libraries signer to actually sign the document.  The exported document will be digitally signed using the signature previously specified.  It is possible to have more than one signature annotation in the document but they must all use the same certificate.  When a work flow needs a second signature the exported document from signer 1 must be used as the source for the second signature.
#### PKCS Configuration
The viewer RI's Preferences Dialog has a Security tab that allows a user to set the configuration path for either a PKCS11 configuration file or PKCS12 Keystore file.  There is also as section to specify a Time Stamp Authority (TSA) URL which will be used to provide a time stamp token during the signing process. 
#### PKCS12 Keystore setup
Creating a new self singed signer certificate is a relatively straight forward process. The follow steps will show the steps needs to create a new PKCS12 file that contains a private key and certificate.  
1. Create a private key and self-signed certificate with this command:
`openssl req -newkey rsa:2048 -keyout my-private.key -x509 -days 365 -out my-cert.crt`
2. Create PKCS12 file from the private key and cert with:
`openssl pkcs12 -inkey my-private.key -in my-cert.crt -export -out my-pkcs12-combo.pfx`
3. Use the Viewer RI preference dialog Signature tab to point at the my-pkcs12-combo.pfx file created above. 

#### PKCS11 Keystore setup
PKCS11 keystore is read from a card reader and configuration varies significantly between vendors.  More information on various configuration options can be found here, https://docs.oracle.com/en/java/javase/11/security/pkcs11-reference-guide1.html .  Once configured any signer certificates will be shown in the add signature dialog. 

### Annotation Tools
Icepdf has a rich set of annotations tools that can be easily accessed from the Viewer RI as well as the core API.  
#### Markup
Markup annotations can be created from any highlighted text and double clicking on one will open a popup annotation. 
#### Redaction
Allows the redaction of text and image regions by drawing a redaction rectangle over content.  The document must be exported for the redaction bounds to be applied and burned into the content.   All intersecting text is removed from the document and images are re-written with pixels set to black for the intersecting regions. 
#### Text
Free text annotations allow the insertion of text on a document as well as custom borders and background colours. 
#### Shapes
Square, circle and line annotations can be created using the respective tools. 

## Text Selection Key Commands
Text selection tool supports various key commands to allow for accelerated keyboard based text selection.
| Action  | Convention  |
|-------|-----|
| move caret by char | ←/→  |
| move caret by line    | ↑/↓  |
| extend by char   | Shift+←/→   |
| extend by line | Shift+↑/↓ |
| move by word | Ctrl+←/→  |
| extend by word | Ctrl+Shift+←/→ |
| line start / end | Home / End |
| extend to line start/end | Shift+Home/End |
| select all | Ctrl+A |
| copy selection | Ctrl+C |

## Text Editing
Icepdf 7.3.0 introduced a new text editing feature which is available when the text selection tool is active and no text is selected.   Right clicking on any text block will expose a context menu with commands for editing a word or a whole line.  Editing PDF text is tricky at best and results will vary significantly depending on how the content stream was written and if the font contains full character set.  The edit dialog will show a warning if the font used does not meet specific criteria.  

Text editing was intended for small edits and corrections and should not be considered a full featured editing tool.  The feature works well on some documents and will produce poor results on other documents. If a line of text has different fonts or font styles then use the edit word feature otherwise some font formatting will be lost.   

## Destinations and Outlines Editing
Icepdf 7.3.0 introduced the editable outlines and a new insert file menu item that allows the insertion of outlines into a document. 
### Destinations
Destinations editing and creation has been part of the core library for some time.  When the annotation selection tool is activated, it is possible to right click on any any page to insert a new named destination. A listing of a documents named destinations can be found in the sub tab of the annotation utility panel.
### Outlines
Outlines are editable if the document permission permit. The outline tree nodes can be dragged to change their placement in the tree hierarchy, triple clicking a node allows title editing.  And a context menu allow deletion, editing and adding of outline items.  The edit dialog allows the editing of the outlines destination, allowing the creation of a explicit destination or picking from a name destination.  

## Internationalization
The icepdf Viewer RI provides support for internationalization so that it can easily be adapted (localized) to various languages and regions. Internationalization is implemented using standard Java 2 Internationalization mechanisms.

Preliminary support for Danish, German, Spanish, Finish, French, Italian, Dutch, Norwegian, Portuguese and Swedish. This includes the default menus and toolbars but does not include dialogs and the utility panels. In the future support for dialogs and utility pane is expected.

The icepdf Viewer RI stores language bundles in the package, org.icepdf.ri.resources.

## Callbacks
### SecurityCallback
When the Document class encounters a PDF document that is encrypted with Acrobat standard security, it first tries to open the PDF file with an empty password string. If the Document class fails to validate the empty password, the application must have a mechanism to request the password. You can use the `org.icepdf.core.SecurityCallback` interface to do this.

The interface has one method, which is called by the Document class to retrieve a document's password. You can implement the `SecurityCallback` interface in numerous ways to meet the needs of your application. For example, the package` org.icepdf.core.ri.common `contains reference code for the `SecurityCallback` in the class `MyGUISecurityCallback`.

Consider the following code which would allow a user to type in the documents password if needed.

```java
// new document instance
Document document = new Document();
// setup a security callback before opening an encrypted document.
document.setSecurityCallback(new SecurityCallback(){
    public String requestPassword(Document document) {
        System.out.println(
            "This document is Encrypted please type the document password:");
        String input = "";
        // get users  password
        try {
            BufferedReader stdin =
                new BufferedReader(new InputStreamReader(System.in));
            input = stdin.readLine();
        } catch (IOException e) {}
        return input;
    }
});
// finally open the document
```
The anonymous inner class allows a developer to handle how they want to ask a user for the password. In this case the command line is used, but alternatively a dialog or some other input form could have been use.

### AnnotationCallback
Icepdf can optionally be configured to support interacting with link annotations. The Viewer RI and Pilot RI, by default, come configured with their own implementations of the `org.icepdf.core.AnnotationCallback`. They differ only by how they handle external URI Actions. The Viewer RI will load an external URI with the Operating System's default web browser.

Icepdf only supports annotations via the mouse pointer; there is no keyboard support at this time. When the mouse is moved over a portion of a PDF document which is marked as an annotation, the mouse cursor will change into a hand with a pointing finger. When a user clicks on the annotation, Icepdf will draw any effect specified by the selected annotation, but it will not execute the annotation action; it instead passes the selected annotation to the AnnotationCallback. It is up to the AnnotationCallback implementation to process the annotation's actions.

A default implementation of an AnnotationCallback can be found in `org.icepdf.core.ri.common.MyAnnotationCallback`.

The following code snippet shows how to configure the `SwingController` with an `AnnotationCallback` that would allow the user to interact with annotations in a PDF document.

```java
// build a component controller
SwingController controller = new SwingController();

SwingViewBuilder factory = new SwingViewBuilder(controller);

JPanel viewerComponentPanel = factory.buildViewerPanel();

// add interactive mouse link annotation support via callback
controller.getDocumentViewController().setAnnotationCallback(
        new org.icepdf.ri.common.MyAnnotationCallback(
                controller.getDocumentViewController()));

JFrame applicationFrame = new JFrame();
applicationFrame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
applicationFrame.getContentPane().add(viewerComponentPanel);

// Now that the GUI is all in place, we can try openning a PDF
controller.openDocument(filePath);
```