### Stand-alone Releases

There is a stand-alone release of OTP, including example config files (set to downtown Portland, Oregon ... but with a few edits to graph-builder.xml, things can point anywhere), available here: 

    https://svn.opentripplanner.org/releases/current



Easiest way to build a graph and get the web ui up and running is the following:

 1. cd c:\ (root directory -- or cd / for our unix friends)



 2. download https://svn.opentripplanner.org/releases/current.zip (large 90M file) to the c:/ directory

    unzip current.zip



    -- ALTERNATIVELY, for those with an Tortise SVN or some other Subversion code repository client --



    svn co https://svn.opentripplanner.org/releases/current otp

    

 3. cd c:\otp



 4. bin\build-graph.bat (will take about 7 minutes, especially to download OSM data)



 5. bin\start-server.bat



 6. open http://localhost:8080/opentripplanner-webapp/index.html?fromPlace=45.525232023431,-122.67736035431&toPlace=45.508359727335,-122.64882966437&time=1:00%20pm&submit



NOTE: 