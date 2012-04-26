  * [13:40] &lt;FrankP&gt; .
  * [13:40] &lt;FrankP&gt; what do folks think about the line "Least traffic" in place of "Safest" for the bike triangle?  http://maps5.trimet.org/otp.html?mode=BICYCLE
  * [13:41] &lt;mele_&gt; YES
  * [13:41] &lt;FrankP&gt; Should I make this an OTP project change, or local to TriMet?
  * [13:41] &lt;andrewbyrd&gt; streets with designated bike lanes don't necessarily have the least traffic...
  * [13:42] &lt;FrankP&gt; (for English...possibly Spanish in the future)
  * [13:42] &lt;mele_&gt; yes but our weights already account for that
  * [13:42] &lt;mele_&gt; secondary, primary roads have more traffic & higher penalties
  * [13:42] &lt;mele_&gt; i think that's the description we've been looking for
  * [13:43] &lt;novalis_dt&gt; The only difference is to the description?
  * [13:43] &lt;FrankP&gt; It's the Marketing department asking for the change...I could honestly give a rat's ..., but...
  * [13:43] &lt;mele_&gt; no i think it's a good idea
  * [13:43] &lt;mele_&gt; safest has never been quite right for me
  * [13:44] &lt;novalis_dt&gt; It certainly clarifies that you're not talking about odds of being mugged.
  * [13:44] &lt;mele_&gt; right, without having to put a separate line in the FAQ about what "safest" means
  * [13:45] &lt;FrankP&gt; Less traffic == dark alley (sometimes)
  * [13:45] &lt;novalis_dt&gt; I would prefer to keep "safest" because I think otherwise people will think we are incorporating realtime traffic data
  * [13:45] &lt;novalis_dt&gt; Maybe we should just call it "Bike lanes"
  * [13:45] &lt;mele_&gt; but it's not bike lanes....
  * [13:45] &lt;novalis_dt&gt; Well, it's partly that.
  * [13:45] &lt;grant_h_&gt; what if we used "bike friendly"
  * [13:46] &lt;novalis_dt&gt; That sounds good.
  * [13:47] &lt;mele_&gt; works for me... now will it work for marketing?
  * [13:47] &lt;FrankP&gt; Imagining the possible translations of "Bike friendly" makes me laugh a bit.
  * [13:47] &lt;novalis_dt&gt; Contains hoards of helpful bicycles just waiting to carry you wherever you would like to go!
  * [13:47] &lt;FrankP&gt; Bicellete mon amore
  * [13:48] &lt;mele_&gt; bicycle-loving streets?
  * [13:48] &lt;novalis_dt&gt; (sorry, hordes)
  * [13:48] &lt;novalis_dt&gt; No, maybe I just can't spell
  * [13:49] &lt;novalis_dt&gt; Anyway
  * [13:49] &lt;novalis_dt&gt; I would take "bike friendly" in trunk, but I just don't want something that implies that we know anything about realtime traffic.
  * [13:49] &lt;FrankP&gt; スーパー素晴らしいバイクのパートナーと親友
  * [13:49] &lt;novalis_dt&gt; And I'll take anything at all if I am outvoted :)
  * [13:49] &lt;FrankP&gt; Super terrific bike partner and best friend
  * [13:49] &lt;novalis_dt&gt; Wakarimasen!
  * [13:51] &lt;novalis_dt&gt; Anyway, so I've been back at area routing.   Thanks so much for all the good examples
  * [13:51] &lt;novalis_dt&gt; They're really helping me smoke out bugs
  * [13:51] &lt;novalis_dt&gt; Especially http://www.openstreetmap.org/browse/relation/1967631
  * [13:52] &lt;grant_h_&gt; haha, yeah I mapped some extra features in that area to make it a little more interesting
  * [13:53] &lt;novalis_dt&gt; Fortunately, a bug in OTP meant that I redownloaded those tiles!
  * [13:53] &lt;novalis_dt&gt; (yes, I will be fixing that bug)
  * [13:55] &lt;novalis_dt&gt; Anyone else have anything!
  * [13:55] &lt;novalis_dt&gt; er ?
  * [13:55] &lt;FrankP&gt; Dave, is there anything I need to do to activate areas?  My lastest /test graph seems to snap to roads (1000' feet away) in the few tests I've tried.
  * [13:56] &lt;novalis_dt&gt; snap what to roads?
  * [13:56] &lt;novalis_dt&gt; oh, if your starting point is inside an area?
  * [13:56] &lt;novalis_dt&gt; The version of OTP that's on git only does area=yes ways
  * [13:57] &lt;FrankP&gt; Ah, right ... areas have to be defined in OSM...sorry, not sure if Forest park / Zoo are defined as such.
  * [13:57] &lt;novalis_dt&gt; Not relations with type=multipolygon area=yes
  * [13:57] &lt;novalis_dt&gt; Try Pioneer Square
  * [13:57] &lt;mele_&gt; that's a little iffy though because I already drew footways all through it
  * [13:57] &lt;novalis_dt&gt; oh.
  * [13:58] &lt;mele_&gt; ... so it's not really a pure area
  * [13:58] &lt;mele_&gt; i drew a lot of footways in ped areas over the last several months to make sure they'd work...
  * [13:59] &lt;FrankP&gt; yeah, that works...
  * [13:59] &lt;FrankP&gt; (or maybe it's one of Mele'
  * [14:00] &lt;novalis_dt&gt; You can actually route through the Starbucks in the northwest of Pioneer Square
  * [14:00] &lt;novalis_dt&gt; There isn't a footpath there of course
  * [14:09] * demory (demory@nat/openplans.org/x-essgtrxlacnenuqk) has joined #opentripplanner
  * [14:09] &lt;novalis_dt&gt; hey demory.  We were about finished up, but if you want to jump in, this is the moment!
  * [14:09] &lt;demory&gt; hey folks, sorry, had a meeting run long
  * [14:10] &lt;demory&gt; i'll check in quickly
  * [14:11] &lt;demory&gt; mainly working on next stage of Deployer work, including experimenting with multiple graph OTP to allow sharing of instances between deployments
  * [14:11] &lt;demory&gt; also working on the new website still, hope to launch that for real in the next week
  * [14:12] &lt;demory&gt; that's really it for me -- otherwise just busy w/ meetings in NYC this week
  * [14:12] &lt;demory&gt; novalis_dt can you send me a transcript of the full chat?
  * [14:12] &lt;novalis_dt&gt; demory, sure.
  * [14:12] &lt;demory&gt; great, thanks
  * [14:12] &lt;novalis_dt&gt; And I just got what looks like a better set or area routes: http://novalis.org/bugs/vizgui-rose-quarter.png
  * [14:13] &lt;novalis_dt&gt; (notice that there are no paths from the convex points of the multipolygon except where those have connected outer edges
  * [14:14] &lt;kpw&gt; novalis_dt, how are things looking now on area routing? more work to be done or are you feeling good about the progress at this stage?
  * [14:14] &lt;novalis_dt&gt; kpw, I could commit this now and we would have an improvement over what is in trunk
  * [14:14] &lt;novalis_dt&gt; (as of about three minutes ago)
  * [14:14] &lt;novalis_dt&gt; I have a few more things to check
  * [14:14] &lt;kpw&gt; ok
  * [14:15] &lt;kpw&gt; just curious what the next steps are 
  * [14:15] &lt;novalis_dt&gt; (1) Matt pointed out an area in CA that was broken; I need to check it with the new code.
  * [14:15] &lt;novalis_dt&gt; It might be fixed by Laurent's epsilon change
  * [14:15] &lt;novalis_dt&gt; (2) I should probably do an all-pairs SPT across only the points connected to outgoing edges and remove unused edges
  * [14:16] &lt;novalis_dt&gt; If you look at the link, you can see that there are many edges connected to that concave areas on the rightof the larger shape.
  * [14:16] &lt;novalis_dt&gt; Some of those are necessary, but most are not
  * [14:17] &lt;FrankP&gt; We had a TriMet employee complain rather loudly that OTP was giving weird results…he was typing time as 133 pm … I added code to hopefully handle such situations.  (Also handles military time now).  http://maps5.trimet.org/otp.htm
  * [14:18] &lt;FrankP&gt; (BTW, prior to yesterday, 133 pm would probably default to now and/or ???)
  * [14:18] &lt;novalis_dt&gt; Saw that checkin -- excellent.  Now we just need to handle "teatime" and "beer o'clock"
  * [14:19] &lt;FrankP&gt; Beer thirty
  * [14:19] &lt;novalis_dt&gt; I have been very patiently waiting to start hacking on the geocoder because there are so many good fictional addresses to add as easter eggs.
  * [14:20] &lt;andrewbyrd&gt; and what we call military time in the US is what the rest of the world uses for all public transit schedules :)
  * [14:21] &lt;FrankP&gt; Yeah, I'm surprised at all the talk about dates recently that no one's mentioned time...
  * [14:21] &lt;kpw&gt; novalis_dt, great! do you have a sense of how much more time you'll need to wrap up those items?
  * [14:21] &lt;kpw&gt; i'd love to see this roled into our next release if possible
  * [14:22] &lt;novalis_dt&gt; kpw, I'm going to look at Matt's area right now.  That's the one with unknown unknowns
  * [14:22] &lt;novalis_dt&gt; The all-pairs shortest-path reduction thing will take less than a day.
  * [14:23] &lt;novalis_dt&gt; But first I will commit all of these changes!
  * [14:24] &lt;novalis_dt&gt; Oh, andrewbyrd, what's the command to run enunciate again?
  * [14:30] &lt;andrewbyrd&gt; novalis_dt, it's bound to the site phase. should be "mvn site", but let me check
  * [14:30] &lt;FrankP&gt; demory, we're going to change "Safest" to "Bike friendly" in the triangle, ala http://maps5.trimet.org/otp.html?mode=BICYCLE ... unless someone objects.
  * [14:31] &lt;FrankP&gt; (global change to the English translation ... Spanish may follow)
  * [14:31] &lt;mele_&gt; don't forget the drop-down too
  * [14:32] &lt;mele_&gt; and were we ever going to change the colors? we'll talk about it later I guess. we had some feedback from sight-impaired that the yellow is very hard to see
  * [14:33] &lt;mele_&gt; & give everything a little more contrast from background
  * [14:33] &lt;andrewbyrd&gt; novalis_dt, yes it's,  mvn site, resulting docs are in OpenTripPlanner/target/site/apidocs
  * [14:33] &lt;novalis_dt&gt; thanks
  * [14:34] &lt;demory&gt; FrankP, sounds good to me (re "bike friendly")
  * [14:34] &lt;FrankP&gt; thanks...so let it be written then...
  * [14:35] &lt;demory&gt; so the others will remain "Quickest" and "Flattest"?
  * [14:36] &lt;demory&gt; Or should they be just "Quick" and "Flat" to go along w/ "Friendly"?
  * [14:36] &lt;novalis_dt&gt; Maybe we should change them to "Quick" and "Flat"
  * [14:36] &lt;novalis_dt&gt; Jinx!
  * [14:36] &lt;demory&gt; ha
  * [14:36] &lt;mele_&gt; yeah i think that's better too
  * [14:37] &lt;FrankP&gt; What does our poet laureate think...Grant?
  * [14:37] &lt;demory&gt; we are both believers in parallel construction I see
  * [14:37] &lt;grant_h_&gt; sounds good to me!
  * [14:37] &lt;FrankP&gt; (Grant came up with Bike friendly)
  * [14:38] &lt;FrankP&gt; Should I also change the drop down to Quick trip ?
  * [14:38] &lt;novalis_dt&gt; Sure.
  * [14:38] &lt;FrankP&gt; (Applies to transit)
  * [14:38] &lt;novalis_dt&gt; Also, you should change "fewest transfers" to a checkbox
  * [14:38] &lt;novalis_dt&gt; Since that's what it is internally
  * [14:39] &lt;novalis_dt&gt; (well, internally it's a penalty, so it would really be a slider, but the checkbox is saner)
  * [14:39] &lt;FrankP&gt; Hm...so a number slide on the number of transfers you're willing to endure
  * [14:40] &lt;novalis_dt&gt; Well, there's that, but that's a hard limit and we tend to prefer soft limits
  * [14:40] &lt;novalis_dt&gt; The other is the transferPenalty
  * [14:40] &lt;novalis_dt&gt; Which is how much boardings beyond the first cost (in addition to any other of their costs)
  * [14:41] &lt;andrewbyrd&gt; ideally we should have a bank of sliders labeled "transferring is as annoying as walking for X minutes", etc. :)
  * [14:41] &lt;novalis_dt&gt; And then you'll need a Ph.D in transportation planning to use our software...
  * [14:41] &lt;novalis_dt&gt; :)
  * [14:41] &lt;FrankP&gt; Phd ... push here, dummy
  * [14:44] &lt;andrewbyrd&gt; "Advanced options: I personally find that the annoyance of transferring grows (check one) linearly, geometrically"
  * [14:45] &lt;mele_&gt; hah
  * [14:45] &lt;novalis_dt&gt; "In accordance with a function which I will now draw in this canvas"
  * [14:45] &lt;novalis_dt&gt; "Let me just upload a Mathematica worksheet"
  * [14:53] &lt;FrankP&gt; One last time...this is what I'm going to check in to the English translation:  http://maps5.trimet.org/otp.html?mode=BICYCLE
  * [14:54] &lt;mele_&gt; great
  * [14:54] &lt;novalis_dt&gt; The sliders seem broken for me?
  * [14:54] &lt;novalis_dt&gt; oh, they're not sliders
  * [14:54] &lt;novalis_dt&gt; Duh.
  * [14:55] &lt;novalis_dt&gt; Hm.  I wonder how many other people try that.
  * [14:55] &lt;novalis_dt&gt; (otherwise looks good)
  * [14:56] &lt;demory&gt; hmm, that had never occured to me but I can see how one might make that assumption
  * [14:57] &lt;demory&gt; perhaps something less slider-like would be better. let me give it some thought..
  * [14:58] &lt;novalis_dt&gt; Of course adjusting one slider would have to do something to the other two, and it's not really clear what
  * [14:59] &lt;andrewbyrd&gt; keep the combination affine while respecting the ratio between the two sliders you were not moving.
