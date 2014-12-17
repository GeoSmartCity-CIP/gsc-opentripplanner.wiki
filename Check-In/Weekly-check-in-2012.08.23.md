  * 13:33 &lt;novalis_dt&gt; Shall we get started on a meeting?
  * 13:33 &lt;demory&gt; sure. mattwigway let's come back to the aws setup after
  * 13:33 &lt;demory&gt; hello everyone
  * 13:34 &lt;demory&gt; great news on the kickstarter campaign! thanks for everyone's support there
  * 13:35 &lt;demory&gt; my update: mostly working on data workflow stuff for the iOS / OTP North America app
  * 13:35 &lt;novalis_dt&gt; I've been getting RAPTOR ready to merge, by doing a bunch of cleanup and also adding in the missing features.  The current performance story is that it is 3x as fast in Portland, and even better in NYC.
  * 13:35 &lt;novalis_dt&gt; mele, would you be willing to run some tests on it?
  * 13:35 &lt;mele&gt; Absolutely!
  * 13:35 &lt;mattwigway&gt; novalis_dt, does it get faster (relative to A*) the larger the area?
  * 13:36 &lt;novalis_dt&gt; mattwigway, yes
  * 13:36 &lt;demory&gt; also TriMet folks i haven't forgotten about about the elevation / scale improvements but kind of got sidetracked this week -- hope to have something ready by next week
  * 13:37 &lt;mele&gt; No problem, we're pretty much on hold here until Frank gets back next week anyway
  * 13:37 &lt;novalis_dt&gt; mele, awesome.  The thing that's stopping me from merging right now is that I've adjusted the graph structure, and I don't know yet whether to try to support both the old and the new structures, or just the new
  * 13:37 &lt;mattwigway&gt; novalis_dt, how have you adjusted?
  * 13:37 &lt;novalis_dt&gt; mattwigway, I've removed the edge-based graph
  * 13:38 &lt;mele&gt; novalis_dt well, just let me know how to access it and what kind of tests you'd like me to run and I'd be happy to do it
  * 13:38 &lt;novalis_dt&gt; And moved turn restrictions/penalties into PlainStreetEdge
  * 13:38 &lt;novalis_dt&gt; mele, let me figure out how to set up a test instance
  * 13:38 &lt;mele&gt; novalis_dt no problem, you know how to reach me when you're ready
  * 13:38 &lt;novalis_dt&gt; Ok, awesome
  * 13:39 &lt;novalis_dt&gt; mele, maybe I'll ask Frank if he is willing to set one up
  * 13:39 &lt;novalis_dt&gt; Once he's back from vacation
  * 13:39 &lt;mele&gt; ok
  * 13:39 &lt;novalis_dt&gt; Just got Andrew's email agreeing with removing TurnEdge etc
  * 13:39 &lt;novalis_dt&gt; Any objections here?
  * 13:39 &lt;mattwigway&gt; that makes long-distance walk/car routing slower, right?
  * 13:40 &lt;abyrd&gt; novalis_dt, also interested in seeing how this will affect the in-memory and on-disk graph size
  * 13:40 -!- kpw [~kpw@nc-71-49-53-49.dhcp.embarqhsd.net] has quit [Ping timeout: 260 seconds]
  * 13:40 &lt;abyrd&gt; mattwigway, why?
  * 13:40 &lt;mattwigway&gt; I thought someone had said that.
  * 13:41 &lt;novalis_dt&gt; It does preclude contraction hierarchies
  * 13:41 &lt;novalis_dt&gt; Which would make long-distance routing faster
  * 13:41 &lt;abyrd&gt; it prevents us from doing contraction hierarchies, which can certainly speed up pure on-street searches
  * 13:41 &lt;mattwigway&gt; oh, but no one uses those anyhow.
  * 13:41 &lt;novalis_dt&gt; Yeah, if you want that, OSRM might be a better bet
  * 13:41 &lt;abyrd&gt; but those are already our fastest search case, and are much faster than transit searches
  * 13:41 &lt;abyrd&gt; and besides there are libraries optimized specifically for that
  * 13:42 &lt;mattwigway&gt; in that case never mind, no objection.
  * 13:42 &lt;abyrd&gt; right, OSRM
  * 13:43 &lt;abyrd&gt; I've been trying variations on how we store transit timetables
  * 13:43 &lt;abyrd&gt; looking for a balance between search speed, clarity, and good handling of concurrent reading/writing
  * 13:44 &lt;abyrd&gt; the last bit was the real motivation for this work. we've now got predicted stop times coming in real-time from most of the busses in the Netherlands
  * 13:45 &lt;abyrd&gt; and those are updating the timetables in real-time, while each individual search sees a snapshot of the whole set of timetables at the time it began
  * 13:45 &lt;abyrd&gt; without searches or rewriting threads waiting on one another
  * 13:46 &lt;abyrd&gt; so I've been watching the failures as the data comes in and adding a few clean-up steps
  * 13:47 &lt;mattwigway&gt; I fixed tickets 799 (roundabout issues) and 803 (biking on elevators) earlier this week.
  * 13:47 &lt;mattwigway&gt; Unfortunately they're in master not stable yet.
  * 13:48 &lt;mattwigway&gt; because they depend on edge unwrapping.
  * 13:48 &lt;mattwigway&gt; #799 could be cherry-picked, #803 would be harder.
  * 13:48 -!- atogle [~textual@173-12-5-73-Philadelphia.hfc.comcastbusiness.net] has joined #opentripplanner
  * 13:49 &lt;mattwigway&gt; And for the last few days I've been working on OTP North America stuff.
  * 13:50 &lt;mele&gt; brb
  * 13:50 -!- mele [d819d421@gateway/web/freenode/ip.216.25.212.33] has quit [Quit: Page closed]
  * 13:51 &lt;demory&gt; anything else for the check-in?
  * 13:52 &lt;grant_h&gt; I'll just add that I've been helping to organize OpenStreetMap's State of the Map US conference
  * 13:53 &lt;grant_h&gt; it will be in Portland October 13th and 14th if any of you are interested in attending
  * 13:53 -!- mele [d819d2a5@gateway/web/freenode/ip.216.25.210.165] has joined #opentripplanner
  * 13:53 &lt;novalis_dt&gt; grant_h, you should let me know if I have a speaking slot so I can get tickets.
  * 13:55 &lt;grant_h&gt; novalis_dt: I'll check with Bonnie Bogle from Mapbox (she's the lead organizer), but I can pretty much guarentee you'll have a spot
  * 13:56 &lt;novalis_dt&gt; OK, thanks.
  * 13:57 &lt;demory&gt; ok, anything else?
  * 13:57 &lt;novalis_dt&gt; Nothing here
  * 13:57 &lt;demory&gt; btw, i will miss next week's chat so if someone can send me the transcript afterward i'd appreciate it
  * 13:58 &lt;demory&gt; ok, guess that's it. thanks everyone!
  