## Developers Guide

*Note: This page will ultimately be a full developers guide with information necessary to help developers new to OpenTripPlanner get up and running as easily as possible. For now it's mostly a stub.*

### Getting the code and installation

See the [installation instructions](https://github.com/openplans/OpenTripPlanner/wiki/Install) for details on how to check out the code and run the tests.

### Code style

OpenTripPlanner uses the same code formatting and style as used by both the [GeoTools](http://www.geotools.org/) and [GeoServer](htp://geoserver.org) projects. It's a minor variant of the [Sun coding convention](http://java.sun.com/docs/codeconv/). Notably, **we do not use tabs** and we allow for lines up to 100 characters wide. 



If you use Eclipse, you should do the following to make sure your code is automatically formatted correctly:



 1. Download the [Eclipse profile from GeoTools](http://svn.osgeo.org/geotools/trunk/build/eclipse/formatter.xml).

 2. Open the project `Properties` (right-click on the project directory in Eclipse and select `Properties` or choose `Project` -> `Properties`).

 3. Select `Java`, then `Code Style`, and finally `Formatter`.  

 4. Check the `Enable project specific settings` checkbox.

 5. Click `Import...`, select the `formatter.xml` file you downloaded above, and click `Open`.

 6. Click `OK` to close the `Properties` window.