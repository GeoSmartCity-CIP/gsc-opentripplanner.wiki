## Version 1.0-SNAPSHOT (branch master)
- Standalone JAR JS webapp path [http://localhost:8080/]
- Standalone JAR API base path [http://localhost:8080/otp/]
- Standalone JAR trip planner [http://localhost:8080/otp/routers/default/plan?...]
- GTFS index (stops, trips, routes, etc.) [http://localhost:8080/otp/routers/default/index/stops/] 
- Servlet container base path: *servlet WAR not yet implemented*
- API docs [http://docs.opentripplanner.org/apidoc/master/]

## Version 0.11 (branch 0.11.x)
This is the maintenance branch for release opentripplanner-0.11.0 from 24 March 2014. It is a multi-module Maven project and has several submodules which are described in the README.md in the root.

### Standalone deployment (running `otp-core/target/otp.jar` which contains all dependencies)
- Standalone JAR base path [http://localhost:8080/otp/]
- Standalone JAR trip planner [http://localhost:8080/otp/routers/default/plan?...]
- Standalone JAR GTFS index (agencies, stops, etc.) [http://localhost:8080/otp/routers/default/transit/agencyIds]

### Servlet container deployment 
Deploy `otp-core/target/otp.war` (the core API server, including dependencies) and usually `otp-leaflet-client/target/otp-leaflet-client.war` (the Javascript map-based trip planning UI) to a Java application server such as Tomcat.

- Servlet container base path [http://localhost:8080/opentripplanner-api-webapp/ws/]

- API docs [http://docs.opentripplanner.org/apidoc/0.11.0/]


## Version 0.10 (tag opentripplanner-0.10.0 or branch 0.10.x)
- Base path [http://localhost:8080/opentripplanner-api-webapp/ws/]
- API docs [http://docs.opentripplanner.org/apidoc/0.10.0/]

