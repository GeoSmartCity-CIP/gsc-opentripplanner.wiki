## Developers Guide

*Note: This page will ultimately be a full developers guide with information necessary to help developers new to OpenTripPlanner get up and running as easily as possible. For now it's mostly a stub.*

### Getting the code and installation

See the [installation instructions](https://github.com/openplans/OpenTripPlanner/wiki/Install) for details on how to check out the code and run the tests.

### Comments & Code Documentation

As a matter of [policy](ticket:93), all new methods, classes, and fields should include comments explaining what they are for and any other pertinent information. For Java code, the comments should use the [JavaDoc conventions](http://java.sun.com/j2se/javadoc/writingdoccomments). When documenting fields with getters and setters, the comments should go with the getter.

### Code style

OpenTripPlanner uses the same code formatting and style as used by both the [GeoTools](http://www.geotools.org/) and [GeoServer](htp://geoserver.org) projects. It's a minor variant of the [Sun coding convention](http://java.sun.com/docs/codeconv/). Notably, **we do not use tabs** and we allow for lines up to 100 characters wide. 



If you use Eclipse, you should do the following to make sure your code is automatically formatted correctly:



 1. Download the [Eclipse profile from GeoTools](http://svn.osgeo.org/geotools/trunk/build/eclipse/formatter.xml).

 2. Open the project `Properties` (right-click on the project directory in Eclipse and select `Properties` or choose `Project` -> `Properties`).

 3. Select `Java`, then `Code Style`, and finally `Formatter`.  

 4. Check the `Enable project specific settings` checkbox.

 5. Click `Import...`, select the `formatter.xml` file you downloaded above, and click `Open`.

 6. Click `OK` to close the `Properties` window.

### Contributing to the project

OpenTripPlanner is a community based open source project, and we welcome all who wish to contribute. There are several ways to get involved:



 * [Create a Trac account](http://www.opentripplanner.org/register). This will let you create tickets and edit the wiki.

 * Join the [developer mailing list](http://groups.google.com/group/opentripplanner-dev) (and the [commits list](http://groups.google.com/group/opentripplanner-commits), too, if you like). 

 * Fix typos and improve the documentation on the wiki.

 * [File a bug or new feature request](http://www.opentripplanner.org/newticket).

 * Become a committer. If you'd like to contribute code to the project beyond the occasional patch, you can request commit rights for the project. Before doing so, you should:

  1. Make yourself known to the rest of the community by introducing yourself on the [mailing list](http://groups.google.com/group/opentripplanner-dev), hanging out in the IRC channel, and/or joining one of our weekly [conference calls](https://github.com/openplans/OpenTripPlanner/wiki/meetings).

  2. Submit at least one patch to the mailing list for review. It doesn't have to be perfect, and it doesn't have be huge, but it should do something useful (e.g., fix a bug, add a new feature, make the code faster/more efficient, etc).  