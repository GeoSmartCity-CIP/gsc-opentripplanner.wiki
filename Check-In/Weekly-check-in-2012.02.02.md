  * 13:30 &lt;novalis_dt&gt; Good afternoon, everyone.
  * 13:30 &lt;demory&gt; good morning/afternoon/evening everyone
  * 13:31 &lt;mattwigway&gt; Morning
  * 13:31 &lt;mele&gt; Hi everybody
  * 13:31 &lt;andrewbyrd&gt; Hi
  * 13:31 -!- pj_______ [465a8742@gateway/web/freenode/ip.70.90.135.66] has joined #opentripplanner
  * 13:31 &lt;grant_h&gt; hey guys
  * 13:31 &lt;demory&gt; are we expecting Frank to join? should we give him another minute?
  * 13:32 &lt;novalis_dt&gt; I've got to run a bit early for a doctor's appointment, so if there's anything you want to ask me specifically, please do it early.
  * 13:32 &lt;demory&gt; ok
  * 13:32 &lt;demory&gt; well let's get started then
  * 13:32 &lt;demory&gt; let's do quick check ins first
  * 13:32 &lt;demory&gt; I've been feeling a little under the weather this week, so not as much progress as I'd like, but I have been working on a couple things. On OTPSetup, I'm working w/ Evan at OP on getting the network architecture to a point where public addressing can be done consistently.
  * 13:33 &lt;demory&gt; Also, have uploaded some initial work on a leaflet based front end for visualizing the graph internals: https://github.com/demory/otp-visualizer 
  * 13:33 &lt;demory&gt; that's it from me, for now
  * 13:34 &lt;novalis_dt&gt; I've been working on trying to merge geometries for the system map view.  Unfortunately, it's going a bit slow.
  * 13:34 &lt;novalis_dt&gt; I may try another approach if this fails.
  * 13:36 &lt;pj_______&gt; grant finished a first version of the accessibility presentation
  * 13:36 &lt;pj_______&gt; it's going through a revision but maybe he can send it to you guys once he's done.
  * 13:36 &lt;novalis_dt&gt; I actually read that first version
  * 13:36 &lt;pj_______&gt; nice
  * 13:36 &lt;novalis_dt&gt; I wanted to discuss it, if you guys are interested
  * 13:36 &lt;demory&gt; yeah we saw the one you sent yesterday
  * 13:36 &lt;mele&gt; yeah please
  * 13:36 &lt;mattwigway&gt; Very nice.
  * 13:36 &lt;pj_______&gt; way to include me on that email grant. ;-P
  * 13:37 &lt;pj_______&gt; input?
  * 13:37 &lt;novalis_dt&gt; So, I think if you're going to do all the research on station accessibility, you should individually tag each feature, if that's possible
  * 13:37 &lt;novalis_dt&gt; Rather than simply giving a number
  * 13:37 &lt;pj_______&gt; we already have the station data
  * 13:37 &lt;pj_______&gt; it's in our own database
  * 13:37 &lt;pj_______&gt; not osm
  * 13:37 &lt;mele&gt; yeah well the problem is TriMet doesn't want to have to maintain it in OSM
  * 13:37 &lt;mele&gt; right
  * 13:38 &lt;mele&gt; so the number will be automatically generated from the TM database
  * 13:38 &lt;novalis_dt&gt; Would we be able to get access to the raw data instead?
  * 13:38 &lt;novalis_dt&gt; Here's the reasoning
  * 13:38 &lt;grant_h&gt; right, the ratings won't actually be in osm
  * 13:38 &lt;pj_______&gt; who's we?
  * 13:38 &lt;novalis_dt&gt; A bus shelter only helps when you are waiting for a bus
  * 13:38 &lt;pj_______&gt; the developers?
  * 13:38 &lt;pj_______&gt; or the users?
  * 13:38 &lt;novalis_dt&gt; Well, the graph builder process
  * 13:39 &lt;pj_______&gt; aw, ok
  * 13:39 &lt;mele&gt; could the graph builder maybe read it from GTFS?
  * 13:39 &lt;novalis_dt&gt; Sure.
  * 13:39 &lt;pj_______&gt; but is that info in GTFS?
  * 13:39 &lt;mattwigway&gt; Depending on the user, other things may be more or less important as well, for instance a wheelchair user doesn't need seating at the stop.
  * 13:39 &lt;pj_______&gt; or just at Trimet?
  * 13:39 &lt;mele&gt; ok we may be able to do it that way. I think it is to some extent
  * 13:39 &lt;novalis_dt&gt; So, we want to prefer stops with landing pads for both boarding and alighting, but we want to only prefer stops with shelters for boarding.
  * 13:40 &lt;pj_______&gt; that's a good point
  * 13:40 &lt;pj_______&gt; yeah, if otp can consider that stuff... it might be better
  * 13:40 &lt;novalis_dt&gt; Yeah, since we're already generating highly individualized trip plans, we might as well have all the bells and whistles
  * 13:40 &lt;pj_______&gt; ha, ok
  * 13:41 &lt;pj_______&gt; and as for osm data, that part has the ability to expand
  * 13:41 &lt;pj_______&gt; when users start adding in crossings
  * 13:41 &lt;pj_______&gt; and stuff
  * 13:41 &lt;novalis_dt&gt; So far, we're not really sure how to deal with crossing and curb cut data.
  * 13:41 &lt;pj_______&gt; was that in the presentation much? otp reading crossings with wheelchar=yes
  * 13:41 &lt;pj_______&gt; well, we were thinking of making the tag wheelchair=yes applying to crosswalks that have curb cuts on both ends
  * 13:41 &lt;novalis_dt&gt; The presentation mentioned that as a more time-intensive approach
  * 13:41 &lt;pj_______&gt; and then also tagging the nodes
  * 13:41 &lt;pj_______&gt; but not requiring otp to read the nodes
  * 13:41 &lt;novalis_dt&gt; But said that you would be focused on stations/stops for now
  * 13:41 &lt;mele&gt; well we would be doing it only around the stops, yes
  * 13:42 &lt;pj_______&gt; yes
  * 13:42 &lt;pj_______&gt; and if users add in crosswalks with wheelchair=yes/no, then great
  * 13:42 &lt;pj_______&gt; otp could hopefully read that too
  * 13:42 &lt;novalis_dt&gt; Do you have any wheelchair=no crosswalks?
  * 13:42 &lt;pj_______&gt; not yet
  * 13:42 &lt;mele&gt; we have none of either yet
  * 13:42 &lt;pj_______&gt; but that will be the next setep
  * 13:42 &lt;pj_______&gt; we just started this project funding
  * 13:42 &lt;novalis_dt&gt; Do you know of any areas in the system that are not accessible?
  * 13:42 &lt;mele&gt; ... too many :)
  * 13:43 &lt;pj_______&gt; ha, yes. mostly outside portland city limits
  * 13:43 &lt;novalis_dt&gt; I think I would like to see a bunch of examples to get a better handle on things.
  * 13:43 &lt;pj_______&gt; i bet grant has a bunch of pictures
  * 13:43 &lt;pj_______&gt; you mean, in terms of amenities listed in the trimet database, right?
  * 13:43 &lt;pj_______&gt; cuz osm doesn't have much data
  * 13:43 &lt;novalis_dt&gt; Well, whatever you expect the code to handle
  * 13:44 &lt;grant_h&gt; I have a few others that we're in the presentation, but i think the pictures in there give a pretty good idea of the range of stop conditions
  * 13:44 &lt;demory&gt; one thing we discussed earlier was setting up a wiki page on accessibility issues -- would be a good place to compile pics, examples, etc
  * 13:44 &lt;pj_______&gt; even though supposedly, all our stops are ada accessible...
  * 13:44 &lt;pj_______&gt; on github?
  * 13:44 &lt;demory&gt; yeah
  * 13:44 -!- FrankP [d819d21d@gateway/web/freenode/ip.216.25.210.29] has joined #opentripplanner
  * 13:44 &lt;pj_______&gt; ok
  * 13:45 &lt;pj_______&gt; i bet grant would love to do that
  * 13:45 &lt;pj_______&gt; :0
  * 13:45 &lt;pj_______&gt; i mean, :)
  * 13:45 &lt;demory&gt; there is some other work on the topic we could include, like Sean Barbeau's earlier work on crosswalk encoding
  * 13:45 &lt;novalis_dt&gt; grant_h, so, just to be clear, we're not expecting to handle curb cuts or more generally sidewalks/crossing streets in the code yet?
  * 13:45 &lt;demory&gt; i am happy to set up the page
  * 13:46 &lt;grant_h&gt; yes, no curb cuts for right now
  * 13:46 &lt;demory&gt; but if you have local examples you can add (or send to me) that would be great
  * 13:46 &lt;pj_______&gt; what about crosswalks?
  * 13:46 &lt;pj_______&gt; i feel like we were on the fence about that
  * 13:46 &lt;mele&gt; no i think we do want to do that, but we don't need it right this second
  * 13:46 &lt;grant_h&gt; the idea behind adding footways/crosswalks to osm around stops is just to make the itinerary a little more detailed in those areas
  * 13:46 &lt;mele&gt; right
  * 13:46 &lt;pj_______&gt; ok
  * 13:47 &lt;novalis_dt&gt; Well, crosswalks are ordinary ways, so they'll be handled
  * 13:47 &lt;mele&gt; yeah we'd try to put all of the info as tags in ways
  * 13:47 &lt;novalis_dt&gt; And we already handle wheelchair=no
  * 13:47 &lt;pj_______&gt; sweet
  * 13:47 &lt;mele&gt; what does wheelchair=no do currently?
  * 13:47 &lt;novalis_dt&gt; It marks the street segment as not accessible
  * 13:47 &lt;mele&gt; ah ok
  * 13:47 &lt;novalis_dt&gt; And so if you're planning a wheelchair trip, it will not use that segment
  * 13:47 &lt;mele&gt; we wouldn't want to prohibit but put some penalty
  * 13:48 &lt;novalis_dt&gt; I assumed that wheelchair=no meant that there was a step or something
  * 13:48 &lt;novalis_dt&gt; Maybe wheelchair=caution for a penalty?
  * 13:48 &lt;grant_h&gt; we were thinking it could mean no curbcut in some caes
  * 13:48 &lt;pj_______&gt; we should research more on tags
  * 13:48 &lt;pj_______&gt; that could be sustainable
  * 13:48 &lt;mele&gt; right, the problem is sometimes there's no other way but a nearby driveway or something like that
  * 13:48 &lt;mele&gt; yeah
  * 13:48 &lt;pj_______&gt; and then let you know
  * 13:49 &lt;novalis_dt&gt; Yeah, that sounds like wheelchair=caution to me.
  * 13:49 &lt;pj_______&gt; we don't want to start adding tags that aren't used b/c users will change it
  * 13:49 &lt;novalis_dt&gt; Or something like that
  * 13:49 &lt;mele&gt; yeah we definitely need to do more tag research
  * 13:49 &lt;pj_______&gt; "subjective" tags are contradictory
  * 13:49 &lt;grant_h&gt; and we don't want to completely cuts users off from a stop with the wheelchair=no tag, just guide them to a better footpath if there is one
  * 13:49 &lt;pj_______&gt; before dt leaves, we have a question about elevation and bridges i think.
  * 13:50 &lt;pj_______&gt; i mean, once we're done with accessibility
  * 13:50 &lt;novalis_dt&gt; There's "limited"
  * 13:50 &lt;novalis_dt&gt; (on the wiki)
  * 13:50 &lt;mele&gt; oh right, yes there is a bridge question
  * 13:51 &lt;pj_______&gt; oo, limited. yeah, we'll look at that.
  * 13:51 &lt;pj_______&gt; mele, you ask it, you were in contact with alexis
  * 13:51 &lt;novalis_dt&gt; There's also the possibility of adding wheelchair:description to the warnings
  * 13:51 &lt;novalis_dt&gt; Does that sound useful?
  * 13:51 &lt;mele&gt; yeah so we need a refresher for how elevation is calculated over bridges
  * 13:52 &lt;mele&gt; i remember you guys saying before that the same elevation was assumed from the start to the end of a bridge
  * 13:52 &lt;novalis_dt&gt; I think that's what we do.
  * 13:52 &lt;novalis_dt&gt; Well
  * 13:52 &lt;novalis_dt&gt; The slope is assumed to be zero.
  * 13:52 &lt;mele&gt; Ah, I see
  * 13:52 &lt;mele&gt; the issue is we have a few bridges made out of several segments
  * 13:53 &lt;mele&gt; some of them definitely have higher high-points than others
  * 13:53 &lt;mele&gt; I'm wondering if there's some way we can better capture that, whether that's some change to OSM or the graph
  * 13:53 &lt;pj_______&gt; is there a bridge elevation dataset?
  * 13:53 &lt;pj_______&gt; anywhere?
  * 13:53 &lt;mattwigway&gt; An OSM level map would let you do that.
  * 13:54 &lt;mele&gt; but they're all at the same OSM "level"
  * 13:54 &lt;mele&gt; generally
  * 13:54 &lt;mele&gt; the thing is "flattest" routes seem to go on the Morrison bridge too often
  * 13:54 &lt;pj_______&gt; you mean, using layers?
  * 13:54 &lt;novalis_dt&gt; Ah, and the Morrison bridge has a big hump?
  * 13:54 &lt;mele&gt; yes in that it starts a lot lower and then it's assumed to not have a slope when it does do some climbing
  * 13:55 &lt;novalis_dt&gt; Ok, yeah, that's bad.
  * 13:55 &lt;mattwigway&gt; Layers &lt;&gt; levels &lt;&gt; level_maps in OSM. A level map could be used, but the bump in the middle would mean a new level (not necessarily a new layer)
  * 13:55 &lt;mele&gt; so yeah i'd just like us to start thinking about some solutions to this
  * 13:55 &lt;pj_______&gt; you think the counties have bridge elevations?
  * 13:55 &lt;pj_______&gt; could we make a tag?
  * 13:55 &lt;mele&gt; oh yeah bridge elevation info probably exists somewhere
  * 13:55 &lt;novalis_dt&gt; So, OSM has an elevation tag already.
  * 13:55 &lt;pj_______&gt; ok
  * 13:55 &lt;mattwigway&gt; That's better than a level map, then.
  * 13:55 &lt;pj_______&gt; we should get the data and put it in
  * 13:55 &lt;pj_______&gt; and then get otp to read it
  * 13:55 &lt;pj_______&gt; and wa la
  * 13:56 &lt;novalis_dt&gt; OK.
  * 13:56 &lt;pj_______&gt; MAGIC
  * 13:56 &lt;novalis_dt&gt; I guess the tag needs to be on the nodes
  * 13:56 &lt;pj_______&gt; but otp doesn't read nodes
  * 13:56 &lt;novalis_dt&gt; Yet.
  * 13:56 &lt;mele&gt; Would it? or could it work on the middle segment?
  * 13:56 &lt;pj_______&gt; we could put it on the nodes and middle segment at first
  * 13:56 &lt;pj_______&gt; until otp jumps to the next level of NODE READING
  * 13:57 &lt;novalis_dt&gt; This set of changes will be a bit complex, but definitely doable
  * 13:57 &lt;mattwigway&gt; Unified node reading would be great. I read nodes for levels in my elevators-new branch now.
  * 13:58 &lt;mele&gt; ok, great well keep us up to date and we'll wrangle that data together
  * 13:58 &lt;novalis_dt&gt; Oh, then I'll definitely wait for matt's branch to hit.
  * 13:58 &lt;mattwigway&gt; But it'd be prettier if there was a standard way to do it.
  * 13:58 &lt;pj_______&gt; the elevation tags look like propsed
  * 13:58 &lt;andrewbyrd&gt; There were also problems elsewhere, where the segment marked as a bridge begins and ends in a trench or drop-off.
  * 13:58 &lt;pj_______&gt; *proposed
  * 13:58 &lt;andrewbyrd&gt; This does affect "flattest" search results.
  * 13:59 &lt;mele&gt; could we assume a steady slope from bridge start spot to highest elev segment generally? hmm... yeah, we all still need to think about this a bit more
  * 13:59 &lt;novalis_dt&gt; Ah, there's http://wiki.openstreetmap.org/wiki/Key:ele 
  * 13:59 &lt;mattwigway&gt; Generally I think it's a kind of arc, maybe a parabola or an inverted catenary?
  * 13:59 &lt;pj_______&gt; ah ok
  * 14:00 &lt;mele&gt; right, yeah that would be more correct
  * 14:00 &lt;novalis_dt&gt; Anything that involves multiple edges gets complex
  * 14:00 &lt;novalis_dt&gt; My ideal would be to find a simple approximation
  * 14:00 &lt;novalis_dt&gt; So, use the OSM ele tags to override the NED.
  * 14:01 &lt;mele&gt; right
  * 14:01 &lt;novalis_dt&gt; Which would give straight slopes rather than catenaries.
  * 14:01 &lt;mattwigway&gt; Probably linear is good enough, maybe linear*1.33 or something to approximate max slope.
  * 14:01 &lt;novalis_dt&gt; Flattest is a total hack anyway.
  * 14:01 &lt;mele&gt; haha shhhh :)
  * 14:01 &lt;novalis_dt&gt; I mean, we're already approximating all the slopes of roads as straight
  * 14:01 &lt;mele&gt; as long as it ends up generally intuitively true i'm fine with it
  * 14:02 &lt;novalis_dt&gt; That's my view too
  * 14:02 &lt;mattwigway&gt; If there's a significant difference, linear is going to be fine. If there's not it doesn't matter.
  * 14:03 &lt;novalis_dt&gt; Great.  Anything else on elevation?
  * 14:03 &lt;demory&gt; so would we be overriding ned w/ osm ele values anywhere they appear, or only on bridge edges?
  * 14:03 &lt;novalis_dt&gt; demory, I would say anywhere
  * 14:04 &lt;novalis_dt&gt; On the theory that people would not have tagged the OSM unless they knew what they were doing
  * 14:04 &lt;pj_______&gt; ha
  * 14:04 &lt;mele&gt; ok sounds like there's kind of a plan now, so that's great. let us know when some changes are made and how to go about tagging them.
  * 14:04 &lt;pj_______&gt; we'll find out
  * 14:04 &lt;mele&gt; haha yep pj
  * 14:04 &lt;demory&gt; ok. maybe at least throw a graph builder warning if there is a significant difference
  * 14:04 &lt;novalis_dt&gt; demory, there will be on bridges, tho, correctly
  * 14:04 &lt;demory&gt; w/ non-bridge/tunnel edges
  * 14:05 &lt;novalis_dt&gt; demory, that is hard, because the OSM tags are processed at a completely different time than the elevation
  * 14:05 &lt;demory&gt; hmm
  * 14:06 &lt;demory&gt; ok, never mind about the warnings
  * 14:06 &lt;novalis_dt&gt; FrankP, let me know which of these features I should actually be working on.
  * 14:07 &lt;andrewbyrd&gt; we could keep the osm tags in the graph's debug info, associated with the edges, at least through the building process. serializing that could then be optional.
  * 14:07 &lt;novalis_dt&gt; Oh, yeah.
  * 14:07 &lt;novalis_dt&gt; Good call.
  * 14:07 &lt;FrankP&gt; Okay...I'll get back to you (it's up to Bibi ... I'm just a coal shoveller)
  * 14:08 &lt;mele&gt; ha then what are we shoveling, FrankP ? :)
  * 14:08 &lt;FrankP&gt; BTW, novalis_dt, about issue https://github.com/openplans/OpenTripPlanner/issues/595 ... does the OBA gtfs parser allow extra columns that are not in the gtfs spec? 
  * 14:09 &lt;novalis_dt&gt; Yes.
  * 14:09 &lt;novalis_dt&gt; But I think this is caused by a comma inside a field
  * 14:09 &lt;novalis_dt&gt; It's quoted, but maybe OBA-GTFS doesn't handle that?
  * 14:09 &lt;FrankP&gt; right...
  * 14:09 &lt;novalis_dt&gt; right, meaning you have noticed that it doesn't handle it?
  * 14:10 &lt;andrewbyrd&gt; novalis_dt: I noticed some really specific problem with commas in the CSV parser
  * 14:10 &lt;novalis_dt&gt; Looks like the spec allows quoted items
  * 14:10 &lt;andrewbyrd&gt; trying to remember what it was
  * 14:10 &lt;FrankP&gt; no...that I understand what the problem might (or might not) be...
  * 14:10 &lt;andrewbyrd&gt; I even submitted a bug report at one time I think
  * 14:10 &lt;novalis_dt&gt; Hm.
  * 14:11 &lt;novalis_dt&gt; There were some bugs about trailing commas, but this is different
  * 14:13 &lt;andrewbyrd&gt; Ah, it wasn't a bug in the parser, it was a bug in the feed. RFC 4180 doesn't allow spaces after commas.
  * 14:13 &lt;novalis_dt&gt; This one is a bug in the parser, I'm pretty sure
  * 14:13 &lt;novalis_dt&gt; oh, wait, no it's not
  * 14:13 &lt;novalis_dt&gt; That's exactly what's going on here!
  * 14:14 &lt;andrewbyrd&gt; Patch: when in state DATA either ignore spaces when (token.length() == 0), or (again when when in state DATA) issue a warning when (token.length() != 0) and the next character is a quote.
  * 14:15 &lt;novalis_dt&gt; I think that's a reasonable thing to do.
  * 14:15 &lt;andrewbyrd&gt; That will handle the broken CSV, but technically the grammar does not allow spaces after commas.
  * 14:15 &lt;novalis_dt&gt; andrewbyrd, are you looking at the code now?
  * 14:16 &lt;andrewbyrd&gt; no, I just pulled up the email I wrote at the time
  * 14:16 &lt;novalis_dt&gt; Ah.
  * 14:17 &lt;andrewbyrd&gt; Well, now I'm looking at it.
  * 14:17 &lt;novalis_dt&gt; OK, so we never patched it. But we know that Google's validator accepts it
  * 14:17 &lt;novalis_dt&gt; That is, their internal tool and the public one.
  * 14:17 &lt;novalis_dt&gt; So we should patch it.
  * 14:18 &lt;novalis_dt&gt; I will do that later today.
  * 14:19 &lt;novalis_dt&gt; Ok, gotta run.
  * 14:19 &lt;andrewbyrd&gt; But the CSV reader is in OBA, that's why I didn't change it before.
  * 14:20 &lt;demory&gt; ok thanks novalis_dt
  * 14:21 &lt;demory&gt; anyone have anything else? (re my email, let's defer the time-based restriction issue to another chat, it's not urgent)
  * 14:21 &lt;mattwigway&gt; I've done a bit with analyst this week, it seems very useful.
  * 14:21 &lt;andrewbyrd&gt; My update: I've added colormap and analysis type selection to Analyst, using the layers and styles WMS parameters.
  * 14:22 &lt;mattwigway&gt; andrewbyrd's changes to allow grayscale wms allow some heavy duty GIS-based analysis.
  * 14:22 &lt;andrewbyrd&gt; The backend can now draw a linear combination of 2 rasters, with methods for subtraction and potential path area built on top.
  * 14:22 &lt;mattwigway&gt; I'll share my maps when I'm happy with them.
  * 14:22 &lt;andrewbyrd&gt; So two layers other then basic travel time are available, using a destination time/place.
  * 14:22 &lt;andrewbyrd&gt; Added draggable origin/destination markers to the client -- the way it's set up now makes for a good demo. Assuming 90 minutes to get from point A to point B, it alpha-masks the map according to how much time you have to perform an activity along the way, at each point.
  * 14:23 &lt;mele&gt; ooo fancy
  * 14:23 &lt;andrewbyrd&gt; Also finished cleaning up my branch, fixing a couple of bugs. I would like to cut a release first in case someone is depending on the current version.
  * 14:23 &lt;mele&gt; can we take a look at that in our test version soon, Frank?
  * 14:23 &lt;mattwigway&gt; your branch of OTP, or of analyst, andrew?
  * 14:23 &lt;mele&gt; oh nm that's analyst, sorry
  * 14:23 &lt;andrewbyrd&gt; branch of OTP.
  * 14:24 &lt;andrewbyrd&gt; mele: you can throw an analyst layer into an OTP client with no problem
  * 14:24 &lt;mattwigway&gt; Cool, don't let my elevator work hold you up on that-my schedule has veritably exploded this week.
  * 14:24 &lt;andrewbyrd&gt; You just need two servers.
  * 14:24 &lt;mele&gt; oh great, awesome
  * 14:24 &lt;mattwigway&gt; Out of curiosity, can OTP and analyst share the same in-memory graph? I still only have 3GB of RAM and can't run both at once.
  * 14:25 &lt;andrewbyrd&gt; mattwigway: nope
  * 14:25 &lt;mattwigway&gt; Fair enough.
  * 14:25 &lt;mattwigway&gt; Not worth the time to work on it, I should just get more memory.
  * 14:25 &lt;demory&gt; andrewbyrd so you've confirmed that for sure?
  * 14:26 &lt;andrewbyrd&gt; I looked into that this week. Webapps each have their own classloader, and cannot share objects. It's intentionally designed that way.
  * 14:26 &lt;demory&gt; ok
  * 14:26 &lt;demory&gt; well good to know
  * 14:26 &lt;mattwigway&gt; Has there been any talk of arrive-by tiles for analyst?
  * 14:26 &lt;andrewbyrd&gt; You can get around it, but it means defeating what is basically a security feature, and asking other people to do so.
  * 14:28 &lt;andrewbyrd&gt; mattwigway: yes, we also need arrive-by to do the potential path area correctly. I need to rework a couple of components to get that working.
  * 14:29 &lt;demory&gt; also is there a way to specify banned routes in analyst?
  * 14:29 &lt;demory&gt; i'd like to recreate the purple line demo at analyst.otp.org using the new code
  * 14:30 &lt;demory&gt; (i suppose i could have two separate instances running at once w/ different graphs, but that seems rather wasteful)
  * 14:30 &lt;andrewbyrd&gt; mattwigway: I do think it's questionable to have two copies of the graph in memory to run analyst and OTP together... will keep thinking about how to address modular server functionality.
  * 14:31 &lt;andrewbyrd&gt; demory: I would like to just allow tacking full OTP route planner query strings on raster requests.
  * 14:32 &lt;demory&gt; ok
  * 14:32 &lt;andrewbyrd&gt; but I would like to share code between OTP and analyst to handle turning those queries into TraverseOptions and initial states.
  * 14:32 &lt;andrewbyrd&gt; so need to do a little refactoring.
  * 14:33 &lt;demory&gt; well for the time being I may just replace the demo w/ the current version of analyst, it still is a big step up visually
  * 14:33 &lt;andrewbyrd&gt; if you want to do a demo soon I can just hack something in for proof of concept.
  * 14:34 &lt;andrewbyrd&gt; demory: out of the box it gives ever higher resolution at increasing zoom level, so it takes a while for the tile cache to warm up.
  * 14:35 &lt;andrewbyrd&gt; if you prefer to trade off resolution for fast response, I can show you how to stick a cache in front of the sample generator that will do so.
  * 14:36 &lt;demory&gt; ok, that would be good, but maybe let's put this off until next week? I want to knock out this OTPsetup stuff first
  * 14:36 &lt;FrankP&gt; One thing from me:  Multiple agencies in a single Graph has caused me problems every time I've tried (the latest being this week) https://github.com/openplans/OpenTripPlanner/issues/594.  It's not a priority here (e.g., I don't have the time to even debug).  But I hate having a conversation with other agencies about how we could do a regional site, and then we can't.  I'm just wondering if we have a larger problem here (or is 
  * 14:37 &lt;andrewbyrd&gt; demory: sure no problem
  * 14:39 &lt;demory&gt; FrankP, what are the specific routing issues you're running into?
  * 14:40 &lt;andrewbyrd&gt; FrankP: i saw that ticket and was also wondering what specific problems you were having.
  * 14:40 &lt;demory&gt; on the deployed site now, is there a particular trip I should try?
  * 14:40 &lt;mattwigway&gt; I've done multi-agency graphs before (Muni and BART) without incident.
  * 14:40 &lt;FrankP&gt; Sorry about that...let me get a few example trips in that ticket.
  * 14:41 &lt;FrankP&gt; Basically, the routing has many obvious errors when planning trips from one agency to the next.
  * 14:41 &lt;mattwigway&gt; Hmmm... don't know if I tried trips with both muni and bart - let me go in the back room and start up the other server to try it.
  * 14:42 &lt;FrankP&gt; Like showing trips that on TriMet routes, but with Salem/Cherriots times and stops, etc...
  * 14:43 &lt;FrankP&gt; mattwigway...knowing that you have success would be good to know (and feel free to email me your graph-builder.xml if you can)
  * 14:43 &lt;demory&gt; yeah i'm noticing some weirdness w/ trips from portland to salem
  * 14:43 &lt;demory&gt; we did try a 3-agency deployment in Chicago when testing OTPsetup, and it seemed to work OK
  * 14:43 &lt;demory&gt; though I didn't test extensively
  * 14:44 &lt;demory&gt; i can actually fire that back up pretty quickly
  * 14:44 &lt;andrewbyrd&gt; FrankP - maybe has to do with agency name collisions.
  * 14:44 &lt;andrewbyrd&gt; since it's likely that there are routes with the same name at several agencies.
  * 14:44 &lt;FrankP&gt; Yeah, I don't know.  Here's a simple trip is having problems: http://maps5.trimet.org/otp?submit&purl=/or&fromPlace=45.522429562221,-122.67574920654&toPlace=44.941194005302,-122.99503936761 
  * 14:45 &lt;FrankP&gt; In that one, Andrew, it's just saying take the TriMet 44 down to Salem (but no other transfer, etc...   And no other agency has a line 44, I believe.
  * 14:46 &lt;mele&gt; yeah, that's no good
  * 14:47 &lt;andrewbyrd&gt; FrankP, I'll need to build the graph and take a look in detail, but  I an idea what might be happening, will look into it later.
  * 14:48 &lt;demory&gt; fyi, here is that chicago one: http://ec2-174-129-44-94.compute-1.amazonaws.com:8080/opentripplanner-webapp/ 
  * 14:48 &lt;demory&gt; multi-agency (e.g. metra to cta) trips seem to be working ok
  * 14:48 &lt;mattwigway&gt; Mine is starting up now, I'll give a screenshot in a moment.
  * 14:48 &lt;andrewbyrd&gt; I had similar problems with New York -- stops getting mixed between agencies.
  * 14:51 &lt;FrankP&gt; Thanks Guys...good knowing that others have had some success.  And again, it's not a priority for us now (but I'm happy to put the bug in your ears on this one ... I'm happy to help debug).  Finally, it could be a data issue, since none of these GTFSs (except for TriMet) have been tested with OTP.
  * 14:51 &lt;demory&gt; i may also use Portland/Salem as a test case for otpsetup, see if I get the same thing
  * 14:51 &lt;demory&gt; since i'm doing testing w/ that now anyway
  * 14:52 &lt;demory&gt; ok anything else for the chat?
  * 14:53 &lt;FrankP&gt; Thanks David...yeah, please let me know...   Nothing else from me.
  * 14:53 &lt;demory&gt; will do
  * 14:53 &lt;mattwigway&gt; Here's my graph-builder: https://gist.github.com/f65aa9faecf6747fbc78 
  * 14:54 &lt;FrankP&gt; (thanks Matt ... happy to see default agency id works multiple times...that was failing for me, and might be one issue)
  * 14:57 &lt;demory&gt; ok if there's nothing else I think we're done for today. thanks everyone!
  * 14:58 &lt;andrewbyrd&gt; OK, bye everyone.
  * 14:58 &lt;mele&gt; thanks guys!
