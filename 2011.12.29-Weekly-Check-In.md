  * 13:04 -!- demory [demory@gateway/openplans.org/session] has joined #opentripplanner
  * 13:17 -!- FrankP [1815504e@gateway/web/freenode/ip.24.21.80.78] has joined #opentripplanner
  * 13:20 &lt;novalis_dt&gt; Big crowd for a holiday-ish week!
  * 13:22 -!- mele [d819d1d2@gateway/web/freenode/ip.216.25.209.210] has joined #opentripplanner
  * 13:28 -!- grant_h [d819d1ba@gateway/web/freenode/ip.216.25.209.186] has joined #opentripplanner
  * 13:28 &lt;FrankP&gt; managers are all on vacation...most productive week of the year :-)
  * 13:30 &lt;novalis_dt&gt; Well, mine seem to still be around :)
  * 13:32 &lt;demory&gt; we'll we're definitely having a productive week in NYC -- nice and quiet!
  * 13:32 &lt;demory&gt; shall we get started?
  * 13:32 &lt;novalis_dt&gt; Sure!
  * 13:32 &lt;andrewbyrd&gt; Hi, sure.
  * 13:32 &lt;demory&gt; OK. My update: still focused on the automated deployment. We are actively setting up the system on AWS now -- as of today we have everything from user registration to gtfs validation and graph building working. Next steps are better instance management (automated starting/stopping of AWS instances as needed) and automating the actual deployment of the built graph.
  * 13:33 &lt;demory&gt; I think we are still on track to have something to show at TranspoCamp DC, which was the goal
  * 13:35 &lt;novalis_dt&gt; I whipped up some OSM street segmentation code which I sent off to Frank last night.  It turned out to be a bit more work than expected to get it efficient, but it seems to be working now!
  * 13:35 &lt;mele&gt; yay!
  * 13:35 &lt;demory&gt; great
  * 13:35 &lt;FrankP&gt; good show
  * 13:36 &lt;kpw&gt; FrankP: have you had a chance to take a look yet?
  * 13:36 &lt;FrankP&gt; not yet.  Mele?
  * 13:37 &lt;FrankP&gt; Later today / tomorrow...finishing something else up.
  * 13:37 &lt;mele&gt; oh sorry i was just looking at it actually
  * 13:37 &lt;novalis_dt&gt; I'll be out tomorrow, back Tues.  But I might check email
  * 13:37 &lt;mele&gt; looks great
  * 13:37 &lt;kpw&gt; ok, just keep me in the loop if you have questions
  * 13:37 &lt;mele&gt; excited to try it out
  * 13:38 &lt;mele&gt; ok
  * 13:38 &lt;andrewbyrd&gt; Analytics update: I've got a basic REST service that calculates travel time rasters at 50-meter resolution. The server ships the results back as an 8-bit indexed png, with pixel values in minutes, and a color map that emphasizes the 30/60/90/120 minute marks.
  * 13:39 &lt;andrewbyrd&gt; Rather than kludging some way to add georeferencing metadata to the response, I've been considering implementing one of the OGC web service specs.
  * 13:39 &lt;kpw&gt; cool! does ogc give you want you need?
  * 13:39 &lt;FrankP&gt; Cool...and your fix Andrew for corner names looks good.
  * 13:39 &lt;mele&gt; yeah the corner names fix is a great improvement
  * 13:40 &lt;andrewbyrd&gt; FrankP : yeah, I think we should snap to corners over a somewhat larger radius
  * 13:40 &lt;andrewbyrd&gt; It should be straightforward to provide zoom levels and tiling (though not really necessary - a regionwide PNG for Portland is only about 250k), but looking through the specs, OTP analytics data looks more like a job for OGC WCS rather than WMS.
  * 13:40 &lt;novalis_dt&gt; Snapping: For start/end-of-trip only, or also for bus stop locations?
  * 13:40 &lt;andrewbyrd&gt; It makes sense to me to express/expose travel time data as a 4D map/coverage, with destination (lon, lat) as the first two dimensions and origin (lon, lat) as sample dimensions for slicing.
  * 13:41 &lt;andrewbyrd&gt; novalis_dt: i just meant for start/end
  * 13:41 &lt;novalis_dt&gt; sounds good
  * 13:41 &lt;andrewbyrd&gt; and maybe just up it to 10-15 instead of 5 meters
  * 13:43 &lt;novalis_dt&gt; andrewbyrd, any luck on that slow trip?
  * 13:44 -!- Peeeeeejay [d819d414@gateway/web/freenode/ip.216.25.212.20] has joined #opentripplanner
  * 13:44 &lt;FrankP&gt; andrewbyrd, why WCS over WMS (WCS to me means raster / aerial data ... and multiple aerial coverages data sets combined into a single layer)?
  * 13:45 &lt;andrewbyrd&gt; FrankP: just because it's travel time data rather than imagery, the standard seems more geared toward raw data.
  * 13:45 &lt;andrewbyrd&gt; But images do just fine for sending time values.
  * 13:46 &lt;FrankP&gt; sounds good...thanks.
  * 13:47 &lt;kpw&gt; yeah, ultimately folks will be integrating the coverage data into other tools/data sets for downstream analysis
  * 13:47 &lt;andrewbyrd&gt; Originally I thought WCS would be more appropriate for parameterizing the output (since we need to specify origin point) but it turns out WMS supports sample dimensions and slicing as well.
  * 13:48 &lt;kpw&gt; also, did everything work as expected with the analytics internals, using STP-&gt;triangles?
  * 13:48 &lt;kpw&gt; er, SPT
  * 13:49 &lt;andrewbyrd&gt; I actually did not use triangulation because once I found all the necessary classes in geotools I discovered they were unimplemented. (I think - please correct me if anyone has discovered otherwise). Anyway the interpolation method is not exactly what we want...
  * 13:50 &lt;andrewbyrd&gt; So I just set up a precomputed 50-meter raster of OTP vertices. Cross that with a search result and you get an image. You could up the base resolution and decimate the precomputed grid for different zoom levels.
  * 13:51 &lt;novalis_dt&gt; Triangulation has theoretical issues anyway because x,y measure different things than z.
  * 13:52 &lt;andrewbyrd&gt; novalis_dt: Often triangulation in GIS applications is 2.5D.
  * 13:52 &lt;andrewbyrd&gt; you compute the triangulation in the plane then extrude
  * 13:52 &lt;novalis_dt&gt; Yeah, that's more plausible
  * 13:53 &lt;andrewbyrd&gt; But more importantly having all your sample points precomputed makes generating the image almost instantaneous.
  * 13:54 &lt;kpw&gt; interesting, so at the 50-meter level we're not having to do any interpolation/.
  * 13:54 &lt;kpw&gt; ?
  * 13:54 &lt;andrewbyrd&gt; A triangulation would have to hit the spatial index for every pixel and would not react in real time.
  * 13:55 &lt;andrewbyrd&gt; kpw: well, it means the data are not completely smooth when zoomed in very close
  * 13:55 &lt;andrewbyrd&gt; but we are probably already exceeding the true precision of the information
  * 13:56 &lt;kpw&gt; right, but what happens at larger scales? how do we interpolate then?
  * 13:56 &lt;andrewbyrd&gt; kpw: just downsample
  * 13:56 &lt;andrewbyrd&gt; and/or maintain several different grids
  * 13:57 &lt;kpw&gt; ah, so just using standard raster downsampling methods gives us accurate enough results?
  * 13:58 &lt;andrewbyrd&gt; well, you'd be off by less than 50 meters, which at our standard walk speed is about the same as the travel time quantization
  * 13:58 &lt;kpw&gt; ok
  * 14:00 &lt;andrewbyrd&gt; but if you want to go for nice smooth surfaces I'd be interested in messing with it.
  * 14:01 &lt;kpw&gt; i'm mostly curious if this closes any doors for downstream analysis due to assumptions about the raster or sampling
  * 14:02 &lt;andrewbyrd&gt; I don't believe so - I think most applications could make use of a 50 meter grid, but more importantly
  * 14:03 &lt;andrewbyrd&gt; given an arbitrary set of sample points (e.g. name your resolution) you can find a new set of representative vertices in a few seconds.
  * 14:04 &lt;kpw&gt; ok, this makes sense.
  * 14:04 &lt;demory&gt; yeah i think this will serve us well for the initial applications we've discussed
  * 14:04 &lt;demory&gt; thanks for the update
  * 14:05 &lt;andrewbyrd&gt; I'm now trying to determine whether and how GeoServer supports dynamically generating/slicing multidimensional coverages. I know there were plans to do at least the latter, as they are the reference WCS implementation.
  * 14:05 &lt;andrewbyrd&gt; This might be a place to cooperate with OpenGeo. Besides producing WCS responses from OTP, maybe OpenLayers support for basic coverage data visualization (beyond just shoehorning them into WMS and Image layers).
  * 14:07 &lt;andrewbyrd&gt; novalis_dt: about the slow trip, you must mean Wilsonville-Sandy bike+transit. I haven't addressed it, I guess my dependency graph goes: class hierarchy refactor -&gt; faster bidi heuristic -&gt; improve multiobjective
  * 14:08 &lt;novalis_dt&gt; What do you intend for the faster bidi?
  * 14:08 &lt;andrewbyrd&gt; But I will try to experiment with it this week.
  * 14:08 &lt;andrewbyrd&gt; novalis_dt: leave out most of the edges in the graph without significantly changing the result
  * 14:09 &lt;novalis_dt&gt; Oh.
  * 14:09 &lt;novalis_dt&gt; That's not going to fix this one, but yeah, it's probably not a bad idea.
  * 14:09 &lt;andrewbyrd&gt; but maybe that is more long term, this needs some attention now i guess
  * 14:10 -!- novalis_dt [~novalis@ool-18bfc6c0.dyn.optonline.net] has left #opentripplanner["Leaving"]
  * 14:10 -!- novalis_dt [~novalis@ool-18bfc6c0.dyn.optonline.net] has joined #opentripplanner
  * 14:10 &lt;novalis_dt&gt; (oops)
  * 14:10 &lt;novalis_dt&gt; I'm going to work on #580 today, I think
  * 14:11 &lt;novalis_dt&gt; And maybe take a look at #578.
  * 14:11 &lt;novalis_dt&gt; FrankP, have you ever seen anything like #578?
  * 14:12 &lt;FrankP&gt; html says it expects utf-8, and all langs render for me.
  * 14:13 &lt;FrankP&gt; I had to convert a few .js lang files (a year ago) to utf-8 encoding ... they all should be utf-8 now.
  * 14:13 &lt;novalis_dt&gt; Wait, what says it expects utf-8?
  * 14:13 &lt;FrankP&gt; that said, only english comes out of OTP for me, so...
  * 14:13 &lt;FrankP&gt; a meta tag
  * 14:13 &lt;novalis_dt&gt; Oh.  But that won't affect the JS
  * 14:14 &lt;FrankP&gt; the .js files are encoded as utf-8
  * 14:14 &lt;novalis_dt&gt; Yeah, but they're served with no charset
  * 14:14 &lt;novalis_dt&gt; Which means that, according to the HTTP spec, they should be read as ISO8859-1
  * 14:15 &lt;FrankP&gt; ok...is that a tomcat setting to make all .js files serve up as utf-8?
  * 14:15 &lt;novalis_dt&gt; Hm, possibly.
  * 14:15 &lt;novalis_dt&gt; I'll research it
  * 14:15 &lt;novalis_dt&gt; I just thought you might know off the top of your head
  * 14:16 &lt;novalis_dt&gt; OK, anyone have anything else?
  * 14:17 &lt;FrankP&gt; No idea.  It all seems to work for me, so I'd never questioned it.  The Marathi characters didn't work till I converted the file to utf-8, but I think that was more a problem with saving the original edits.
  * 14:17 &lt;novalis_dt&gt; I haven't tried the Marathi in Firefox yet -- I'm just going on a bug report.
  * 14:18 &lt;FrankP&gt; For me, all langs work when testing locally (with Eclipse / Aptana serving up text files), including the minimized file and individual .js files
  * 14:19 &lt;FrankP&gt; (And I would assume the same when served with tomcat, but I haven't tested that)
  * 14:19 &lt;novalis_dt&gt; In Firefox specifically?
  * 14:19 &lt;novalis_dt&gt; If so, then maybe I'll not worry about it.
  * 14:20 &lt;FrankP&gt; Yes, FF (on the mac & windows)...as well as IE 9 and Chrome
  * 14:21 &lt;FrankP&gt; I'll give it another test in a few, and chat back....again, I'm testing with Eclipse/Aptana's internal Jetty serving these files locally
  * 14:21 &lt;novalis_dt&gt; I'm using Eclipse's internal tomcat.
  * 14:21 &lt;novalis_dt&gt; Out of curiosity, if you look at the HTTP headers, what does Content-type say for Marathi.js?
  * 14:28 &lt;FrankP&gt; Content-Type	application/x-javascript
  * 14:28 &lt;FrankP&gt; And Marathi renders fine
  * 14:30 &lt;novalis_dt&gt; Oh, hm. I think I was getting it served differently.  I'll look into it.  Thanks.
  * 14:30 &lt;demory&gt; anything else, anyone?
  * 14:31 &lt;mele&gt; I don't think there's anything from us
  * 14:31 &lt;novalis_dt&gt; Great!
  * 14:31 &lt;andrewbyrd&gt; Nothing here.
  * 14:31 &lt;FrankP&gt; take care, all
  * 14:31 &lt;demory&gt; ok. see you here in a week
  * 14:31 &lt;demory&gt; and happy new year all
  * 14:32 &lt;mele&gt; yes, happy new year!
