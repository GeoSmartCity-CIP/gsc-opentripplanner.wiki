  * 13:31 &lt;demory&gt; hey folks, should we do a quick check in?
  * 13:32 &lt;demory&gt; ^ FrankP grant_h mattwigway abyrd
  * 13:32 &lt;mattwigway&gt; sounds good
  * 13:33 &lt;FrankP&gt; hey demory...up.
  * 13:33 &lt;FrankP&gt; yup.
  * 13:33 &lt;demory&gt; hey
  * 13:33 &lt;demory&gt; so, i've been working thru various items we discussed last week for the calltaker and field trip modules
  * 13:34 &lt;demory&gt; should have a new update ready for use by early next week
  * 13:35 &lt;demory&gt; that will include the online request form for calltakers, the mailables manager, etc.
  * 13:35 &lt;demory&gt; abyrd, you around? i see there's been some progress on the routing bugs too
  * 13:37 &lt;demory&gt; guess he's not around
  * 13:37 &lt;demory&gt; FrankP, anything to report on your end?
  * 13:39 &lt;abyrd&gt; by demory
  * 13:39 &lt;abyrd&gt; *hi
  * 13:39 &lt;demory&gt; hey abyrd
  * 13:40 &lt;abyrd&gt; apparently my irc notifications are not working... again
  * 13:41 &lt;abyrd&gt; I worked through many of the routing bugs last week, comments are in the tickets
  * 13:42 &lt;abyrd&gt; in sum, a few nasty bugs coupled with OSM data errors
  * 13:42 &lt;demory&gt; yeah
  * 13:42 &lt;demory&gt; FrankP, how do the tests look w/ the latest code?
  * 13:43 &lt;abyrd&gt; FrankP sent me a link to a bunch of failing tests, but I think I know the reasons for those
  * 13:43 &lt;demory&gt; ok
  * 13:43 &lt;abyrd&gt; need to make the heuristic code symmetric but that's coupled with another refactor I'm doing
  * 13:43 &lt;FrankP&gt; tests are all passing now...haven't had time to dig in and verify / close bugs.  the only tests not passing are preferred transfers
  * 13:43 &lt;abyrd&gt; oh great, good to know
  * 13:43 &lt;abyrd&gt; take your time on the tickets, I'm still tying up loose ends
  * 13:44 &lt;FrankP&gt; http://maps5.trimet.org/otp_osm_report.html 
  * 13:44 &lt;abyrd&gt; this week I got started trying to embed jetty in OTP
  * 13:44 &lt;mattwigway&gt; I thought you were embedding grizzly?
  * 13:44 &lt;abyrd&gt; after really studying up on the details of the Java EE server and Servlet/JSP specs it is obvious that they are truly overkill for what we are doing
  * 13:45 &lt;abyrd&gt; mattwigway, well I started with jetty since it aims to be an embeddable servlet container but quickly realized we don't even use most of the servlet spec
  * 13:45 &lt;abyrd&gt; yeah, you can just connect Grizzly straight to Jersey... bypassing the servlet container stuff entirely
  * 13:46 &lt;abyrd&gt; so I'm continuing in that direction
  * 13:46 &lt;abyrd&gt; we have a bunch of new devs starting with otp and the servlet/spring etc. learning curve is a major barrier
  * 13:47 &lt;FrankP&gt; hey andrew ... will we still be packaging things into a .war?  (thanks btw for all the bug fixes ... hopefully done there, at least after preferred transfers)
  * 13:47 &lt;abyrd&gt; FrankP, yes we'd still provide a WAR for legacy systems
  * 13:48 &lt;abyrd&gt; basically all the OTP functionality would be in a JAR, and there would be a couple of different modules that are thin wrappers around that main module
  * 13:48 &lt;abyrd&gt; one is a WAR, another is a runnable JAR
  * 13:48 &lt;abyrd&gt; you can combine the two but fancy tricks with Maven are unreliable/brittle
  * 13:49 &lt;mattwigway&gt; was there a decision on whether to hang on to maven?
  * 13:49 &lt;abyrd&gt; ideally the standalone jar would do both server and graph building to avoid duplicated dependencies
  * 13:49 &lt;abyrd&gt; mattwigway, I talked at length about this with other developers
  * 13:49 &lt;FrankP&gt; Cool...I have to say (after working with python / buildout / virtualenv / etc...), there is nothing better than dropping a .war file into the webapp directory.
  * 13:50 &lt;abyrd&gt; maven dependency management is quite convenient, and I think we shouldn't toss it out wholesale without trying to sidestep our specific problems
  * 13:50 &lt;abyrd&gt; so I want to move toward using Maven in a completely standard way: just dependency management, compile, and package
  * 13:51 &lt;abyrd&gt; by making OTP self-contained, the integration tests can just become another module of Junint tests
  * 13:51 &lt;abyrd&gt; no fancy downloading servlet containers from the internet, assembling custom WARs and starting them with shell commands
  * 13:52 &lt;abyrd&gt; somy goal is to have OTP running as a plain old java app from the command line soon, self contained, and even a single step graph-build/serve mode
  * 13:52 &lt;abyrd&gt; which would be phenomenal for tests and first-time users
  * 13:53 &lt;abyrd&gt; I reworked the OTP.zip build scripts and was about to trigger per-build deployments from the CI server but realized it was within reach to just make OTP a "normal" java JAR
  * 13:54 &lt;FrankP&gt; I actually delete the starting of tomcat (or whatever it is) from integration-test's .pom file...I just need a command line that builds the 3 .war files, then builds a graph (and I could do the graph building as a separate action outside of mvn...no problem there)
  * 13:54 &lt;abyrd&gt; by the way ci.opentripplanner.org is back up (but now located in France :)
  * 13:54 &lt;demory&gt; abyrd, so how would graph-builder configuration work for the self-contained java app? would there still be a spring config file to edit?
  * 13:55 &lt;abyrd&gt; FrankP, my goal is to get all the small unit test fixtures (GTFS/OSM) into the repo to make the build less brittle, and move all "big" GTFS/OSM operations to outside scripts.
  * 13:55 &lt;abyrd&gt; demory, in the short term yes
  * 13:56 &lt;abyrd&gt; as long as we're using spring. i want to phase out the heavyweight frameworks slowly, evaluating the advantages before making the final steps. the elimination order would be
  * 13:56 &lt;abyrd&gt; first external servlet container
  * 13:56 &lt;abyrd&gt; second user-facing spring config
  * 13:56 &lt;abyrd&gt; and fancy Maven actions
  * 13:57 &lt;abyrd&gt; last Spring itself (experimenting with Guice)
  * 13:58 &lt;demory&gt; how do you see GB config working post-Spring?
  * 13:58 &lt;abyrd&gt; demory, the way this would work is an in-memory graph service. You point OTP to a graph builder config, it builds the graph but does not (necessarily) serialize to disk, then starts up an OTP server and hands over the graph
  * 13:58 &lt;demory&gt; ah
  * 13:59 &lt;demory&gt; i've also been thinking about some kind of "quick-start" gb config utility that would perhaps run as a web service
  * 13:59 &lt;abyrd&gt; demory, pre-determined module order, maybe 1-2 alternate configurations for unusual cases (no OSM data)
  * 13:59 &lt;demory&gt; where you just point it to your gtfs, etc.
  * 13:59 &lt;abyrd&gt; point the graphbuilder to a directory full of files, or use a properties file to change a few parameters
  * 14:00 &lt;abyrd&gt; yeah I have long wanted to just make a 99th percentile graphbuilder configuration and let people just point it at a directory of GTFS and OSM files
  * 14:00 &lt;abyrd&gt; we can do that with the standalone OTP
  * 14:01 &lt;abyrd&gt; ...combine with some disk caching of graphs and you could start OTP every time by just pointing it at a graph builder config. it looks for the graph in disk cache, if no input files have been modified it just loads the graph
  * 14:01 &lt;abyrd&gt; if they have been modified it rebuilds
  * 14:01 &lt;abyrd&gt; not everyone needs that and i'm not sure it's worth the complexity but it's an option
  * 14:02 &lt;demory&gt; yeah
  * 14:02 &lt;abyrd&gt; but starting up without a servlet container and without a separate graph builder step would save us loads of pain
  * 14:02 &lt;abyrd&gt; let alone new users
  * 14:02 &lt;abyrd&gt; imagine not even having to integrate tomcat with eclipse
  * 14:02 &lt;demory&gt; yeah, sounds good. also, what about config options that currently go in app-context -- gtfs-RT feeds, etc?
  * 14:02 &lt;abyrd&gt; directly starting OTP as a daemon on startup
  * 14:03 &lt;abyrd&gt; (see jenkins' /etc/init.d/jenkins )
  * 14:04 &lt;abyrd&gt; demory, usually there is "one right way" to set these things up. so we'd just have a couple of main profiles, and load the appropriate context for the profile
  * 14:04 &lt;abyrd&gt; I think most of the relevant config could fit in a 1-page properties file
  * 14:04 &lt;abyrd&gt; if not 2-3 lines
  * 14:05 &lt;demory&gt; ok
  * 14:05 &lt;abyrd&gt; anyway, none of this precludes the "old approach"
  * 14:05 &lt;mattwigway&gt; what about additional custom graphbuilders (e.g. shapefile?)
  * 14:06 &lt;abyrd&gt; mattwigway, presumably if you put a shapefile in the directory it will be loaded
  * 14:06 &lt;mattwigway&gt; but what if tomorrow I write a TIGER/Line loader?
  * 14:06 &lt;mattwigway&gt; also, shapefiles require schema specification
  * 14:06 &lt;abyrd&gt; OTP will remain perfectly modular
  * 14:07 &lt;abyrd&gt; I'm talking about making it usable for 99% of new users and usual use cases
  * 14:07 &lt;abyrd&gt; when you want to do something custom, you just do it the same way you do now: modify the code
  * 14:07 &lt;abyrd&gt; but I want it to work as a pre-packaged JAR for almost everyone, out of the box
  * 14:08 &lt;mattwigway&gt; I totally agree on that.
  * 14:08 &lt;abyrd&gt; if you want to plug the modules together differently, you can just change the injection code / XML (depending on which framework you use)
  * 14:09 &lt;abyrd&gt; generally the people writing TIGER/Line import modules would also be comfortable adding a line to a Guice module :)
  * 14:09 &lt;mattwigway&gt; that seems fair :)
  * 14:10 &lt;abyrd&gt; I just think there's an obvious massive improvement to be made here for the majority of users/developers, which doesn't break any legacy systems
  * 14:10 &lt;abyrd&gt; so I'm going to attack that first and we can evaluate response to that change
  * 14:11 &lt;abyrd&gt; BTW  I want to do some housecleaning in the repo... is anyone still using api-extended or can we remove it?
  * 14:12 &lt;abyrd&gt; and I think we should agree on a naming scheme for modules that clarifies the distinction between clients, servers, and libraries
  * 14:12 &lt;abyrd&gt; the term "webapp" means too many different things
  * 14:14 &lt;demory&gt; abyrd, api-extended is the old system map module, right?
  * 14:14 &lt;demory&gt; old, as in, not touched in ~3 years
  * 14:15 &lt;demory&gt; i have some thoughts about system mapping but it will be completely different from that
  * 14:15 &lt;demory&gt; so i have so problem w/ it going away
  * 14:16 &lt;abyrd&gt; demory, system mapping is definitely a good thing but yes the api-extended is in disuse at this point
  * 14:17 &lt;abyrd&gt; and I have to wonder how many people spend time attempting to deploy it to their servers (like I did at first)
  * 14:18 &lt;abyrd&gt; it will still be available in the old releases and branches
  * 14:18 &lt;demory&gt; right
  * 14:18 &lt;demory&gt; also, i agree about the confusing usage of "webapp"
  * 14:19 &lt;demory&gt; could otp-api-webapp just be otp-api?
  * 14:19 &lt;abyrd&gt; As long as we're speculatively reinventing the world, I also find the opentripplanner- prefixes excessive
  * 14:19 &lt;demory&gt; and maybe use "frontend" or "ui" in naming the front-end modules instead of "webapp"
  * 14:20 &lt;abyrd&gt; otp- would make for a heck of a lot less typing and fit into widgets/file listings better
  * 14:20 &lt;abyrd&gt; and we have the org.opentripplanner scope to prevent collisions with the other OTPs of the world.
  * 14:20 &lt;abyrd&gt; demory, what about just client/server?
  * 14:21 &lt;mattwigway&gt; do we need any prefix at all then?
  * 14:21 &lt;abyrd&gt; I think we'd have otp-api-grizzly and otp-api-war
  * 14:21 &lt;abyrd&gt; mattwigway, I was wondering that myself
  * 14:21 &lt;abyrd&gt; let's check what the maven convention is
  * 14:21 &lt;mattwigway&gt; I guess having server.war would be bad if there are multiple projects running on a single tomcat instance
  * 14:22 &lt;demory&gt; yeah, keeping the otp- prefix could be helpful for that situation
  * 14:22 &lt;abyrd&gt; mattwigway, certainly but I don't know if the war name is necessarily just the subproject artifact name
  * 14:22 &lt;abyrd&gt; let's look into that
  * 14:24 &lt;demory&gt; abyrd, i like "client" for the front-end implementations
  * 14:24 &lt;abyrd&gt; mattwigway, looks like the convention is to include the parent package name in the submodules
  * 14:24 &lt;demory&gt; e.g. otp-leaflet-client, otp-openlayers-client, etc.
  * 14:24 &lt;abyrd&gt; but in our case I see no harm in shortening it to OTP
  * 14:24 &lt;abyrd&gt; going to find a precedent before actually changing it though
  * 14:25 &lt;abyrd&gt; demory, yes agreed
  * 14:25 &lt;demory&gt; so would otp-server be the api module?
  * 14:25 &lt;abyrd&gt; I think there would be several otp-server modules just like there are several otp-client modules
  * 14:25 &lt;demory&gt; yeah
  * 14:26 &lt;abyrd&gt; I was calling them otp-grizzly-api before
  * 14:26 &lt;abyrd&gt; but they could also be otp-grizzly-api-server
  * 14:26 &lt;abyrd&gt; but does it even make sense to call it an "api server"?
  * 14:26 &lt;abyrd&gt; I mean, an API is just a standard you use to talk to a server
  * 14:26 &lt;mattwigway&gt; API is perhaps better; for instance I think the Thrift API is better called an API than a server.
  * 14:27 &lt;abyrd&gt; mattwigway, it depends on interpretation... my main goal is to have a coherent use of terminology
  * 14:28 &lt;abyrd&gt; a module is a server if it loads its own graphs and routing code, its own protocol handling layers
  * 14:28 &lt;abyrd&gt; a module called something-api sounds like a plugin to a server that provides an API
  * 14:29 &lt;abyrd&gt; (which incidentally we will eventually want to implement -- just one OTP server with pluggable protocol modules for REST, Thrift, Protobuf, whatever)
  * 14:29 &lt;abyrd&gt; ^ the above interpretation is in no way definitive, I was just giving a possible distinction between the terms server and api
  * 14:32 &lt;mattwigway&gt; on another topic, abyrd, I'm curious if there are plans to expand batch analyst beyond location-based measures?
  * 14:32 &lt;abyrd&gt; "If you intend for it to be used externally, remember the module = artifact ID = filename (in best practice), so it needs to be recognisable (maven-model-2.0.jar is clear, model-2.0.jar is not)."
  * 14:32 &lt;abyrd&gt; http://stackoverflow.com/questions/3509690/what-are-best-practices-for-maven-modules-naming 
  * 14:33 &lt;abyrd&gt; "'Internal' modules may omit it for brevity"
  * 14:33 &lt;abyrd&gt; so the otp- prefix should do the job
  * 14:33 &lt;abyrd&gt; mattwigway, thanks for bringing that back up.
  * 14:34 &lt;abyrd&gt; I will respond to your mailing list email this evening
  * 14:34 &lt;mattwigway&gt; Well, the balancing-factors model is not really possible with the data I have anyhow, so I wouldn't worry too much about that specifically
  * 14:34 &lt;abyrd&gt; balancing factors are extremely interesting as indicators
  * 14:35 &lt;abyrd&gt; their main disadvantage being that they have no identifiable units
  * 14:35 &lt;mattwigway&gt; but I'm just thinking that many people are using schedule/time-space models now and in OTP we have a unique multimodal engine
  * 14:35 &lt;mattwigway&gt; for implementing logit models or time-space models, for example
  * 14:35 &lt;abyrd&gt; but are good for relative comparisons, which is exactly what we want to do with service/infastructure changes and impact analysis
  * 14:36 &lt;mattwigway&gt; right, well, most of the more academic/newer models have no units (even the gravity model)
  * 14:36 &lt;abyrd&gt; whether or not you want to do balancing factors, they bring up a need for pre-computing an entire distance matrix as an input to a second phase
  * 14:36 &lt;abyrd&gt; lots of people need this for other projects
  * 14:37 &lt;mattwigway&gt; And time-space requires even more data
  * 14:37 &lt;abyrd&gt; we need both types of indicators: relative/unitless for comparative work, and simple clear indicators like cumulative accessibility for communications/consultation/activism purposes
  * 14:38 &lt;abyrd&gt; mattwigway, lots of interesting things to try here. Can you list them on one of the wiki pages, then let's pick one specific option and try to do an implementation/study.
  * 14:39 &lt;abyrd&gt; But we'll have to pick one specific thing beyond cumulative accessibility lest we get overwhelmed with all the options
  * 14:40 &lt;mattwigway&gt; I was trying to think of a way to implement an abstract framework that would then allow us to implement other things one-by-one
  * 14:40 &lt;mattwigway&gt; because we don't want to have to restructure everything later on
  * 14:41 &lt;abyrd&gt; sounds like a good idea
  * 14:41 &lt;abyrd&gt; let me know if you want to discuss some time, or feel free to add speculative pages to the wiki
  * 14:42 &lt;mattwigway&gt; I'm pretty buried right now, but maybe sometime next month?
  * 14:42 &lt;abyrd&gt; yeah no hurry, there are plenty of other things to work on
  * 14:42 &lt;abyrd&gt; well, anything else for the check-in?
  * 14:43 &lt;abyrd&gt; I will archive this discussion on the wiki
  * 14:43 &lt;demory&gt; hey, sorry, had to step away quickly
  * 14:44 &lt;abyrd&gt; np
  * 14:44 &lt;demory&gt; abyrd, i actually have a backlog of these check-ins i've been meaning to upload to the wiki
  * 14:44 &lt;demory&gt; i'll do that now
  * 14:44 &lt;abyrd&gt; oh good
  * 14:44 &lt;demory&gt; including this one
  * 14:44 &lt;abyrd&gt; thanks
