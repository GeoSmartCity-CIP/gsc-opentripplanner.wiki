  * 13:32 &lt;demory&gt; hi everyone
  * 13:32 &lt;novalis_dt&gt; Hi!
  * 13:32 &lt;demory&gt; mele grant_h, think we should wait for Frank?
  * 13:33 &lt;mele&gt; yeah, probably. looks like he's just been pushing some commits so i imagine he'll be right in
  * 13:34 &lt;demory&gt; ok
  * 13:35 &lt;mele&gt; Our big release is very soon so Frank has been working on getting all of the T-s crossed and I-s dotted
  * 13:36 -!- FrankP [1815504e@gateway/web/freenode/ip.24.21.80.78] has joined #opentripplanner
  * 13:37 &lt;demory&gt; alright, why don't we get started
  * 13:37 &lt;demory&gt; i think we have everyone -- kpw is off this week btw
  * 13:37 &lt;demory&gt; my update -- just updated deployer to 0.7.10 and am currently rebuilding the DC bikeshare graph -- hopefully will fix the elev-related issues kpw was having earlier. also working on a blog post about recent updates. otherwise focused on general deployer stuff and the leaflet-based ui work
  * 13:37 &lt;novalis_dt&gt; I've been working on optimizing and improving RAPTOR.  There have been a few big wins so far: (1) reusing walking SPTs between rounds, (2) more aggressive target bounding (this reduces the number of alternate paths found but is probably worth it), some micro-optimizations in board/alight (which will even help non-raptor code), and, most significantly (architecturally), replacing the edge-based graph with a plain graph and usin
  * 13:37 &lt;novalis_dt&gt; g an edge-based Dijkstra (what pgRouting calls "shooting star").  Looking at the heatmap of the search space, I'm still seeing a lot of time spent in midtown, so I'm trying another variant of Tim Merrifield's heuristic to try to improve target bounding.  If target bounding were strong enough, I could attempt to build some bidirectionality into the search to find some bounding path earlier.
  * 13:38 &lt;novalis_dt&gt; (I've also fixed some misc bugs in other areas)
  * 13:39 &lt;FrankP&gt; just added an example base layer to config.js that shows how to limit the extent of the map (in answer to a user question).
  * 13:39 &lt;abyrd&gt; novalis_dt, sounds interesting
  * 13:40 &lt;novalis_dt&gt; abyrd, for what it's worth, the edge-based graph uses about 30% more time than the plain graph.
  * 13:41 &lt;abyrd&gt; so it is both faster and conceptually simpler. sounds like a win.
  * 13:42 &lt;novalis_dt&gt; Yeah.
  * 13:42 &lt;novalis_dt&gt; The one bad thing is that it requires some changes to our state model
  * 13:43 &lt;abyrd&gt; I have been looking at input data for bicycle routing in Paris, including elevation data sets. Also looking at input data for the new york study and how to prep/filter it.
  * 13:43 &lt;abyrd&gt; Currently adapting the service ID refactor to the realtimeStoptimes branch
  * 13:43 &lt;abyrd&gt; novalis_dt, what must change in the state model?
  * 13:44 &lt;novalis_dt&gt; abyrd, we need to be able to clone/edit states outside a traversal
  * 13:44 &lt;novalis_dt&gt; Because when we are done traversing an edge, we need to generate new states for each of the following edges, with different costs depending on turn angles
  * 13:44 &lt;abyrd&gt; oh right, you mentioned that when I was in the office
  * 13:46 &lt;novalis_dt&gt; Yeah.
  * 13:46 &lt;novalis_dt&gt; So, one question that all of this Raptor stuff brings up is: what is a good path?
  * 13:47 &lt;novalis_dt&gt; Raptor, by default, finds the earliest arrival
  * 13:47 &lt;novalis_dt&gt; Well
  * 13:47 &lt;novalis_dt&gt; It finds the earliest arrival in under N boardings
  * 13:48 &lt;novalis_dt&gt; And along the way, it finds all pareto-optimal paths between (boardings, walk distance, arrival time)
  * 13:48 &lt;novalis_dt&gt; I have pruned this by assuming that the worst total time allowable is no more than 1.5x the first-found (lowest transfers) path
  * 13:49 &lt;novalis_dt&gt; Anyway, so I get a bunch of paths which go some distance out of the way to avoid walking
  * 13:49 &lt;novalis_dt&gt; Does this make any sense?
  * 13:49 &lt;novalis_dt&gt; What sorts of paths do people actually want to see?
  * 13:49 &lt;demory&gt; so, the core raptor algorithm doesn't take into account user prefs for transfers vs time, walking dist, etc?
  * 13:50 &lt;novalis_dt&gt; demory, it takes into account max walk distance
  * 13:50 &lt;demory&gt; it just generates every logical path, and then we choose from those?
  * 13:50 &lt;demory&gt; ok
  * 13:50 &lt;mele&gt; I guess we just need to define how far we're willing to go out of the way to avoid walking/how much extra time on the bus for xx distance walking
  * 13:51 &lt;demory&gt; but we can still have a user preference for transfers vs. travel time, and use that to inform which path(s) we return
  * 13:51 &lt;novalis_dt&gt; mele, by default, presently, walking time is considered 2x as bad as all other time
  * 13:51 &lt;novalis_dt&gt; demory, yes, we could do that, to prune the list of paths.
  * 13:51 &lt;novalis_dt&gt; The other question is when we cut off the searches. Search proceeds in order of number of boardings.  So, first we find pure-walk trips, then one-boarding trips, and so on
  * 13:52 &lt;novalis_dt&gt; The number of transfers we allow is the major contributor to  compute time
  * 13:52 &lt;mele&gt; ok great, so it's not sticking to that, or is it?
  * 13:52 &lt;novalis_dt&gt; Right now, it's finding all combinations of earliest arrival/short walk
  * 13:52 &lt;novalis_dt&gt; (within some epsilon)
  * 13:53 &lt;demory&gt; would it make sense to have user-specified weighted preferences (a la the bike triangle)?
  * 13:53 &lt;demory&gt; a transit triangle? :)
  * 13:53 &lt;novalis_dt&gt; It would only sort of make sense
  * 13:53 &lt;novalis_dt&gt; That is, we could use that to sort the paths found
  * 13:54 &lt;novalis_dt&gt; Also, the nontransit portion already uses the bike triangle, for what that's worth.
  * 13:54 &lt;demory&gt; yeah, that's true
  * 13:55 &lt;demory&gt; also, currently OTP will ignore the max walk if no results are found at first, right? would that be the same w/ raptor?
  * 13:56 &lt;novalis_dt&gt; We would have to rerun the search
  * 13:56 &lt;novalis_dt&gt; But I think it would tend to be fast
  * 13:56 &lt;demory&gt; ok
  * 13:57 &lt;novalis_dt&gt; The typical problem with short walk distances is that they don't get you out of your origin/destination space
  * 13:57 &lt;novalis_dt&gt; And that will be discovered pretty immediately by raptor.
  * 13:59 &lt;demory&gt; ok, so we could just double the walk radius, and if still no results, double again, etc..
  * 13:59 &lt;novalis_dt&gt; Yes, which is what we do now
  * 13:59 &lt;demory&gt; maybe cap that at 2 or 3 passes
  * 14:00 &lt;demory&gt; so, say we stick w/ the existing inputs -- shortest trip vs fewest transfers, and max walk/bike. (plus the bike prefs, if applicable)
  * 14:00 &lt;novalis_dt&gt; Well, "fewest transfers" is not a real preference
  * 14:00 &lt;novalis_dt&gt; We implement that with a vast transfer penalty
  * 14:01 &lt;novalis_dt&gt; I actually did see raptor find the insane min-transfer route that I love so much
  * 14:02 &lt;novalis_dt&gt; We definitely would use the transfer penalty if we decide to rank returned paths by weight.  We just have to make sure not to cut off the search just because some paths have been found
  * 14:02 &lt;novalis_dt&gt; in the case where the found paths are all insane
  * 14:02 &lt;novalis_dt&gt; What defines "insane" is an interesting question, however.
  * 14:02 &lt;FrankP&gt; Dave, where did Raptor come from?  Any links to a paper describing the algorithm?
  * 14:02 &lt;novalis_dt&gt; FrankP, yes, there's a paper.  It's from Microsoft Research
  * 14:03 &lt;novalis_dt&gt; http://research.microsoft.com/apps/pubs/default.aspx?id=156567 
  * 14:03 &lt;novalis_dt&gt; The thing that the paper does not really address is how "footpaths" (in its terminology) work.
  * 14:03 &lt;FrankP&gt; thanks
  * 14:04 &lt;novalis_dt&gt; But the reason that the algorithm works well for cases like wilsonville-&gt;sandy is that it goes in order of number of boardings rather than absolute weight.  And since there is some path with relatively few transfers between those two places, it does find that path.
  * 14:06 &lt;demory&gt; so when you say "goes in order of # of boardings" what does that mean? does it mean it considers all 0-transfer trips first, then 1-transfer, etc.?
  * 14:06 &lt;novalis_dt&gt; Exactly.
  * 14:07 &lt;demory&gt; yeah, this actually sounds similar in some ways to the approach i took when I wrote my 1st trip planner in Atlanta (I did a presentation on that at the last workshop in Portland)
  * 14:08 &lt;demory&gt; so, if a user wants a "fewest transfer" trip, we can just stop after the first "round" that produces any results, right?
  * 14:08 &lt;novalis_dt&gt; We could
  * 14:08 &lt;demory&gt; and return the "best" one of those (by time)
  * 14:08 &lt;novalis_dt&gt; But nobody really wants that
  * 14:08 &lt;demory&gt; well, technically that is the fewest-transfer trip, right?
  * 14:08 &lt;novalis_dt&gt; The "fewest transfers" route from Grand Army Plaza to 28th & lex is:
  * 14:08 &lt;abyrd&gt; actually, I think people often do really want least transfers as long as the trip is not totally insane
  * 14:08 &lt;novalis_dt&gt; Wait until 1:00am.  Then the 4 train will be running local.
  * 14:09 &lt;demory&gt; ok. isee
  * 14:09 &lt;novalis_dt&gt; Whereas the reasonable path is: take the 2/3 to the 4/5 to the 6.  These are all across-the-platform transfers
  * 14:09 &lt;abyrd&gt; you just need to apply some sanity checks to the first result you get back. if it fails then try more transfers.
  * 14:09 &lt;novalis_dt&gt; And another option is: take the Q to the 6
  * 14:10 &lt;abyrd&gt; of course one criterion is how much worse the 0-transfer trip is than the 1+ transfer trips... which you'll never know unless you find them
  * 14:10 &lt;novalis_dt&gt; Exactly.
  * 14:11 &lt;abyrd&gt; but assuming the 0-transfer trip is not insane (which could be judged almost entirely on the wait time for boarding) the user will be happy with that result
  * 14:12 &lt;novalis_dt&gt; Yeah.
  * 14:12 &lt;novalis_dt&gt; And we don't have to prune out insane waits if all of our waits turn out to be insane.
  * 14:12 &lt;novalis_dt&gt; Like, if you plan a trip at 1:00am almost anywhere in Portland, you're going to be waiting 4 hours until the system starts up again
  * 14:14 &lt;novalis_dt&gt; So, yeah, that will definitely help
  * 14:15 &lt;demory&gt; so, likewise, if someone wants the "fastest trip" result, are there cases where the literal fastest trip is not actually what makes sense to return?
  * 14:15 &lt;novalis_dt&gt; demory, when it involves six transfers
  * 14:15 &lt;novalis_dt&gt; To go a tiny distance
  * 14:15 &lt;abyrd&gt; and I really do think it's as simple as examining wait time to decide whether to proceed with more transfers
  * 14:16 &lt;abyrd&gt; yeah, I think you definitely want some kind of combined weight to order all the pareto-optimal options
  * 14:16 &lt;novalis_dt&gt; What's a "reasonable" wait time?
  * 14:16 &lt;novalis_dt&gt; Just to put some numbers on it: a long trip (southampton to the bronx) at 11am.  3 boardings: 1 second.  5 boardings: 3.5 seconds.  Of course I expect to get both of these numbers down.
  * 14:16 &lt;abyrd&gt; and I suspect that trip planner users will not want to set those parameters themselves
  * 14:16 &lt;abyrd&gt; weighting transfers, walking, etc. properly is part of the trip planner design
  * 14:17 &lt;novalis_dt&gt; Yep
  * 14:17 &lt;novalis_dt&gt; And our current weighting system is pretty good
  * 14:17 &lt;abyrd&gt; people are more personally involved with the safety and energy expenditure of biking, so enjoy setting those params, but not in transit
  * 14:17 &lt;novalis_dt&gt; And since the way I have implemented raptor produces a traditional path, we have those weightings
  * 14:18 &lt;abyrd&gt; cool, then the simplest thing to do is return pareto-optimal paths in order of generalized cost, just like MOA*
  * 14:19 &lt;novalis_dt&gt; OK.
  * 14:19 &lt;abyrd&gt; with the slight difference that in RAPTOR you don't know that you've found the lowest generalized cost until you iterate all the way up to max transfers
  * 14:20 &lt;abyrd&gt; whereas MOA* will always spit out paths in that order
  * 14:20 &lt;novalis_dt&gt; Right.
  * 14:20 &lt;novalis_dt&gt; But probably weight can be used to bound the search
  * 14:20 &lt;novalis_dt&gt; Just as we now do for walk distance and time
  * 14:20 &lt;demory&gt; btw, how is max_transfers determined? that heavily influences the overall running time right?
  * 14:20 &lt;novalis_dt&gt; I think I tried a variant of that and it didn't improve speed, but I will try again because I have made a bunch of changes since
  * 14:21 &lt;novalis_dt&gt; demory, yes, it's huge
  * 14:21 &lt;abyrd&gt; but usually you can get up to 3+ transfers very quickly right? you'd only have to bail early for really awful searches.
  * 14:21 &lt;novalis_dt&gt; demory, almost all of the compute time happens in later rounds
  * 14:21 &lt;demory&gt; yeah, that makes sense
  * 14:21 &lt;novalis_dt&gt; abyrd, well, "very quickly" is relative, but basically, yes
  * 14:22 &lt;abyrd&gt; later rounds are what, &gt;3 or something crazy like the 8 in the paper?
  * 14:22 &lt;novalis_dt&gt; I  don't recall exactly how they define rounds
  * 14:22 &lt;novalis_dt&gt; For us, max rounds = max transfers + 2
  * 14:22 &lt;abyrd&gt; well, I can judge from your numbers above (1 vs 3.5 sec)
  * 14:23 &lt;novalis_dt&gt; That's +1 for the zero-transfer case and +1 because n transfers = n+1 boardings
  * 14:23 &lt;abyrd&gt; right
  * 14:23 &lt;novalis_dt&gt; My numbers are in terms of transfers
  * 14:23 &lt;novalis_dt&gt; so, 3 transfers -&gt; 4 boardings -&gt; 5 rounds
  * 14:24 &lt;abyrd&gt; as for what constitutes insane wait time, that's hard to define. I think it's going to be determined through experience, but I'd start with something like 1 hour.
  * 14:25 &lt;novalis_dt&gt; 1 hour total?
  * 14:25 &lt;abyrd&gt; or how about the lowest route frequency in the graph, plus a few minutes?
  * 14:25 &lt;novalis_dt&gt; The lowest frequency will likely be &gt; 12 hours
  * 14:25 &lt;novalis_dt&gt; because routes run differently at night
  * 14:25 &lt;novalis_dt&gt; That late-night 4 only runs for like 4 hours total.
  * 14:26 &lt;abyrd&gt; I was thinking of during the day, not over service day boundaries, but still there could be a service that only runs twice a day
  * 14:26 &lt;abyrd&gt; so yeah that idea is out
  * 14:26 &lt;novalis_dt&gt; Yeah, pretty often the first/last runs of the day are special
  * 14:27 &lt;abyrd&gt; I'd say anything that involves waiting an hour or more for the first boarding is a but crazy
  * 14:27 &lt;abyrd&gt; and should only be returned if all other options involve waiting that much
  * 14:28 &lt;novalis_dt&gt; Yeah, that's fair.
  * 14:28 &lt;abyrd&gt; or paths that involve waiting more than ah hour (or whatever arbitrary value we choose) for /any one/ boarding
  * 14:29 &lt;novalis_dt&gt; Yeah, that's fair.
  * 14:29 &lt;abyrd&gt; those should all be a hint to try another round
  * 14:29 &lt;abyrd&gt; up to your absolute max
  * 14:30 &lt;demory&gt; so maybe insane wait time is defined relatively, i.e.  &gt; 1 hr more than median wait time of all trips returned?
  * 14:30 &lt;novalis_dt&gt; all trips returned when?
  * 14:31 &lt;novalis_dt&gt; Like, ever?
  * 14:32 &lt;demory&gt; well, for a given search
  * 14:32 &lt;novalis_dt&gt; Here, we're contemplating when to stop the search early, tho.
  * 14:34 &lt;demory&gt; so, take the case of the 2am search in Portland, when every trip will have like a 4+ hr wait
  * 14:34 &lt;abyrd&gt; hey, following discussion on transit-developers, OTP Deployer and Analyst are both mentioned in the draft TRB paper just posted by Aaron Antrim and Sean Barbeau
  * 14:34 &lt;novalis_dt&gt; Awesome.
  * 14:34 &lt;novalis_dt&gt; demory, ah, for a given start time
  * 14:34 &lt;demory&gt; normally, seeing those waits would normally tell us to keep doing more rounds, right?
  * 14:35 &lt;demory&gt; but in this case we're never going to do better than that
  * 14:35 &lt;novalis_dt&gt; Normally in A*?
  * 14:35 &lt;novalis_dt&gt; Or in raptor?
  * 14:35 &lt;demory&gt; so, i mean in raptor
  * 14:35 &lt;novalis_dt&gt; Yeah, we could definitely use time of day information for that
  * 14:35 &lt;novalis_dt&gt; That's going to be hard to benchmark, but probably reasonable in practice.
  * 14:35 &lt;abyrd&gt; in the case where low-transfers results have a lot of waiting, we have to do more rounds to verify that they are not insane, in the given context
  * 14:40 &lt;demory&gt; so, just so i understand -- we're talking about having typical waits for, say, each hour of the day and using that as a baseline for evaluating trips returned for a given search at that time?
  * 14:41 &lt;novalis_dt&gt; I think that sounds like a good idea
  * 14:41 &lt;novalis_dt&gt; Just to tell you when to keep searching after you find N paths
  * 14:42 &lt;demory&gt; isn't there also geographic component -- i.e. in NYC at 2am, typical waits in Manhattan (where trains still run every 30 min) are going to differ considerably compared to a more suburban area (where the next bus isn't until 6am)
  * 14:42 &lt;novalis_dt&gt; Yes.
  * 14:42 &lt;novalis_dt&gt; But if we ignore that, we will still probably get good results
  * 14:43 &lt;demory&gt; ok.
  * 14:44 &lt;demory&gt; i need to step away for an errand pretty soon
  * 14:45 &lt;demory&gt; but sounds like you are making good progress on this
  * 14:45 &lt;novalis_dt&gt; OK, let's call this a day.
  * 14:45 &lt;demory&gt; ok, thanks