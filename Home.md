<img src="https://github.com/openplans/OpenTripPlanner/wiki/Demos/screenshot_small.png" align=right />

## OpenTripPlanner

**OpenTripPlanner** (OTP) is an open source multi-modal trip planner, which runs on Linux, Windows, or potentially any platform with a Java virtual machine. OTP is released under the [LGPL](http://www.gnu.org/licenses/lgpl-3.0.txt). As of Fall 2011, the code is under active development, with a variety of [working demos](https://github.com/openplans/OpenTripPlanner/wiki/Demos) from around the world.

_(Looking for information on OpenTripPlanner for your agency?  Then visit [OpenTripPlanner.com](http://opentripplanner.com/))._

**Latest Project Updates:**

 * The [Portland Regional Trip Planner](http://rtp.trimet.org) launched October 15! Read [more about the project](https://github.com/openplans/OpenTripPlanner/wiki/October-2011-TriMet-Beta-Launch), and see also TriMet's 2009-2011 [OTP Final Report](https://github.com/openplans/OpenTripPlanner/wiki/Reports/OTP%20Final%20Report%20-%20Metro%202009-2011%20RTO%20Grant.pdf).

 * Please join us for a [Follow-Up Webinar](https://github.com/openplans/OpenTripPlanner/wiki/October-26-2011-Webinar) on October 26 to discuss the Portland RTP launch, progress since the July workshop, and future project directions.
 
 * For project priorities during Q3 2011, see the [Three-Month Roadmap](https://docs.google.com/document/pub?id=1ZeH4VNLfh-GnDNznpR6UYj9EyEgohVCIEJh35QwjS40)

 * See schedule/notes for our [[Weekly Check-In Discussions]], held Thursdays at 1:30pm EDT (13:30 GMT-4) 

 * For information about the OTP Workshop held in Portland, OR on July 13-15, 2011, see [[2011 OTP Workshop]]


## Status

[OpenTripPlanner](https://github.com/openplans/OpenTripPlanner/wiki/About) is presently at **version 0.4.2**.

The software currently:

 * Plans multi-modal walking, biking and transit trips
 * Takes travel time, road type/safety, and elevation data into account when planning bike trips, and provides an interface for customizing the weighting of these three factors
 * Shows graphical elevation profiles for bike trips
 * Imports data from GTFS, shapefiles, OpenStreetMap and the National Elevation Dataset
 * Plans trips in about 100ms in a moderate sized city
 * Exposes a RESTful API (XML and JSON), which other apps or front-ends can build on

See the [Milestones](https://github.com/openplans/OpenTripPlanner/issues/milestones) page for more information on what's next.  

## Demos

See the OTP [NYC demo](http://demo.opentripplanner.org), plus other [working demos](https://github.com/openplans/OpenTripPlanner/wiki/Demos) of OTP. 

## Download

http://maps5.trimet.org/otp-dev/otp.zip  (90 megs)

Please see the following tutorials:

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
 * [FAQ](http://github.com/openplans/OpenTripPlanner/FrequentlyAskedQuestions)
 * Mailing lists:
     - [Developer discussion list](http://groups.google.com/group/opentripplanner-dev)
     - [User discussion list](http://groups.google.com/group/opentripplanner-users)
 * IRC channel:
     - `#opentripplanner` on Freenode
     - You can connect using your favorite IRC client or [chat through the web](http://webchat.freenode.net/?channels=opentripplanner) (just enter a username and click *Connect*)
     - Check out and contribute to [future ideas for the software](http://opentripplanner.org/wiki/Ideas)
 * [[RoutingBibliography]] articles that have informed development of the OTP routing engine.
 * [[AnalyticsBibliography]] articles on non-passenger-facing applications of multi-modal routing engines (including OTP) in urban planning, public policy, and the social sciences. 

## Contact Info

Send questions and comments to the [user mailing list](http://groups.google.com/group/opentripplanner-users).  

Chat with us via IRC on Freenode channel `#opentripplanner` or [chat through the web](http://webchat.freenode.net/?channels=opentripplanner) 


## Stakeholders and User Information

 * [OpenTripplanner.com](http://opentripplanner.com/) has information for agencies, live demos, and details on commercial support for OTP.
 * [OpenTripPlanner mailing list](http://groups.google.com/group/opentripplanner-users) (for getting help with and discussing the software)
 * [Frequently asked questions (FAQ)](https://github.com/openplans/OpenTripPlanner/wiki/FrequentlyAskedQuestions) (what is a trip planner?  who's behind this?)
 * [Phase One project plan](https://github.com/openplans/OpenTripPlanner/wiki/ProjectPlan)
 * [Kick-off workshop](https://github.com/openplans/OpenTripPlanner/wiki/kick-off-workshop) (notes from the workshop that launched this project)


## About

The project began a collaborative effort among [TriMet](http://trimet.org), [OpenPlans](http://openplans.org), and the developers of [FivePoints](http://fpdev.org/), [OneBusAway](http://onebusaway.org/) and [Graphserver](http://bmander.github.com/graphserver/), and has since grown to encompass a global community of users and developers. More information on OTP's origins is available at the [Project History](https://github.com/openplans/OpenTripPlanner/wiki/Project-History) page.
