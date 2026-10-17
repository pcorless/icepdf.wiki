## FAQ

### Which versions of java a supported? 
Officially we support OpenJDK 11 for the core library but the library can be compiled with most other JVM distributions. See comments in the Gradle build scripts if you need support for modules.  JavaFX RI will require Java 21 or higher. 

### I cannot upload a file, how can I get my issue fixed?
A sample file is generally needed for most issues but in some cases uploading the file to a public forum isn't possible. In such cases enable 'finest' level debugging and append the logs to the issue tracker. Keep in mind even logs can have sensitive data so make sure to scrub the logs for patient names or other sensitive data. Email me privately and I'm sure something can be worked out.

### Is the the original icepdf library?
Yes and no, this library is based on the last published version of the open sourced version of icepdf from ICEsoft. In 2019 I forked that implementation and started working through my bucket list of features that I thought were missing from the library. I was the principal developer (released version 1.0.0) on the original project and have always enjoyed working with the library and feel there are still a lot of uses for this powerful PDF library.