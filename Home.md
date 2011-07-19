# OpenTripPlanner

An issue-tracker and wiki for [OpenTripPlanner](https://github.com/openplans/OpenTripPlanner/wiki/About), an **open source multi-modal trip planner** released under the [LGPL](http://www.gnu.org/licenses/lgpl-3.0.txt). The project is a collaborative effort among [TriMet](http://trimet.org), [The Open Planning Project](http://openplans.org), and the developers of [FivePoints](http://fpdev.org/), [OneBusAway](http://onebusaway.org/), [Graphserver](http://graphserver.sourceforge.net/), and [byCycle](http://project.bycycle.org/). **[Learn more](https://github.com/openplans/OpenTripPlanner/wiki/About)**

## Status

[OpenTripPlanner](https://github.com/openplans/OpenTripPlanner/wiki/About) is presently at version 0.2.  It can plan trips via bicycle, walking, and public transit.  It can plan wheelchair accessible trips.  It takes into account elevation, transit mode preferences, and maximum walking distances, as well as bicycle safety features (bike lanes) where available.  Transit data comes from GTFS, and street data can come from [OpenStreetMap](http://www.openstreetmap.org) or ESRI Shapefiles. It plans trips in a medium-sized city in under 100 milliseconds. The back-end exposes a RESTful API that supports both JSON and XML responses. And it's got a whiz-bang front-end featuring a slippy map.



Please see the [Roadmap](http://www.opentripplanner.org/roadmap) to see what's next.  



We're presently applying to Google Summer Of Code 2010, and we have a list of [[Ideas]] for projects.

## Documentation

Most details about this project will be recorded here:



 * [About OpenTripPlanner](https://github.com/openplans/OpenTripPlanner/wiki/About)

 * [Project decision-making and voting](https://github.com/openplans/OpenTripPlanner/wiki/DecisionMaking)

 * [Draft project scope and plan](https://github.com/openplans/OpenTripPlanner/wiki/ProjectPlan)

 * [Kick-off workshop, July 15-17, 2009](https://github.com/openplans/OpenTripPlanner/wiki/kick-off-workshop)

 * [Branding](https://github.com/openplans/OpenTripPlanner/wiki/OpenTripPlanner)



 * [Installation instructions](https://github.com/openplans/OpenTripPlanner/wiki/Install)

 * [Developers Guide](https://github.com/openplans/OpenTripPlanner/wiki/DevelopersGuide)

 * [Draft API](https://github.com/openplans/OpenTripPlanner/wiki/API)

 * [[Tutorials]]

 * [[Demos]]

## Project Communication

Stay in touch with this project using the following mailing lists:



 * [Developer discussion list](http://groups.google.com/group/opentripplanner-dev).  The development mailing list (though general project questions/inquiries are also welcome).

 * [SVN commit list](http://groups.google.com/group/opentripplanner-commits). So you can get an email every time code is checked into the repository, if you're into that kind of thing.

 * [Build status list](http://groups.google.com/group/opentripplanner-buildbot). So you can get an email every time [the build](http://hb.opentripplanner.org) fails.



You can also join our IRC channel, `#opentripplanner`, on Freenode. You can connect using your favorite IRC client or [chat through the web](http://webchat.freenode.net/?channels=opentripplanner) (just enter a username and click *Connect*).



We also have technical [conference calls](https://github.com/openplans/OpenTripPlanner/wiki/meetings) every Friday afternoon.



See the DevelopersGuide for information on how to submit patches.

## Code

[Browse the source](source:) or check out the code via Subversion:

svn co https://svn.opentripplanner.org/trunk opentripplanner

## Associated and contributing projects

Additionally, the project aims to collaborate with the following existing open source transit/routing projects (among others):

### [FivePoints](http://fpdev.org/)

 * [code](http://code.google.com/p/fivepoints/source/checkout)

 * [development wiki](http://wiki.fpdev.org/Main_Page)

 * [mailing list](http://groups.google.com/group/fp-developers)

 * [demo](http://new.atltransit.com/)

 * [architectural diagram](attachment:fivepoints_arch.jpg)

### [Graphserver](http://graphserver.sourceforge.net/)

 * [code](http://github.com/bmander/graphserver/tree/master)

 * [mailing list](http://groups.google.com/group/graphserver/)

 * [demo](http://myttc.ca/)

 * [architectural diagram](attachment:graphserver_arch.jpg)

### [One Bus Away](http://onebusaway.org/)

 * [code](http://code.google.com/p/onebusaway/source/checkout)

 * [wiki](http://code.google.com/p/onebusaway/w/list)

 * [blog](http://onebusaway.blogspot.com/)

 * [demo](http://onebusaway.org)

 * [architectural diagram](attachment:onebusaway_arch.jpg) and [description](http://code.google.com/p/onebusaway/wiki/HighLevelArchitecture)

### [byCycle](http://project.bycycle.org)

 * [code](http://project.bycycle.org/browser)

 * [wiki](http://project.bycycle.org/wiki)

 * [blog](http://blog.bycycle.org/)

 * [demo](http://bycycle.org/)

### [TriMet's existing trip planner](http://ride.trimet.org/)

 * [architectural diagram](attachment:trimet_arch1.jpg)