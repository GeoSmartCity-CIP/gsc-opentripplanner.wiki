# Five Minute Deep-Dive into OTP

If you haven't already, please see the [2 minute introduction](https://github.com/openplans/OpenTripPlanner/wiki/TwoMinutes) first to grab a pre-built version of OTP, and get it running (with Portland/TriMet data).



Intent of this 5 minute lesson is to build your own Graph.obj, first using the TriMet data...then using a transit agency GTFS file or your choosing.



PORTLAND GRAPH

<br>

==============

 1. Download http://maps5.trimet.org/otp-dev/current.zip (~90 megs).

 1. Unzip the contents to the / directory (or C:\ for Windows users).

 1. Download OSM street data for Portland http://maps5.trimet.org/otp-dev/or-wa.osm (~300 megs)

 1. Move or-wa.osm to /otp/cache/osm/ directory

 1. cd to /otp

 1. bin/build-graph.sh (or bin/build-graph.bat for Windows users)

 1. NOTE: this takes awhile...but you should end up with a new Graph.obj file.

 1. from here, you can run graph-vis.sh (or graph-viz.bat) to view your Graph.obj ... or ...

 1. bin/startup.sh (or bin/startup.bat for Windows users)

 1. Open  http://localhost:8080/opentripplanner-webapp in a web browser. 



<br>

<br>

CUSTOM GRAPH

<br>

==============

 1. First, find a URL to a GTFS feed that you're interested in (see http://www.gtfs-data-exchange.com/ for ideas).

 1. cd /otp

 1. open graph-builder.xml in a text editor -- we're going to make two edits

 1. edit 1 - change the GTFS url on/about line 17, from http://developer1.trimet.org/schedule/gtfs.zip to your desired gtfs.zip url path.

 1. edit 2 - get the OTP graph builder to find the correct .osm data for your region (not the or-wa.osm data).  You have two options: a) if you have an existing .osm file for your region, edit the path to that file on line 66; b) let OTP download the .osm data for your region (based on the stop locations within your gtfs.zip file) -- to make that change, you need to un-comment the RegionBasedOpenStreetMapProviderImpl provider on line 45, and then comment out the StreamedFileBasedOpenStreetMapProviderImpl provider on line 65.  





 