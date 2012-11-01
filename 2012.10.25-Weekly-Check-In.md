  * 13:31 &lt;demory&gt; hello everyone
  * 13:31 &lt;demory&gt; shall we get started?
  * 13:32 -!- janinge [~janinge@84.48.88.26] has quit [Read error: Connection reset by peer]
  * 13:33 &lt;novalis_dt&gt; sure
  * 13:33 &lt;demory&gt; ok
  * 13:33 -!- janinge [~janinge@84.48.88.26] has joined #opentripplanner
  * 13:33 &lt;demory&gt; my update: mainly working through various graph-specific issues with the North American API endpoint. Also wrapping up the Analyst IDEA grant app
  * 13:33 &lt;novalis_dt&gt; I've been working on misc OTP bugs.  I wanted to get working on that bike bug from Portland, but when I went to compare routes, TriMet's test instances were down.  I haven't checked if they're back up yet, since other bugs have come in
  * 13:35 -!- janinge [~janinge@84.48.88.26] has quit [Read error: Connection reset by peer]
  * 13:35 -!- janinge [~janinge@26.84-48-88.nextgentel.com] has joined #opentripplanner
  * 13:35 &lt;novalis_dt&gt; Matt Conway, who isn't here right now, also merged his cars branch
  * 13:36 &lt;novalis_dt&gt; Which is a great start.
  * 13:36 &lt;novalis_dt&gt; I made some updates related to that.
  * 13:36 &lt;eshon&gt; kpw & angle: will there be a basic geocoded for manila gtfs?  http://nominatim.openstreetmap.org/search.php?q=central+terminal%2C+manila&viewbox=120.88%2C14.66%2C121.09%2C14.53 
  * 13:36 &lt;eshon&gt; aogle
  * 13:36 &lt;eshon&gt; geocoder*
  * 13:38 &lt;novalis_dt&gt; abyrd, what have you been up to?
  * 13:38 &lt;kpw_&gt; eshon, for the gtfs?
  * 13:39 &lt;eshon&gt; yeah for the UI
  * 13:39 &lt;kpw_&gt; in the editor? no i don't think there's a role for a geocoder as i understand it
  * 13:40 &lt;abyrd&gt; making the way analyst gets results from spts  more modular
  * 13:40 &lt;eshon&gt; i'm worried about their comment that ppl aren't used to maps there… ok metro manila is pretty big, so many pieced together cities
  * 13:41 &lt;demory&gt; novalis_dt, regarding your raptor question earlier: so, all of the graphs on the endpoint were built w/ raptor enabled, but i forgot the part in app-context on the main OTP server
  * 13:41 &lt;demory&gt; so i guess that means raptor is not currently enabled
  * 13:41 &lt;demory&gt; but that's an easy fix
  * 13:41 &lt;novalis_dt&gt; demory, OK, thanks for letting me know
  * 13:42 &lt;demory&gt; it does require rebooting tomcat though. abyrd, will 0.9 automatically load all of the graphs in /var/otp/graphs? or do I have to do that manually?
  * 13:43 &lt;abyrd&gt; so we don't have to modify the source code to change between different result types, or to switch between removing initial wait and ignoring it
  * 13:44 &lt;abyrd&gt; demory, you can give it a list of graphs to auto-register
  * 13:44 &lt;abyrd&gt; in the spring configuration
  * 13:45 -!- jcassee [~jcassee@535261B8.cm-6-3b.dynamic.ziggo.nl] has joined #opentripplanner
  * 13:46 &lt;demory&gt; abyrd, ah, yes. (should've checked docs before asking)
  * 13:47 &lt;demory&gt; kpw, new NYC graph is building now
  * 13:47 &lt;demory&gt; (w/ tranfers fix enabled)
  * 13:47 &lt;abyrd&gt; demory, do you need auto-load-everything functionality?
  * 13:48 &lt;demory&gt; abyrd, that would be helpful for times like this
  * 13:48 &lt;demory&gt; where you want to restart an entire instance with 50 or so graphs loaded
  * 13:48 &lt;demory&gt; i'll probably end up writing a script to generate the config based on the directory contents
  * 13:49 &lt;abyrd&gt; so there's no other component of the system that knows which graphs have been placed on that particular server?
  * 13:50 &lt;abyrd&gt; It is of course possible to just scan the directory names, but we are using a general resource name instead of a file name as the base path
  * 13:50 &lt;demory&gt; well, there is actually, but on a different instance
  * 13:50 &lt;abyrd&gt; so it's messy to handle both cases
  * 13:51 &lt;abyrd&gt; though the only reason we're using a resource instead of a filesystem path is that someone wanted to run OTP on a hosting service that required everything to be inside the WAR
  * 13:51 &lt;abyrd&gt; which is not a typical way to work with OTP, I'd say
  * 13:52 &lt;demory&gt; i might as well write a "restart tomcat" action into the Deployer workflow, which passes over the list of graphs -- probably will come in handy again
  * 13:52 &lt;abyrd&gt; I could just make a separate simple resource graph service that will load graphs from inside a WAR
  * 13:52 &lt;demory&gt; so don't worry about changing anything in OTP for this
  * 13:53 &lt;kpw_&gt; demory, great! thanks
  * 13:55 &lt;demory&gt; FrankP, anything on your end?
  * 13:55 &lt;FrankP&gt; Hey David...yeah, last week, I see there was mention of a mobile ui...not immediately interested in that (although it's where I'd like to take the trimet map ui eventually).  I'm working to replace our current text trip planner, and all the ancillary tools around that.
  * 13:56 &lt;FrankP&gt; I've started to put stuff here.  http://opentransittools.com 
  * 13:57 &lt;FrankP&gt; System requirement on this end is python / pyramid.  Will work with OTP and gtfsdb.
  * 13:57 &lt;demory&gt; FrankP, right. let's chat about the UI. we're planning to resume work on the Leaflet based UI more intensely next month, hopefully having something ready for a 1.0 release
  * 13:58 &lt;FrankP&gt; Goal is May 2013 to be able to turn off current system for front-facing web stuff.  Other backend stuff needed.
  * 13:58 &lt;demory&gt; we should talk about how we can share common elements between the OpenLayers webapp and Leaflet
  * 13:59 &lt;demory&gt; e.g. the bike triangle, the elevation renderer
  * 13:59 &lt;demory&gt; perhaps some of the narrative generation code
  * 14:00 &lt;demory&gt; at some point soon i will probably create an "opentripplanner-webapp-leaflet" module and merge in the cibi.me/bikeplanner.org code
  * 14:01 &lt;demory&gt; mayeb we also have an "opentripplanner-webapp-common" module for those shared JS bits
  * 14:01 &lt;demory&gt; does that sound ok?
  * 14:02 &lt;FrankP&gt; Yeah, that sounds good David.  Might be able to use mvn to package up the common stuff...for TriMet map, I simply used the compressed .js output from mvn.  I could include two...
  * 14:03 &lt;FrankP&gt; One piece of the current .js code that I need for the text planner effort is the translations (En/Es) ... we'd talked years back about Portable Objects, and I'll work on that in my project.  But maybe the .js code might want to move to .po objects too.
  * 14:04 &lt;novalis_dt&gt; That would be awesome
  * 14:04 &lt;FrankP&gt; https://github.com/openplans/OpenTripPlanner/issues/261 
  * 14:05 &lt;demory&gt; ok. we haven't really tackled localization at all in the Leaflet UI
  * 14:06 &lt;demory&gt; but I'll assume the PO approach going forward
  * 14:09 &lt;demory&gt; alright, anything else for the check-in?
  * 14:09 &lt;novalis_dt&gt; nope
  * 14:09 &lt;FrankP&gt; Also looking forward to a refactor of the entire .js codebase.   backbone.js is something all the kids are talking about these days, so maybe a good rethink is in order.  (That said, I'm back to template generated html till May...with maybe just a bit of jQuery sprinkled in)