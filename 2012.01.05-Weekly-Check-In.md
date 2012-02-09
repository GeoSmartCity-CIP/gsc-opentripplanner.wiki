  * 13:31 &lt;demory&gt; Hello everyone. Shall we do a quick check-in?
  * 13:32 -!- mele [d819d289@gateway/web/freenode/ip.216.25.210.137] has joined #opentripplanner
  * 13:32 &lt;andrewbyrd&gt; Hello
  * 13:32 &lt;demory&gt; Hi
  * 13:33 &lt;mele&gt; good morning!
  * 13:33 &lt;andrewbyrd&gt; Good evening ;)
  * 13:33 &lt;demory&gt; good afternoon!
  * 13:33 &lt;demory&gt; we are a far flung bunch aren't we?
  * 13:34 &lt;demory&gt; well why don't we get started
  * 13:34 &lt;grant_h&gt; mornin'
  * 13:34 &lt;demory&gt; I'll go first. Two main things I'm focusing on this week:
  * 13:34 &lt;demory&gt; OTPsetup is now successfully building and deploying graphs; have done some successful testing w/ a larger system (Chicago). Currently working on a more permanent AWS architecture with elastic IPs, etc.
  * 13:34 &lt;demory&gt; For now, you can test the Chicago deployment here: http://ec2-107-22-134-211.compute-1.amazonaws.com:8080/opentripplanner-webapp/ 
  * 13:35 -!- pj_houser_ [617375b0@gateway/web/freenode/ip.97.115.117.176] has joined #opentripplanner
  * 13:35 &lt;demory&gt; (Obviously we'll need a better way to address the machines, working w/ Evan at OP on that now)
  * 13:36 &lt;demory&gt; The other thing I'm working on is the web-based visualizer (using Leaflet); should have something basic to show at TranspoCamp DC. Currently focused on visualizing graph internals (vertices & edges) and perhaps the graph-builder annotations as well.
  * 13:36 &lt;demory&gt; that's it for me
  * 13:37 &lt;andrewbyrd&gt; Just talked to Brian Ferris this afternoon about OTP/OBA integration and the multiple traverse result issue.
  * 13:38 &lt;andrewbyrd&gt; We agreed that the need for multiple results is due to specific implementation decisions (refreshing the graph structure itself rather than objects within in - the trip pattern tables).
  * 13:38 &lt;andrewbyrd&gt; There is no production use of OBA+OTP, and realtime OBA depends on an specific old release of OTP anyway.
  * 13:39 &lt;andrewbyrd&gt; So the plan is to go ahead with encapsulating edge list modification, allowing dynamic generation of edge lists for extensions, but probably not even using it in future realtime-informed trip planning.
  * 13:40 &lt;andrewbyrd&gt; Also delved into various solutions to the point location problem (which voronoi region does an arbitrary point fall in)
  * 13:41 &lt;andrewbyrd&gt; Probably not worth the time investment right now to do that (allow arbitrary resampling on the fly for analytics) but can be done if needed
  * 13:42 &lt;demory&gt; andrewbyrd is any of the analytics work to the point where I could incorporate it into the visualizer/front-end stuff I'm doing? say if I wanted to show basic travel-time isochrone generation?
  * 13:43 &lt;andrewbyrd&gt; so for now just implementing travel time rasters as a WMS service via Jersey, cacheing pixel/road relationships in the assumption that you're not going to hit it with various coordinate systems in rapid succession
  * 13:45 &lt;andrewbyrd&gt; demory: it does work now, just not as a standard web service.  I could maybe get it stable enough for a demo this weekend if that's what you're thinking.
  * 13:45 &lt;andrewbyrd&gt; but it depends on my branch of OTP which I didn't want to merge in until I talked to Brian about the OBA stuff
  * 13:46 &lt;demory&gt; yeah, if there were something simple we could show in DC that would be great. Though I can always use the old isochrone generator I wrote if needed
  * 13:46 &lt;demory&gt; just want people to see the direction we're going w/ this stuff
  * 13:47 &lt;andrewbyrd&gt; The front end I'm using for testing is just your old isochrone generator with an image overlay layer instead of vector
  * 13:47 &lt;andrewbyrd&gt; and when you move the origin point it updates the travel time overlay immediately
  * 13:47 &lt;andrewbyrd&gt; well ~1sec lag
  * 13:48 &lt;andrewbyrd&gt; oh DC is the 21st, yes we can have something ready.
  * 13:49 &lt;demory&gt; yeah, we have a little over a week
  * 13:49 &lt;demory&gt; even if we just show your modified version of the openlayers front-end that would be fine
  * 13:50 &lt;demory&gt; though eventually i'd like to recreate that in leaflet
  * 13:50 &lt;demory&gt; i think that's the direction I'm going w/ the visualizer
  * 13:50 &lt;andrewbyrd&gt; If the WMS approach works out, you should just be able to throw on an openlayers WMS layer.
  * 13:51 &lt;demory&gt; right
  * 13:51 &lt;demory&gt; well let's follow up on this later
  * 13:52 &lt;andrewbyrd&gt; sure
  * 13:52 &lt;demory&gt; great. TriMet folks anything on your end?
  * 13:53 &lt;grant_h&gt; I just have a minor issue based on some feedback
  * 13:53 &lt;grant_h&gt; A few users have been confused by the collapsed legs of the itinerary
  * 13:54 &lt;grant_h&gt; If we added  a plus/minus sign when it collapsed/expanded I think that would help make it more intuitive
  * 13:55 &lt;demory&gt; sounds simple enough. did you ticket it?
  * 13:55 &lt;demory&gt; i can work on that but prob not until after the 21st
  * 13:56 &lt;grant_h&gt; I'll write one up today
  * 13:56 &lt;demory&gt; great
  * 13:56 &lt;demory&gt; anything else?
  * 13:57 &lt;mele&gt; Nope, things are looking great with OSMSplit
  * 13:58 &lt;pj_houser_&gt; and i have nothing to add either
  * 13:58 &lt;demory&gt; awesome, i'll pass that along to David (he's out this week so I don't think he's actually here)
  * 14:00 &lt;mele&gt; Great, yeah it's having all sorts of other benefits by just making it easier for us to access current OSM data
  * 14:01 &lt;demory&gt; yeah, i'm excited to hear how that's working out. keep us posted!
  * 14:01 &lt;andrewbyrd&gt; demory, I can give you a call if you want to discuss analytics
  * 14:02 &lt;demory&gt; sure, when is best for you?
  * 14:02 &lt;andrewbyrd&gt; now is fine if you're free
  * 14:03 &lt;demory&gt; yeah i'm free now. do you want to use the OP conference line?
  * 14:03 &lt;andrewbyrd&gt; if anyone else wants to participate sure, otherwise I'll call you directly
  * 14:04 &lt;demory&gt; anyone else interested in analytics?
  * 14:04 &lt;demory&gt; if not I think we're done here -- have a good week everyone
