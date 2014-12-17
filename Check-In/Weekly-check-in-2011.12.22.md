  * 13:31 &lt;demory&gt; Hello everyone. Shall we do a quick check in?
  * 13:31 &lt;andrewbyrd&gt; Hi.
  * 13:32 &lt;FrankP_&gt; hey
  * 13:33 &lt;andrewbyrd&gt; I guess I'll start.
  * 13:33 &lt;demory&gt; sure
  * 13:33 &lt;andrewbyrd&gt; I finished up (on a branch) reworking the vertex/edge hierarchy
  * 13:34 &lt;andrewbyrd&gt; mostly to have a clear hierarchy of which vertices belong to which graph layer and where they are connected
  * 13:34 &lt;andrewbyrd&gt; to be able to say instanceof (TransitVertex) for example
  * 13:34 &lt;novalis_dt&gt; I've been working a bit on the OSM processing code for TriMet.  I had a naive implementation working, but it takes hours for what should be the work of about a minute, so I'm rewriting.
  * 13:35 &lt;andrewbyrd&gt; the original intent was to help speed up our heuristic searches, but it got me thinking about some encapsulation and type issues so I made a bunch of other changes
  * 13:35 &lt;andrewbyrd&gt; once i get it all written up I'll post to the list for discussion
  * 13:35 &lt;novalis_dt&gt; andrewbyrd, awesome.
  * 13:35 &lt;andrewbyrd&gt; other than that I have been working on analytics
  * 13:36 &lt;novalis_dt&gt; Anything new on analytics?
  * 13:36 &lt;andrewbyrd&gt; geotools triangulated network coverage factory told me "unimplemented"
  * 13:36 &lt;andrewbyrd&gt; so since we don't really want to interpolate values the way a TIN does anyway
  * 13:37 &lt;andrewbyrd&gt; I decided to make a raster using distance to nearest vertex within each pixel
  * 13:37 &lt;FrankP_&gt; novalis_dt, awsome :-)
  * 13:37 &lt;andrewbyrd&gt; a geotools GridCoverage backed by an ImageFunction that fetches the traveltimes straight out of the SPT result from OTP, via a spatial index implemented as a 2D locality-preserving hashtable
  * 13:37 &lt;novalis_dt&gt; FrankP, it's a straightforward task that SQL is just not suited for :)
  * 13:38 &lt;FrankP_&gt; (about the OSM processor)
  * 13:38 &lt;andrewbyrd&gt; once I get the pixel/vertex association cached it should be nice and fast
  * 13:39 &lt;FrankP_&gt; yeah, I had a bit of annoying SQL headaches this week...funky language that I like/hate...
  * 13:39 &lt;andrewbyrd&gt; the raster has holes in it where there are not vertices (long roads) which (besides being ugly)
  * 13:40 &lt;andrewbyrd&gt; could lead to inaccuracies for places outside the dense city
  * 13:40 &lt;novalis_dt&gt; andrewbyrd, you could do it by geometry, right?
  * 13:40 &lt;andrewbyrd&gt; so I will throw the edges into the index too and use distance to closest edge's endpoint
  * 13:41 &lt;FrankP_&gt; andrew, is geotools calculating anything for you (from the raster too), or is it just rendering?
  * 13:42 &lt;andrewbyrd&gt; I am thinking of writing straight to image pixels and bypassing geotools - have you guys used images as overlay layers in openlayers?
  * 13:42 &lt;FrankP_&gt; everything is coming from geotools/geoserver via WMS
  * 13:43 &lt;andrewbyrd&gt; Basically the only thing geotools is doing is figuring out where the sample points fall on the earth, asking for the travel time to those points, and exporting the result as a geotiff.
  * 13:43 &lt;FrankP_&gt; it is a single image, but OL and GT are doing the alighnment
  * 13:44 &lt;FrankP_&gt; understood ... thanks
  * 13:44 &lt;FrankP_&gt; My update:
  * 13:44 &lt;FrankP_&gt; Not much here...working on unrelated OTP stuff.   But for the other project, I need a geocoder that can work with a screen-reader.  I'm thinking to write this in python (that generates html).  I'm thinking down the line to use the same python webapp for a text version of the OTP webapp (probably hosted in a separate github project ... with more sytem map functionality).  Thoughts one way or another?
  * 13:46 &lt;FrankP_&gt; p.s., the other project is a simple app that tells customers whether their origin & destination are either in / out of an ADA boundary (6 boundaries, actually ... Weekday/Sat/Sun  Day/Evening)
  * 13:46 &lt;novalis_dt&gt; Well, I always like Python.
  * 13:47 &lt;novalis_dt&gt; Will this need to interact in any way with the OTP code other than making calls to API-webapp?
  * 13:48 &lt;FrankP_&gt; I see it just making calls to the API webapp, Dave.
  * 13:49 &lt;FrankP_&gt; And being something that would have route information, it could also provide the exclude route X interface (eventually)
  * 13:49 &lt;novalis_dt&gt; OK.
  * 13:49 &lt;FrankP_&gt; e.g., https://github.com/openplans/OpenTripPlanner/issues/463 
  * 13:50 &lt;novalis_dt&gt; Ah, yeah, the backend is there
  * 13:50 &lt;novalis_dt&gt; but we need a front-end
  * 13:51 &lt;demory&gt; My update -- Still focused primarily on the OTP automated setup work -- I believe all of the pieces have been written, now it's just a matter of stitching everything together, which Kevin and I will be doing next week in NYC. Will be checking in some new work to the OTPsetup repo before I leave town tomorrow.
  * 13:52 &lt;novalis_dt&gt; Cool.
  * 13:54 &lt;FrankP_&gt; David, what is the motivation for the OTP automated setup?  Was a customer of yours asking for such a thing?  (I know you and Kevin had mentioned hearing the 'we need an admin interface')...
  * 13:54 &lt;novalis_dt&gt; FrankP, We hope that it will help us get customers
  * 13:54 &lt;novalis_dt&gt; The setup tool will be way more complicated to set up than OTP itself )
  * 13:55 &lt;novalis_dt&gt; So we'll run one
  * 13:55 &lt;novalis_dt&gt; And then people will be able to submit GTFS over the web
  * 13:55 &lt;novalis_dt&gt; And we'll be able to build a graph, report errors, etc, and say, " this is what your webapp looks like"
  * 13:55 &lt;demory&gt; it definitely came up at the July workshop -- several people there thought it would be useful
  * 13:56 &lt;FrankP_&gt; Right...sounds good.  So you'll be hosting the app, ala SaaS.
  * 13:56 &lt;novalis_dt&gt; Yeah
  * 13:56 &lt;demory&gt; right now i think the setup process is one of the barriers to OTP deployment, esp. for non-technical agency types
  * 13:56 &lt;demory&gt; so this could help get around that
  * 13:56 &lt;FrankP_&gt; Agreed.
  * 13:56 &lt;andrewbyrd&gt; yeah I get the impression that there are people trying to evaluate OTP but getting stuck on setup or small customization details
  * 13:56 &lt;andrewbyrd&gt; the automated system should avoid IOC XML being their first experience of OTP
  * 13:57 &lt;FrankP_&gt; I would like to avoid that too :-)
  * 13:58 &lt;FrankP_&gt; To avoid XML,  I guess we could switch to annotations (joking)
  * 13:58 &lt;demory&gt; FrankP_ -- we'll at least get the app up and running -- from there we could go a couple different routes. some customers might want us to do continued maintenance. But w/ others we could just "hand it over" once its ready
  * 13:58 &lt;FrankP_&gt; Right...
  * 13:59 &lt;demory&gt; In any case we're hoping to have something public in Jan, so we'll see what sort of interest we get
  * 13:59 &lt;FrankP_&gt; One thing that I (kinda) want from an Admin interface is the ability for Jeff Frane (technical marketing ... not  a developer and not someone who will be restarting tomcat, etc...) to be able to maintain the system, generate new graphs and deploy them, etc...
  * 14:00 -!- grant_h [d819d21b@gateway/web/freenode/ip.216.25.210.27] has joined #opentripplanner
  * 14:00 &lt;FrankP_&gt; Otherwise, I'm going to be the one maintaining OTP vs. someone like Jeff (who does things now with ATIS ... which is still low level, shell scripts, etc...)
  * 14:01 &lt;novalis_dt&gt; FrankP, so far, we're mostly working on the getting-it-running phase
  * 14:01 -!- mele [d819d2ef@gateway/web/freenode/ip.216.25.210.239] has joined #opentripplanner
  * 14:01 &lt;novalis_dt&gt; But we will probably have the ability to do all those tasks
  * 14:01 &lt;novalis_dt&gt; I think we're going to have a crash-only design.
  * 14:01 &lt;novalis_dt&gt; So "restart tomcat" means "spin up a new EC2 instance"
  * 14:02 &lt;novalis_dt&gt; Which reminds me: demory, have we thought about doing some DNS?
  * 14:02 -!- Ppppeeejjjjay [d819d37a@gateway/web/freenode/ip.216.25.211.122] has joined #opentripplanner
  * 14:03 &lt;novalis_dt&gt; FrankP, anyway, send us your wishlist for Jeff, since Jeff is probably a prototypical customer.
  * 14:03 &lt;Ppppeeejjjjay&gt; we were all locked out of our computers. did we miss anything exciting?
  * 14:03 &lt;novalis_dt&gt; We don't promise to implement it, but it's nice to have info from real customers
  * 14:04 &lt;FrankP_&gt; Okay I'll do that, Dave
  * 14:05 &lt;demory&gt; to those just joining, welcome! Also: http://pastebin.com/dCADxsGp 
  * 14:05 &lt;demory&gt; novalis_dt when you say doing some DNS what do you mean exactly? Assigning domains to point to the AWS deployments?
  * 14:05 &lt;novalis_dt&gt; demory, yeah
  * 14:06 &lt;novalis_dt&gt; demory, so, imagine that we spin up a server, realize that there's a problem, terminate it, and start it up again
  * 14:06 &lt;novalis_dt&gt; now we have to tell the potential customer a new URL
  * 14:06 &lt;novalis_dt&gt; not to mention that it's an ugly AWS URL
  * 14:06 &lt;demory&gt; Yeah I'm not sure. That's the sort of stuff kpw and I will be working though next week
  * 14:06 &lt;novalis_dt&gt; OK, awesome
  * 14:08 &lt;demory&gt; so once we have a server up and running we can't make any changes after it's started (e.g. restarting tomcat w/ a rebuilt graph)?
  * 14:08 &lt;FrankP_&gt; sounds like an IP load balancer
  * 14:08 &lt;novalis_dt&gt; demory, oh, we could
  * 14:08 &lt;novalis_dt&gt; demory, but a crash-only design would be simpler
  * 14:08 &lt;novalis_dt&gt; demory, alternately, we might want to switch to a bigger instance
  * 14:08 &lt;demory&gt; ok
  * 14:09 &lt;FrankP_&gt; We don't have a command in the API to tell OTP to reload a graph, correct?
  * 14:09 &lt;novalis_dt&gt; FrankP, not really
  * 14:10 &lt;novalis_dt&gt; We could add one triviall
  * 14:10 &lt;novalis_dt&gt; y
  * 14:10 &lt;andrewbyrd&gt; the mechanism is there in graphservice
  * 14:12 &lt;FrankP_&gt; No biggie...I find it easy to simply bounce tomcat ... and since I have 4 instances running, it's easy knowing that things are truly reloaded via reboot.
  * 14:12 &lt;novalis_dt&gt; FrankP, we would want that to be authenticated to prevent a DOS
  * 14:12 &lt;FrankP_&gt; Yeah, that would kind suck if Google's bot found that url.
  * 14:13 &lt;novalis_dt&gt; I'll add it when I get a chance; it seems generally usefull.
  * 14:13 &lt;novalis_dt&gt; And not achievable from outside tomcat
  * 14:14 &lt;FrankP_&gt; Could put it on a separate servlet path...then I could hide that path from the public urls, and it would only be reachable via internal paths/ports
  * 14:14 &lt;novalis_dt&gt; Well, we already support authenticated services
  * 14:15 &lt;andrewbyrd&gt; unless OTP should just watch for new graph files to appear in the bundle directory and load them
  * 14:15 &lt;novalis_dt&gt; andrewbyrd, we risk loading a half-written graph that way
  * 14:15 &lt;andrewbyrd&gt; optionally of course
  * 14:15 &lt;novalis_dt&gt; It seem like it would need a lot of support.
  * 14:16 &lt;andrewbyrd&gt; yes, just a thought. i suppose triggering it manually makes more sense.
  * 14:17 &lt;novalis_dt&gt; OK.  Anything from the interns?
  * 14:19 &lt;novalis_dt&gt; OK, so I guess let's call it a day!
  * 14:19 &lt;demory&gt; Sounds good to me!
  * 14:20 &lt;novalis_dt&gt; Happy holidays to those who celebrate them!
  * 14:20 &lt;FrankP_&gt; You too...have a good one everyone
  * 14:20 -!- mele [d819d2ef@gateway/web/freenode/ip.216.25.210.239] has quit [Quit: Page closed]
  * 14:21 &lt;andrewbyrd&gt; Bye all
