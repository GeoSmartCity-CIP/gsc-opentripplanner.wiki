  * 13:31 &lt;novalis_dt&gt; We do have a meeting now, but give us two minutes because we're also finishing up another meeting.
  * 13:32 -!- atogle [textual@nat/openplans.org/x-yqkmuvswrfzheacb] has quit [Quit: Computer has gone to sleep.]
  * 13:32 &lt;demory&gt; sure thing
  * 13:32 -!- grant_h [d819d3bd@gateway/web/freenode/ip.216.25.211.189] has quit [Ping timeout: 245 seconds]
  * 13:34 &lt;novalis_dt&gt; OK, let's do it!
  * 13:34 &lt;abyrd&gt; hi
  * 13:34 &lt;abyrd&gt; back in text mode
  * 13:35 -!- grant_h [d819d3bd@gateway/web/freenode/ip.216.25.211.189] has joined #opentripplanner
  * 13:35 -!- atogle [textual@nat/openplans.org/x-liakqrbkcxriohph] has joined #opentripplanner
  * 13:36 -!- eshon [eshon@nat/openplans.org/x-kxzvevuzhdzwifdg] has joined #opentripplanner
  * 13:36 &lt;novalis_dt&gt; I've been fixing misc bugs and doing a bit of RAPTOR benchmarking now that the code is in better shape. It turns out that RAPTOR is slightly slower for small regions, but I think there is probably a bit more optimization that can be done.
  * 13:36 -!- jmaki [jmaki@nat/openplans.org/x-ovdsyizdbyfakfjt] has joined #opentripplanner
  * 13:37 &lt;novalis_dt&gt; I have not yet had the chance to benchmark large regions.
  * 13:37 &lt;demory&gt; i've been working on building the single OTP API endpoint using novalis_dt's proxy code  -- have a test version up covering about a half dozen cities and it's working great so far
  * 13:37 -!- brandonwillard [~bwillard@c-71-238-143-17.hsd1.mi.comcast.net] has joined #opentripplanner
  * 13:37 &lt;novalis_dt&gt; demory, awesome
  * 13:38 &lt;demory&gt; i'll probably wait until OTP 0.8 is ready before building it for all N America
  * 13:38 &lt;demory&gt; i also want to improve the OSM extract process first
  * 13:38 &lt;novalis_dt&gt; Also, I think I might submit a patch to keepright because I've noticed a weird OSM data error that I think it does not catch.
  * 13:38 &lt;mele&gt; novalis_dt what kind of error?
  * 13:38 &lt;novalis_dt&gt; mele, a way with the same node, twice, in a row
  * 13:39 &lt;novalis_dt&gt; It's not in Portland, don't worry
  * 13:39 &lt;mele&gt; oh, strange
  * 13:39 &lt;mele&gt; not sure how that would even happen
  * 13:39 &lt;novalis_dt&gt; I'm not either.
  * 13:40 &lt;novalis_dt&gt; What tool do you use to do your editing?
  * 13:40 &lt;grant_h&gt; we use JOSM
  * 13:40 &lt;mele&gt; probably a result of some bad automatic data wrangling
  * 13:41 &lt;novalis_dt&gt; I couldn't figure out how to fix the problem in JOSM
  * 13:41 &lt;novalis_dt&gt; Do you know how?
  * 13:41 &lt;mele&gt; i mean, delete the whole thing and redraw it
  * 13:41 &lt;mele&gt; otherwise who knows
  * 13:41 &lt;mele&gt; copy the tags over, etc
  * 13:41 &lt;novalis_dt&gt; Yow.
  * 13:41 &lt;mele&gt; or at least delete the node/nodes that you're having the problem with
  * 13:41 &lt;mele&gt; that might be enough
  * 13:42 &lt;novalis_dt&gt; Yeah, I couldn't do that because it's shared with another way, so I would have to recreate it
  * 13:42 &lt;novalis_dt&gt; I'm surprised that there aren't automated OSM-fixing bots
  * 13:42 &lt;mele&gt; there are a few actually
  * 13:42 &lt;mele&gt; but mostly they're tag-fixers
  * 13:43 &lt;novalis_dt&gt; If you can link me to one, maybe I can hack it to handle this case?
  * 13:43 &lt;mele&gt; hmm let me see
  * 13:44 &lt;grant_h&gt; In JOSM if you click the middle button on the mouse you can scroll through overlapping features
  * 13:44 &lt;abyrd&gt; I'm generating test feeds to test pickup/dropoff combinations, wheelchair boarding and headsigns at the per-trip and per-stop levels, bicycle-allowing trips, banned routes and trips, and multiple boarding search return values all with one feed that (and accompanying tests)
  * 13:45 &lt;novalis_dt&gt; Oh, OSM Inspector actually already handles that case.
  * 13:45 &lt;novalis_dt&gt; But of course they don't fix it
  * 13:45 &lt;mele&gt; novalis_dt http://wiki.openstreetmap.org/wiki/Bots 
  * 13:46 &lt;mele&gt; people generally don't like bots for doing geometry though
  * 13:46 &lt;novalis_dt&gt; This is more topology than geometry
  * 13:46 &lt;mele&gt; well anything other than tags, I mean
  * 13:48 &lt;grant_h&gt; novalis_dt: I don't know that I'm clear on the problem.  Is it that you have duplicate node both which are part of the same way and both of which are a part of other ways?
  * 13:48 &lt;grant_h&gt; *nodes
  * 13:48 &lt;novalis_dt&gt; Well, there's only one node
  * 13:48 &lt;novalis_dt&gt; But it appears twice in a way
  * 13:49 &lt;novalis_dt&gt; http://www.openstreetmap.org/browse/way/175548746 
  * 13:49 &lt;novalis_dt&gt; (look at the end of that way)
  * 13:51 &lt;demory&gt; ok, anything else on the osm issues?
  * 13:51 &lt;demory&gt; if not, can we talk about the 0.8 release schedule?
  * 13:52 &lt;novalis_dt&gt; Nothing here on that.
  * 13:52 &lt;demory&gt; ok. what else do we need/want to take care of for 0.8?
  * 13:53 &lt;demory&gt; i hope it can include a fix to #832 (the /routers bug), and the graph management API that we discussed yesterday abyrd
  * 13:53 &lt;novalis_dt&gt; I will work on #832
  * 13:54 &lt;abyrd&gt; demory, yes no problem.
  * 13:54 &lt;novalis_dt&gt; But first I want to address skywave's issue, because it seems potentially more serious
  * 13:54 &lt;demory&gt; for the rest of you, abyrd and i discussed adding API methods to explicitly add / remove graphs in multi graph setups
  * 13:54 &lt;abyrd&gt; I'll take care of the graph reload API.
  * 13:54 &lt;novalis_dt&gt; (which is why I got on this OSM thing)
  * 13:55 -!- FrankP [1815504e@gateway/web/freenode/ip.24.21.80.78] has joined #opentripplanner
  * 13:55 &lt;abyrd&gt; novalis_dt, since the way we map routers to graph objects is changing I can just hit #832 as well if you like
  * 13:55 &lt;novalis_dt&gt; abyrd, sure, if you feel like it
  * 13:56 &lt;novalis_dt&gt; That code was kind of a mess when I started messing with it, and I think I only made things worse
  * 13:56 &lt;demory&gt; ok, so once we've taken care of skywave's bug, #832, and the graph api, let'
  * 13:56 &lt;novalis_dt&gt; (not my finest moment)
  * 13:56 &lt;abyrd&gt; we agreed on functionality yesterday with demory
  * 13:56 &lt;demory&gt; sorry -- let's plan on doing a release
  * 13:57 &lt;demory&gt; is there anything else we want to include?
  * 13:57 &lt;abyrd&gt; our deployed OTP will manually register graphs as they are added and there will be an auto-scan flag for the common use case
  * 13:58 &lt;abyrd&gt; demory, just testing to make sure there aren't regressions with my recent changes (which there very well might be)
  * 13:59 &lt;abyrd&gt; when do you want to do the release, say early next week?
  * 13:59 &lt;demory&gt; that sounds good
  * 13:59 &lt;abyrd&gt; I want to make sure all the departure search stuff is working right via the TripTimes objects
  * 13:59 &lt;abyrd&gt; great
  * 13:59 &lt;demory&gt; i need a few days to work on the osm workflow stuff anyway
  * 14:00 &lt;demory&gt; that and the new release are the 2 things i want in place before trying a true continental OTP build
  * 14:00 &lt;abyrd&gt; let's shoot specifically for a deployable release on Wednesday unless some grave problem is uncovered
  * 14:01 &lt;demory&gt; ok, great
  * 14:02 &lt;demory&gt; alright, anything else for the check-in?
  * 14:03 &lt;grant_h&gt; I've been working on creating GTFS for some local ferries
  * 14:03 &lt;grant_h&gt; kpw: is it you that has done this before?
  * 14:04 &lt;grant_h&gt; I'm almost done, but am trying to decide how to deal with the stops times
  * 14:04 &lt;kpw&gt; grant_h, yeah
  * 14:04 &lt;grant_h&gt; it's a bit difficult because if there is no one waiting to ride the ferry it just stays put until someone shows up
  * 14:05 &lt;kpw&gt; we have an editor (and we've used this to create a ferry schedule in nyc)
  * 14:05 -!- brandonwillard [~bwillard@c-71-238-143-17.hsd1.mi.comcast.net] has quit [Ping timeout: 245 seconds]
  * 14:05 &lt;grant_h&gt; Does the one you were working with have a fixed schedule?
  * 14:06 &lt;novalis_dt&gt; Yeah, the NYC ferries are definitely fixed-schedule
  * 14:06 &lt;grant_h&gt; Ok, the ones in Oregon are just shuttles traveling back and forth over a couple hundred meters of the river
  * 14:07 &lt;kpw&gt; oh, yikes,
  * 14:07 &lt;kpw&gt; i can't see how you'd model that in gtfs
  * 14:07 &lt;kpw&gt; maybe just frequency based
  * 14:07 &lt;kpw&gt; with the "average"
  * 14:07 &lt;novalis_dt&gt; How long is the wait at max?
  * 14:07 &lt;kpw&gt; nubmer of trip length / boats serving
  * 14:08 &lt;kpw&gt; or, trip lenght + average wait
  * 14:08 &lt;grant_h&gt; its hard to say the max wait because sometimes traffic gets backed up
  * 14:08 -!- brandonwillard [~bwillard@c-71-238-143-17.hsd1.mi.comcast.net] has joined #opentripplanner
  * 14:09 &lt;novalis_dt&gt; I guess what I'm wondering is: could we model it as an OSM way?
  * 14:09 &lt;novalis_dt&gt; That's how Google sometimes models ferries IIRC
  * 14:10 &lt;novalis_dt&gt; http://goo.gl/maps/CwrIn 
  * 14:10 &lt;mele&gt; they're in there as OSM ways already to some extent... it would be cool if OTP could read tags about hours of operation for certain times of year and approx frequency
  * 14:10 &lt;novalis_dt&gt; OK, ticket it and I'll implement it when I get around to it.
  * 14:10 &lt;mele&gt; http://osm.org/go/WIC0UZxsP- 
  * 14:11 &lt;mele&gt; Awesome
  * 14:11 &lt;FrankP&gt; I don't think the Portland Aerial Tram is accurate ... they just divide up the hours of service into what they think a trip takes (2 trams, so 1-way trip length), and make it look pretty by rounding to a nice number like 0 or 5 -- http://trimet.org/schedules/w/t1208_1.htm 
  * 14:11 -!- githubbot [~githubbot@sh3.rs.github.com] has joined #opentripplanner
  * 14:11 -githubbot:#opentripplanner- [OpenTripPlanner] abyrd pushed 7 new commits to zmqUpdateStreamer: https://github.com/openplans/OpenTripPlanner/compare/d1b6217f25c2...15bf2fe4d62d 
  * 14:11 -githubbot:#opentripplanner- [OpenTripPlanner/zmqUpdateStreamer] increment after store - Andrew Byrd
  * 14:11 -githubbot:#opentripplanner- [OpenTripPlanner/zmqUpdateStreamer] remove qualifier - Andrew Byrd
  * 14:11 -githubbot:#opentripplanner- [OpenTripPlanner/zmqUpdateStreamer] add script to generate test GTFS, as well as generated GTFS - Andrew Byrd
  * 14:11 -!- githubbot [~githubbot@sh3.rs.github.com] has left #opentripplanner
  * 14:11 &lt;novalis_dt&gt; Is hour_on and hour_off standardized?
  * 14:11 &lt;mele&gt; We'd have to do some research about that first before writing up the ticket
  * 14:11 &lt;mele&gt; I'm not sure
  * 14:12 &lt;mele&gt; probably check out the ones in Europe and see how they're done too
  * 14:12 &lt;novalis_dt&gt; OK, I'll let you do the research, and I'll do the development :)
  * 14:12 &lt;mele&gt; Sounds like a plan!
  * 14:12 &lt;grant_h&gt; sorry my computer keeps freezing up,
  * 14:13 &lt;grant_h&gt; anyway, I'm getting some data about how long a trip takes, what times of the day/week there is traffic
  * 14:13 &lt;grant_h&gt; , and what the average wait is
  * 14:14 &lt;grant_h&gt; so should I continue working on the GTFS or is the plan to try route along the OSM data?
  * 14:15 &lt;novalis_dt&gt; Well, if GTFS doesn't make sense for the route (due to the on-demand nature), then maybe OSM is a better bet
  * 14:15 &lt;grant_h&gt; ok, sounds good
  * 14:16 &lt;novalis_dt&gt; OTOH, if you want to propose an on-demand option for GTFS, I'm sure GTFS-changes would be happy to hear it
  * 14:16 &lt;grant_h&gt; ok, i'll look inyo iy
  * 14:16 &lt;grant_h&gt; it
  * 14:18 &lt;novalis_dt&gt; Cool.  Anyone have anything else?
  * 14:19 &lt;demory&gt; nothing here