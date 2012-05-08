The OTP project has primarily been focused on conventional web-based trip planning services, but its multi-modal routing engine supporting open data formats has many other non-passenger-facing applications ranging from research on land use / transportation interactions to data-driven regional transportation planning. See http://analyst.opentripplanner.org/ for more information and a live demo of these capabilities.

The OpenTripPlanner Analyst extension was previously an external module, but has been merged into the main OTP project (May 2012). This has several advantages: setup is simpler, as there are less issues keeping dependencies in sync, and only one server needs to be configured to handle both trip planning and Analyst queries. A single graph is shared by both services, potentially halving memory use.

In order to try out OTP Analyst, you must first [build a graph](GraphBuilder) and set up the opentripplanner-api-webapp module just as you would for normal OTP use: first [configure](ConfiguringTheWebapp), then deploy it from within a development environment like [Eclipse](RunningTheWebappInEclipse) or directly in a servlet container like [Tomcat](RunningTheWebappInTomcat).

You will also need to deploy the opentripplanner-analyst-client module in your servlet container, then point your browser at http://localhost:8080/opentripplanner-analyst-client/ (or wherever you deployed it) to work with the travel time tile layers.

(To do: An explanation of the client itself once it assumes a more stable form...) 