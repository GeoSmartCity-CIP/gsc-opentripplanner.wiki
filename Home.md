<img src="https://github.com/openplans/OpenTripPlanner/wiki/Home/otp_logo_wiki.png" align="right"/>

## OpenTripPlanner
_Note: this wiki is targeted primarily at the OTP development community. For general information about the project, please visit [**opentripplanner.com**](http://www.opentripplanner.com)_

**OpenTripPlanner** (OTP) is an open source multi-modal trip planner, which runs on Linux, Windows, or potentially any platform with a Java virtual machine. OTP is released under the [LGPL](http://www.gnu.org/licenses/lgpl-3.0.txt). As of Spring 2013, the code is under active development, with a variety of [working demos](https://github.com/openplans/OpenTripPlanner/wiki/Demos) from around the world.

**Latest Project Updates:**

 * Portland's TriMet relaunched its [official trip planner](http://ride.trimet.org), now powered by OTP, on August 6, 2012, following a successful 10-month beta run. Read [more about the project](https://github.com/openplans/OpenTripPlanner/wiki/Portland-Regional-Trip-Planner), and see also TriMet's 2009-2011 [OTP Final Report](https://github.com/openplans/OpenTripPlanner/wiki/Reports/OTP%20Final%20Report%20-%20Metro%202009-2011%20RTO%20Grant.pdf).

 * [BikePlanner.org](http://bikeplanner.org) and [CiBi.me](http://cibi.me) launch in Washington DC and New York City, respectively, showcasing OTP's support for real-time [[bike rental]] trip planning as well as a new mobile-friendly, [Leaflet](http://leaflet.cloudmade.com/)-based UI.

 * See schedule/notes for our [[Weekly Check-In Discussions]], held Thursdays at 1:30pm EDT (13:30 GMT-4) 

 * For information about the OTP Workshop held in Portland, OR on July 13-15, 2011, see [[2011 OTP Workshop]]


## Status

[[OpenTripPlanner|About]] is presently at **version 0.9**. (see [[changelog]])

The software currently:

 * Plans multi-modal walking, wheelchair, biking and transit trips
 * Takes travel time, road type/safety, and elevation data into account when planning bike trips, and provides an interface for customizing the weighting of these three factors
 * Shows graphical elevation profiles for bike trips
 * Imports data from GTFS, shapefiles, OpenStreetMap and the National Elevation Dataset
 * Plans trips in about 100ms in a moderate sized city
 * Exposes a RESTful API (XML and JSON), which other apps or front-ends can build on
 * Supports [[GTFS-Realtime]] for service changes and alerts
 * Supports [[Bike rental]] 
 * Has experimental support for [[Raptor]]

See the [Milestones](https://github.com/openplans/OpenTripPlanner/issues/milestones) page for more information on what's next.  

See [[PerformanceNYC]] for performance characteristics in a larger metropolitan area with extensive transit coverage.

## OTP Test Drive

Users and developers who want to try out OTP without building the project or installing a servlet container may use the following self-contained packages:

* Bleeding edge build: http://maps5.trimet.org/otp-dev/otp.zip  (90 megs)
* Release build: 

*Note*: The above zip files combine a pre-built copy of OTP with a small servlet container called [Winstone](http://winstone.sourceforge.net/). In a production trip planning system, OTP is typically deployed as a plugin ("servlet") in a server like Tomcat (see architecture notes below). Developers and more advanced users may want to simply build OTP from source and deploy the resulting WAR files to such a server.

The following tutorials will help you experiment with the above pre-built zip files:

 * [2 minute introduction](https://github.com/openplans/OpenTripPlanner/wiki/TwoMinutes)
 * [5 minute detailed dive-in](https://github.com/openplans/OpenTripPlanner/wiki/FiveMinutes)
 * [Available web app language translations](https://github.com/openplans/OpenTripPlanner/wiki/Translation)


## Code Repository

To browse the source online visit https://github.com/openplans/OpenTripPlanner.

To create a local copy of the repository, use the following command:

`$ git clone git://github.com/openplans/OpenTripPlanner.git`


## Developer Information

 * [Installation instructions](https://github.com/openplans/OpenTripPlanner/wiki/Install) (how to get a development environment set up)
 * [Developers Guide](https://github.com/openplans/OpenTripPlanner/wiki/DevelopersGuide) (code conventions, how to submit patches, etc)
 * [RESTful API Documentation](http://www.opentripplanner.org/apidoc)
 * [[Tutorials]] (complete list of development tutorials)
 * [FAQ](https://github.com/openplans/OpenTripPlanner/wiki/FrequentlyAskedQuestions)
 * Mailing lists:
     - [Developer discussion list](http://groups.google.com/group/opentripplanner-dev)
     - [User discussion list](http://groups.google.com/group/opentripplanner-users)
 * IRC channel:
     - `#opentripplanner` on Freenode
     - You can connect using your favorite IRC client or [chat through the web](http://webchat.freenode.net/?channels=opentripplanner) (just enter a username and click *Connect*)
     - Check out and contribute to [future ideas for the software](http://opentripplanner.org/wiki/Ideas)
 * [[RoutingBibliography]] articles that have informed development of the OTP routing engine.
 * [[AnalyticsBibliography]] articles on non-passenger-facing applications of multi-modal routing engines (including OTP) in urban planning, public policy, and the social sciences.
 * Discussion/details of other [[complex issues|ComplexIssues]] and proposals requiring more space than a single ticket.
 

## Contact Info

Send questions and comments to the [user mailing list](http://groups.google.com/group/opentripplanner-users).  

Chat with us via IRC on Freenode channel `#opentripplanner` or [chat through the web](http://webchat.freenode.net/?channels=opentripplanner) 


## Stakeholders and User Information

 * [OpenTripPlanner.com](http://opentripplanner.com/) has information for agencies, live demos, and details on commercial support for OTP.
 * [OpenTripPlanner mailing list](http://groups.google.com/group/opentripplanner-users) (for getting help with and discussing the software)
 * [Frequently asked questions (FAQ)](https://github.com/openplans/OpenTripPlanner/wiki/FrequentlyAskedQuestions) (what is a trip planner?  who's behind this?)
 * [Phase One project plan](https://github.com/openplans/OpenTripPlanner/wiki/ProjectPlan)
 * [Kick-off workshop](https://github.com/openplans/OpenTripPlanner/wiki/kick-off-workshop) (notes from the workshop that launched this project)


## About

The project began a collaborative effort among [TriMet](http://trimet.org), [OpenPlans](http://openplans.org), and the developers of [FivePoints](http://fpdev.org/), [OneBusAway](https://github.com/OneBusAway/onebusaway/wiki) and [Graphserver](http://bmander.github.com/graphserver/), and has since grown to encompass a global community of users and developers. More information on OTP's origins is available at the [Project History](https://github.com/openplans/OpenTripPlanner/wiki/Project-History) page.