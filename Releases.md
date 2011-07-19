### Stand-alone Releases

There is a stand-alone release of OTP, including example config files (set to downtown Portland, Oregon ... but with a few edits to graph-builder.xml, things can point anywhere), available here: 

    https://svn.opentripplanner.org/releases/current



Easiest way to build a graph and get the web ui up and running is the following:

 1. cd /  (from root directory -- or cd c:\)

 2. svn co https://svn.opentripplanner.org/releases/current otp

 3. cd /otp

 4. bin/build-graph.sh (will take some time, especially to download OSM data)

 5. bin/start-server.sh

 6. http://localhost:8080/opentripplanner-webapp

