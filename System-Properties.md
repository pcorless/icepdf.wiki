Many system properties are available for configuring ICEpdf. They can be set programmatically or on the command line. Programmatically, the syntax is as follows:
```
System.getProperties().put("org.icepdf.core.imageReference", "scaled");
```

On the command line, the syntax is as follows:

```
java -Dorg.icepdf.core.imageReference=scaled ...
````

The Dynamic column indicates whether changing the value of the property at runtime has any effect. The possible values are:

No - has no effect at runtime
Yes - always has effect at runtime
new - a new instance of the class must be created to see the effect at runtime
N/A - not applicable

Annotations Properties | Type | Description | Dynamic
---------------------- | ---- | ----------- | -------
org.icepdf.core.views.page.annotation.textmarkup.highlight.color | string | Specifies the default color used to create a new highlight annotation.  |  Default value is #ffff00. | No
org.icepdf.core.views.page.annotation.strikeOut.highlight.color | string | Specifies the default color used to create a new strike out annotation. Default value is #ff0000. | No
org.icepdf.core.views.page.annotation.strikeOut.underline.color | string | Specifies the default color used to create a new underline annotation. Default value is #00ff00. | No
org.icepdf.core.views.page.annotation.ink.line.color | string | Specifies the default color used to create a new ink annotation via the LinkAnnotationHandler. Default value is #00ff00. | No
org.icepdf.core.views.page.annotation.line.stroke.color | string | Specifies the default stroke color used to create a new line annotation via the LineAnnotationHandler and LineArrowAnnotationHandler. Default value is #ff0000. | No
org.icepdf.core.views.page.annotation.line.fill.color | string | Specifies the default fill color used to create a new square or circle annotation via the SquareAnnotationHandler and CircleArrowAnnotationHandler. Default value is #ffffff. | No
org.icepdf.core.views.page.annotation.squareCircle.fill.color | string | Specifies the default fill color used to create a new square or circle annotation via the SquareAnnotationHandler and CircleArrowAnnotationHandler. Default value is #000000. | No
org.icepdf.core.views.page.annotation.squareCircle.stroke.color | string | Specifies the default stroke color used to create a new square or circle annotation via the SquareAnnotationHandler and CircleArrowAnnotationHandler. Default value is #ff0000. | No
org.icepdf.core.views.page.annotation.text.fill.color | string | Specifies the default fill color used to create a new text annotation. Default value is #ffff00. | No
org.icepdf.core.views.page.annotation.freeText.font.color | string | Specifies the default font colour used to create a new free text annotation. Default value is #000000. | No
org.icepdf.core.views.page.annotation.freeText.fill.color | string | Specifies the default fillcolor used to create a new free text annotation. Default value is #ffffff. | No
org.icepdf.core.views.page.annotation.freeText.font.size | int | Specifies the default font size in points used to create a new free text annotation font. Default value is 24 | No
org.icepdf.core.views.page.annotation.outline.color | string | Specifies the default color used to draw annotations with invisible borders. Default value is #CCCCCC. | No
org.icepdf.core.views.page.annotation.outlineResize.color | string | Specifies the default color used when drawing the resize squares on an annotation's border. Default value is #ffffff.	 | No

Encryption Properties | Type | Description | Dynamic
---------------------- | ---- | ----------- | -------
rg.icepdf.core.security.jceProvider | string | Specifies the classname of the security provider to use for encrypted documents. The provider must be Sun Java JCE 1.2.1 compliant.Default value is **org.bouncycastle.jce.provider.BouncyCastleProvider**. | No