  * 13:31 &lt;demory&gt; ok, let's go ahead w/ the check in then
  * 13:31 &lt;novalis_dt&gt; I've been optimizing RAPTOR more. I've now got Southampton to the Bronx down to about a quarter of a second. Since New York is not so much of a challenge anymore, I've started expanding to Philly as well.
  * 13:31 &lt;novalis_dt&gt; Also I fixed a few random bugs.
  * 13:32 &lt;demory&gt; i've been focused mainly on the launch of bikeplanner.org, now live. this is the first deployment of the more generalized leaflet-based ui I've been working on
  * 13:33 &lt;novalis_dt&gt; I really like the new UI
  * 13:33 -!- FrankX [1815504e@gateway/web/freenode/ip.24.21.80.78] has joined #opentripplanner
  * 13:33 &lt;abyrd&gt; yeah, looks good
  * 13:34 &lt;demory&gt; novalis_dt, thanks! it's pretty similar in look/feel to the cibi.me one, but under the hood things are substantially different
  * 13:34 &lt;mattwigway&gt; will/does that front end support transit as well?
  * 13:34 &lt;demory&gt; this one should be easier to extend for other (non-bikeshare-specific) apps
  * 13:35 &lt;demory&gt; yep, that's the next step
  * 13:35 &lt;mattwigway&gt; neat!
  * 13:36 &lt;mattwigway&gt; The only thing is a spot for a geocoder; I think many times people don't know on a map where they're going (especially if its somewhere they haven't been before)
  * 13:36 &lt;mele&gt; +1
  * 13:37 &lt;abyrd&gt; I've just been trying to get our automated API docs and Javadocs generation back in order
  * 13:37 &lt;mattwigway&gt; demory: the first time I load up the page and plan a trip, instead of Quickest it says null in the triangle.
  * 13:37 &lt;abyrd&gt; it's been several versions since they've been updated, due to some quirks in Enunciate
  * 13:37 &lt;abyrd&gt; now that some of those have been fixed I can work around the others
  * 13:37 &lt;mele&gt; plus it still says "safest" -- isn't all the code @ bike friendly now ?
  * 13:38 &lt;abyrd&gt; other than that, this week I've been working on OTPProfiler (which will keep a database of performance characteristics so we can keep an eye on changes)
  * 13:38 &lt;abyrd&gt; cleaning up rough edges in Analyst code for loading/saving various formats
  * 13:39 &lt;demory&gt; mattwigway, good catch re the triangle. was just working on that widget earlier today.. should be a quick fix
  * 13:39 &lt;abyrd&gt; and mulling over the different options for concurrency control when receiving streams of stoptime updates
  * 13:40 &lt;novalis_dt&gt; abyrd, how's that going?
  * 13:40 &lt;abyrd&gt; fine, it's just a matter of choosing an approach that will stand up to future change
  * 13:41 &lt;novalis_dt&gt; Do your approaches allow binary search (or at least some sort of opimized search)?
  * 13:42 &lt;abyrd&gt; that's somewhat of a separate issue, but since arbitrary updates are allowed, you'd have to just add an indexing layer on top of the stoptime tables
  * 13:42 &lt;mattwigway&gt; demory, also, when I drag the start/end points the pickup/dropoff icons aren't hidden
  * 13:43 &lt;abyrd&gt; I'm seriously considering centralizing all the stop time information, versioning, and indexing in a single index
  * 13:43 &lt;FrankX&gt; demory, what's the url again...and repo url?
  * 13:43 &lt;novalis_dt&gt; abyrd, yeah, that's not crazy
  * 13:43 &lt;abyrd&gt; ie no decentralized pattern objects
  * 13:43 &lt;demory&gt; FrankX, you mean for the leaflet ui stuff?
  * 13:44 &lt;FrankX&gt; yes
  * 13:44 &lt;FrankX&gt; (I got here late and didn't see the url)
  * 13:44 &lt;abyrd&gt; board edges just say "considering what time it is, get me a departure on pattern P, and I'm working on graph version V"
  * 13:44 &lt;demory&gt; the repo, for now, is https://github.com/demory/cibi.me 
  * 13:44 &lt;demory&gt; i want to move it out of my personal account though
  * 13:45 &lt;demory&gt; also, bikeplanner.org is the current live deployment
  * 13:45 &lt;grant_h&gt; demory: the way this version of the trip planner kind of plans trips on the fly makes me think implementing draggable routes (where is the middle of the trip could be modified by clicking and dragging) wouldn't be too difficult on something like this, is that the case?
  * 13:46 &lt;abyrd&gt; novalis_dt, the big decision is whether it's acceptable to add a level of indirection even in the most common case where you aren't receiving updates
  * 13:47 &lt;novalis_dt&gt; I don't think the indirection is the major pain point
  * 13:47 &lt;novalis_dt&gt; I think it's the search.
  * 13:47 &lt;demory&gt; grant_h, you mean intermediate points? i think OTP only supports that for walk/bike trips. but sure, that could be suported in this UI
  * 13:48 &lt;mattwigway&gt; I've been working on compressing out transfer time in Analyst, building whole search trees that are reversed optimized.
  * 13:49 &lt;mattwigway&gt; Which has been harder than it sounds, but abyrd and novalis_dt have helped a lot and I think I'm close.
  * 13:50 &lt;grant_h&gt; demory: yeah intermediate points, but also with the ability to see how the route is modified (on the fly) as you move the intermediate point around on the map, google maps has this in their bike planner
  * 13:50 &lt;grant_h&gt; and its something users request of us quite a bit
  * 13:52 &lt;mattwigway&gt; it's harder with transit, but IIRC we discussed this once before and someone proposed having a fast calculation that just weighted streets with transit very low (i.e. preferred them) and then did a full trip plan when they drop the point.
  * 13:53 &lt;novalis_dt&gt; Yeah, that's not crazy
  * 13:53 &lt;mele&gt; we just haven't seen a UI implementation of intermediate points for even biking/walking over here, and we'd love to
  * 13:53 &lt;abyrd&gt; mattwigway, that sort of reduces the feature to pure eye candy though
  * 13:53 &lt;mattwigway&gt; I think you suggested it.
  * 13:53 &lt;mattwigway&gt; yes, but once you drop it it's useful.
  * 13:55 &lt;abyrd&gt; well I know people like visual cues, so I'm not saying it's pointless. Just that in terms of reliable information, updating the path only after you drop the pointer is about the same.
  * 13:56 &lt;mattwigway&gt; true.
  * 13:56 &lt;mattwigway&gt; But for a transit trip, you need more than just the map anyhow.
  * 13:56 &lt;mattwigway&gt; actually, novalis_dt, with RAPTOR could we do full trip plans in real time?
  * 13:57 &lt;novalis_dt&gt; Not yet
  * 13:57 &lt;novalis_dt&gt; But I am making continuous speed improvements
  * 13:57 &lt;novalis_dt&gt; My code change last night was pretty major, but for some reason, there's one trip that it actually makes worse
  * 13:57 &lt;mattwigway&gt; how does it behave with the infrequent regional service case?
  * 13:58 &lt;novalis_dt&gt; Very well
  * 13:58 &lt;mattwigway&gt; nice!
  * 13:58 &lt;novalis_dt&gt; Yeah, it's a big win
  * 13:58 -!- janinge [~janinge@80.202.237.51] has quit [Quit: janinge]
  * 13:59 -!- janinge [~janinge@51.80-202-237.nextgentel.com] has joined #opentripplanner
  * 13:59 &lt;demory&gt; mattwigway, the "Quickest / null" issue is fixed now, thanks for catching
  * 13:59 &lt;mattwigway&gt; sure thing.
  * 13:59 &lt;abyrd&gt; novalis_dt, once you are happy with the performance, I'd like to use the Raptor branch to try out OTPProfiler
  * 14:00 &lt;mattwigway&gt; also, with really long trips, clicking shared bike doesn't seem to work.
  * 14:00 &lt;demory&gt; mattwigway, I'm having trouble recreating this one though: "also, when I drag the start/end points the pickup/dropoff icons aren't hidden"
  * 14:00 &lt;novalis_dt&gt; abyrd, definitely.  How is profiler coming?
  * 14:00 &lt;novalis_dt&gt; I would love to use it locally instead of my current ad-hoc method
  * 14:01 &lt;mattwigway&gt; so, if you have a shared bike trip, and drag the end, the route disappears but the pickup/dropoff don't until the new trip plan is returned.
  * 14:01 &lt;demory&gt; oh, i see
  * 14:01 &lt;mattwigway&gt; ok, that third one I just mentioned is working now.
  * 14:01 &lt;abyrd&gt; I need to lower the total batch size as I mentioned (only try all permutations on non-random trips)
  * 14:02 &lt;abyrd&gt; it will only support one graph at a time right now (I have endpoints coded for Portland)
  * 14:02 &lt;mele&gt; mattwigway & demory : both disappear for me in firefox
  * 14:02 &lt;mele&gt; when i start dragging
  * 14:02 &lt;mattwigway&gt; it'd be neat if there was a way to plan a new trip without refreshing/manually editing the hash.
  * 14:02 &lt;abyrd&gt; and there's no web (or other) frontend to make plots etc. but you can always do queries directly on the database
  * 14:03 &lt;novalis_dt&gt; That's cool
  * 14:03 &lt;mattwigway&gt; nothing disappears until I finish dragging or a new trip plan comes back in FF 13 on Ubuntu 12.04
  * 14:03 &lt;mele&gt; oh nm now it's doing the same thing
  * 14:03 &lt;abyrd&gt; novalis_dt, I'll try to have something more polished for beginning of next week
  * 14:03 &lt;mele&gt; seems to go back and forth a bit
  * 14:04 &lt;novalis_dt&gt; cool