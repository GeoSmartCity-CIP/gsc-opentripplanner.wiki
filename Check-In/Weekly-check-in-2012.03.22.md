  * 13:31 &lt;demory&gt; hello everyone
  * 13:31 &lt;grant_h&gt; hi
  * 13:31 &lt;andrewbyrd&gt; hi, what's up?
  * 13:32 &lt;andrewbyrd&gt; ah, meeting time. DST mismatch caught me again.
  * 13:32 &lt;demory&gt; oh, sorry!
  * 13:33 &lt;demory&gt; yeah, it's check in time
  * 13:33 &lt;demory&gt; i had my own DST mishap earlier this week..
  * 13:33 &lt;demory&gt; did you know Arizona does not recognize DST? fun fact of the day
  * 13:34 &lt;demory&gt; anyway let's get started, i think this is everyone (David T won't be joining us today)
  * 13:34 &lt;andrewbyrd&gt; not your fault! google calendar keeps track nicely, but the local time of the meeting is starting to be etched into my mind, and only changes for a couple of weeks at a time due to the offset
  * 13:34 &lt;andrewbyrd&gt; I think david turner is right about fighting to abolish DST.
  * 13:34 &lt;mele&gt; neither does Hawaii :)
  * 13:35 &lt;mattwigway&gt; I was getting used to leaving for school in the light :)
  * 13:35 &lt;demory&gt; yeah, thankfully my confusion w/ AZ meant I was an hour early -- better than the other way around!
  * 13:35 &lt;demory&gt; anyway, my update: still mostly focused on OTPSetup, working out some bugs and workflow/interface issues before we do an official announcement to the lists. Would like to do that by the weekend though!
  * 13:35 &lt;demory&gt; Also, I presented via web conference to the national RTAP (rural transit assistance program) conference in Scottsdale Tuesday.. they have an excel-based GTFS builder tool targeted a small tribal systems and the like. Lots of interest in OTP, though a common question had to do w/ support for deviated-route services and demand-response. Just something to be thinking aboug long term..
  * 13:36 &lt;demory&gt; that's it for me this week
  * 13:38 &lt;andrewbyrd&gt; I've also been helping with testing out these large multi-feed cases, resolving or at least annotating some data quality issues that have come up (eg repeated stop times, a bug in JTS).
  * 13:38 &lt;andrewbyrd&gt; we changed the default OTP map tile set
  * 13:38 &lt;demory&gt; yeah it looks a lot nicer
  * 13:39 &lt;demory&gt; see http://req-30.deployer.opentripplanner.org/ (an nyc area graph) 
  * 13:39 &lt;andrewbyrd&gt; working on the reusable spt request objects and seeing if that plays well with Guice servlet (&lt;-- analyst)
  * 13:39 &lt;demory&gt; so is that a free tileset? (or free to a certain usage limit?)
  * 13:39 &lt;kpw&gt; free to a usage limit
  * 13:40 &lt;kpw&gt; but i think we can include it in the default build, as folks won't be hitting the limit with their local apps
  * 13:40 &lt;mele&gt; I &lt;3 MapBox streets
  * 13:40 &lt;kpw&gt; plus there's no api key
  * 13:40 &lt;kpw&gt; mele, yeah! it's pretty great
  * 13:41 &lt;andrewbyrd&gt; they just provided the urls for their tile server in a howto on the site, and those URLs have no app key...
  * 13:41 &lt;andrewbyrd&gt; so basically each individual user's client is seen as a separate user I suppose
  * 13:41 &lt;kpw&gt; yep
  * 13:41 &lt;kpw&gt; that's my take
  * 13:41 &lt;kpw&gt; i think they'll figure the usage stuff out later
  * 13:41 &lt;demory&gt; i like the mapbox light tileset too -- could be very useful for analyst and system-map overlay apps
  * 13:42 &lt;kpw&gt; yeah, light is really good for overlays
  * 13:42 &lt;mele&gt; yeah it would be perfect for that
  * 13:42 &lt;andrewbyrd&gt; demory: good point. though I think their basic tileset is understated enough to look good with overlays
  * 13:43 -!- EvanCC [~EvanCC2@cpe-98-14-235-6.nyc.res.rr.com] has joined #opentripplanner
  * 13:43 &lt;demory&gt; yeah, it's certainly an improvement over the OSM default
  * 13:43 &lt;kpw&gt; yep! thanks for making the swithc.
  * 13:45 &lt;demory&gt; so any other check-ins / news?
  * 13:46 &lt;FrankP&gt; found a pretty bad bug yesterday - https://github.com/openplans/OpenTripPlanner/issues/647 
  * 13:47 &lt;FrankP&gt; (bad, in that it makes for a confusing itinerary when the start icons on the map are in the wrong place)
  * 13:47 &lt;kpw&gt; FrankP: yeah i've been noticing that too
  * 13:47 &lt;kpw&gt; thanks for pining it down
  * 13:48 &lt;demory&gt; hmm. I wonder if that's related to how the elev graph sometimes doesn't get drawn at the very beginning
  * 13:48 &lt;demory&gt; i've noticed that from time to time
  * 13:49 &lt;FrankP&gt; kpw, no problem.  demory, it seems pretty consistent with begin walk/bike legs.  I did release a new graph yesterday with that problem.  also using Dave's map builder stuff -- org.opentripplanner.graph_builder.impl.map.MapBuilder
  * 13:50 &lt;kpw&gt; frankp: what are you doing with the map builder?
  * 13:50 &lt;andrewbyrd&gt; yes, we should fix that soon since it's so visible, probably just a small tweak in the plan generator method
  * 13:50 &lt;FrankP&gt; (btw, problem seems unrelated to MapBuilder)
  * 13:51 &lt;FrankP&gt; kpw, there were points that snapped to parking lot isles, etc...  MapBuilder post prcessing snaps better to street point.
  * 13:51 &lt;mattwigway&gt; How do you enable MapBuilder?
  * 13:51 &lt;andrewbyrd&gt; mattwigway: it's a graphbuilder module
  * 13:52 &lt;andrewbyrd&gt; on a totally unrelated subject, I was noticing that on a smallish screen, the elevation graph seems to crowd the map visually. this is just an esthetic detail, but I was thinking it would look nice if the graph background was transparent and the map continued behind it.
  * 13:53 &lt;demory&gt; yeah, the graphbuilder docs on the wiki should be updated to include the mapbuilder.. I'll try to get around to that later
  * 13:53 &lt;mattwigway&gt; demory: thanks
  * 13:53 &lt;demory&gt; actually, is MapBuilder part of the core release now? Last I was using it, it was still in an experimental branch
  * 13:54 &lt;grant_h&gt; andrewbyrd: I've noticed that too, it'd be nice if you could resize the elevation window
  * 13:54 &lt;mele&gt; or have a hide/show button or something
  * 13:55 &lt;mattwigway&gt; There is a hide/show button: the little triangle above the graph.
  * 13:55 &lt;mele&gt; ah, well then
  * 13:55 &lt;demory&gt; the elevation profile code can accept an arbitrary height, so having it be resizable should be pretty doable
  * 13:56 &lt;demory&gt; it would just need to listen for an EXT resize event on that component, i think
  * 13:56 &lt;demory&gt; and then redraw itself
  * 13:56 &lt;FrankP&gt; mattwigway, &lt;bean id="mapBuilder" class="org.opentripplanner.​graph_builder.impl.map.​MapBuilder"/&gt;  Here's the bean -- put it after you load the OSM and GTFS but before linking.
  * 13:57 &lt;mele&gt; hmm... seems to be bugging out with our version a bit
  * 13:57 &lt;demory&gt; btw I answered my own question, MapBuilder is in 0.5
  * 13:58 &lt;demory&gt; mele, you mean showing/hiding the elev graph?
  * 13:59 &lt;mele&gt; yep
  * 13:59 &lt;mele&gt; it may just be with our version, checking yours now that you linked to earlier
  * 14:00 &lt;andrewbyrd&gt; demory: is it feasible to alpha-overlay the graph onto the map rather than putting it in a separate box?
  * 14:00 &lt;demory&gt; yeah, i see -- hiding it (so that the map takes up all the vertical space) then showing it again fails to scale the map back down
  * 14:00 &lt;mele&gt; demory: yeah you actually have same problem. The background of the mini-graph below goes transparent too
  * 14:01 &lt;demory&gt; mele, I think it's always transparent, it just expects a white bg behind it
  * 14:01 &lt;mele&gt; ah
  * 14:02 &lt;demory&gt; andrewbyrd, what you describe is basically the behavior we're seeing if you hide then show that lower elev panel
  * 14:03 &lt;demory&gt; it looks a little strange
  * 14:04 &lt;andrewbyrd&gt; ah ok. I imagine the colors and layout logic would have to be changed a little for it to look good. just an idea, I might try it out someday since the behavior is already there, if by accident :)
  * 14:05 &lt;demory&gt; yeah, if you go to the trip in https://github.com/openplans/OpenTripPlanner/issues/647 (since we were just talking about that), minimize the elev graph, then show it again, you'll see what we mean 
  * 14:08 &lt;demory&gt; btw, I've been thinking about a "next generation" front-end where there are no panels, i.e. the map takes up the whole screen and things like the graph, itinerary, etc. would be resizable, draggable windows in the foreground
  * 14:08 &lt;demory&gt; kpw I think you had started on something like that for dc using leaflet
  * 14:08 &lt;kpw&gt; demory: +1
  * 14:08 &lt;kpw&gt; yep, i've got a basic Leaflet client going
  * 14:08 &lt;kpw&gt; that does exactly that
  * 14:08 &lt;kpw&gt; need to finish it and make use of the new JSONP api
  * 14:09 &lt;demory&gt; yeah that's a longer term project, but something to keep in mind as we talk about general UI stuff
  * 14:09 &lt;kpw&gt; I haven't implemented anything like the bike graph yet but want to follow  andrewbyrd's recommendation with making those kind of things not reduce the map area
  * 14:11 &lt;demory&gt; you could reuse most of the elev graph drawing code, it's just the container that would change
  * 14:11 &lt;demory&gt; it'
  * 14:11 &lt;demory&gt; s design to be scalable to arbitrary spaces
  * 14:12 &lt;andrewbyrd&gt; kpw: of course the graph will still eat into the map, but people usually keep a lot of non-itinerary map around the edges for context... this gives them a bit more context
  * 14:15 &lt;demory&gt; alright, anything else for the chat today?
  * 14:16 &lt;andrewbyrd&gt; nothing else here
  * 14:16 &lt;mele&gt; nope, putting in some more elevators for mattwigway to play with though :)
  * 14:16 &lt;FrankP&gt; demory, I have it on my todo for this year to replace the text trip planner and other related tools (about 20 web endpoints).  Desire is to write a single interface that works on any device / desktop.  http://foundation.zurb.com/case-foundation.php 
  * 14:18 &lt;FrankP&gt; ideally, a next generation front-end will solve a need for a mobile planner ui.
  * 14:19 &lt;demory&gt; FrankP, very interesting. I'll have to read up on Foundation, I wasn't familiar w/ that
  * 14:19 &lt;andrewbyrd&gt; FrankP: I think a text frontend could be useful in many cases. screen reader, sms service, etc.
  * 14:20 &lt;FrankP&gt; Yeah, we need a text frontend for the screen reader folks out there, and also the few (many) with IE 6.0 / web tv browsers / etc..
  * 14:23 &lt;demory&gt; Ah, Web TV
  * 14:23 &lt;FrankP&gt; (And in general, all the web apps that we build at TriMet ... both internal & external ... are going to have a mobile device component to them -- so again, the ideal solution would be to write it once and have it work on whatever device ... even if that means the ui is a bit more basic than it could be if we just targeted desktops)
  * 14:24 &lt;FrankP&gt; (demory, we've had (within the past three years) folks that complained that our site no longer ran on their web tv boxes :-)
  * 14:25 &lt;demory&gt; Yeah, I'm not surprised
  * 14:26 &lt;mattwigway&gt; Regarding visually-impaired users, I've thought for a while that it would be cool to generate printable tactile maps a la http://www.tandfonline.com/doi/abs/10.1080/00330124.2011.595619 
  * 14:26 &lt;demory&gt; anwway we should continue this unified UI discussion going forward -- we have a couple of related efforts going on (analyst, the graph visualizer, etc.) that should be pulled together
  * 14:29 &lt;demory&gt; mattwigway, thanks for sharing, that looks promising too
  * 14:30 &lt;mattwigway&gt; Something that could probably be done fairly easily iwith Mapnik.
  * 14:30 &lt;mattwigway&gt; It was published in the AAG Professional Geographer which is where I found it, I don't know if you have access to that. It may also be available directly from the university.
  * 14:32 &lt;demory&gt; ok. once the Deployer work settles down and I get through some other tasks (like the long-awaited new otp.com) I'd like to look more at the UI stuff in general
  * 14:33 &lt;demory&gt; well speaking of which, i should get back to work on OTPSetup. anything else for today?
  * 14:35 &lt;demory&gt; i think that's it then. thanks everyone!
  * 14:35 &lt;kpw&gt; thanks!
  * 14:35 &lt;andrewbyrd&gt; bye
  * 14:36 &lt;mele&gt; bye
