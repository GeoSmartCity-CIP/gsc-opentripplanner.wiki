  * 13:33 &lt;demory&gt; hey, this a good time for the check-in?
  * 13:33 &lt;abyrd&gt; sure
  * 13:33 &lt;demory&gt; don't want to cut short any conversations
  * 13:33 &lt;demory&gt; ok
  * 13:33 &lt;mattwigway&gt; yep
  * 13:34 &lt;demory&gt; mele grant_h, you know if Frank is joining today?
  * 13:34 &lt;grant_h&gt; haven't heard that he's not
  * 13:34 &lt;mele&gt; he's on vacation for a while starting today actually, so i don't think so
  * 13:34 &lt;grant_h&gt; oh that's right
  * 13:35 &lt;novalis_dt&gt; I've been working on a possible way to handle search bounding in RAPTOR with some precomputation . It's going kind of slowly, but I think I'll eventually work out all the bugs.  Then we'll be able to see if the precomputation can be done in a reasonable length of time, and if so, how much it helps.
  * 13:35 &lt;abyrd&gt; I checked in and merged some updates to realtime stop times updating that address concurrency, as well as code that indexes patterns over a certain size and performs binary searches for depature lookups.
  * 13:36 &lt;demory&gt; My main focus has been follow-up on the bikeplanner.org launch. Lots of good coverage for OTP -- working on a blog post now w/ rundown of that. Also, bikeplanner should be working fully on IE8 now, still looking into some Android issues. Let me know if anyone catches other issues/platforms that need attention.
  * 13:37 &lt;mattwigway&gt; I checked in a lot code to master, which accomplishes two things. It is now possible to generate shortest-path trees that are already reverse-optimized, and I also merged PatternBoard and PatternAlight.
  * 13:38 &lt;abyrd&gt; (details in recent dev list post). I will be adapting the stop times updater to use that code, and look into fetching several consecutive departures at once.
  * 13:38 &lt;mattwigway&gt; The reverse-optimization in conjunction with the clampInitialTime option allows one to control how wait time figures in to Analyst results.
  * 13:39 &lt;abyrd&gt; Also want to try otpprofiler and Sonar on a rackspace openstack server that could be triggered nightly
  * 13:41 &lt;demory&gt; abyrd, so is otpprofiler ready for general use/testing?
  * 13:41 &lt;demory&gt; sorry i haven't really been keeping up w/ that like i should be
  * 13:43 &lt;abyrd&gt; not really, it's in its very first iteration. I'd say it's ready for general use when it's running nightly on a server, and has at least a minimal front end to request profiling runs by specific commit hash
  * 13:44 &lt;demory&gt; ok, thanks
  * 13:45 &lt;demory&gt; grant_h mele, any news from TriMet? Everything ok w/ the new ride.trimet.org?
  * 13:46 &lt;grant_h&gt; Everything's going well for the most part, mostly positive feedback
  * 13:46 &lt;mele&gt; yeah and it's petered out so people seem to be adjusting to it just fine
  * 13:46 &lt;mele&gt; the feedback has, that is
  * 13:46 &lt;mele&gt; getting usual traffic & everything
  * 13:47 &lt;mele&gt; personally grant and I are just waiting on a few bug fixes and improvements from y'all and Frank, keeping on with our editing
  * 13:48 &lt;novalis_dt&gt; Yeah, I would like to get to those, but I kind of want to wrap up this raptor thing first
  * 13:48 &lt;grant_h&gt; btw novalis_dt wanted to let you know the deadline for session proposals for State of the Map is August 31st
  * 13:48 &lt;mele&gt; no problem, i don't think frank will be back for 10 days anyway so nothing could be pushed up on ride until after that
  * 13:49 &lt;demory&gt; yeah, i intend to do some more work on the elevation chart in the coming days
  * 13:49 &lt;novalis_dt&gt; I just submitted yesterday, grant_h.
  * 13:50 &lt;grant_h&gt; nice
  * 13:50 &lt;mattwigway&gt; Oh cool, you're doing a session on routing using OSM?
  * 13:50 &lt;mele&gt; demory we've had a couple different emails lately about wanting that close button to be more obvious-- they didn't realize it was there at all
  * 13:51 &lt;novalis_dt&gt; mattwigway, Yeah
  * 13:51 &lt;novalis_dt&gt; Well, if they accept it
  * 13:51 &lt;demory&gt; mele, which close button are you referring to?
  * 13:51 &lt;mele&gt; for the elevation panel
  * 13:51 &lt;mele&gt; hide/show button
  * 13:53 &lt;demory&gt; oh yeah -- I actually pushed some changes w/ that a while ago but Frank said he wasn't able to use them yet -- something about how it interacted with his add-on code for the bus schedule panel, i think? (which isn't a part of the core OTP UI)
  * 13:53 &lt;demory&gt; I need to get w/ him on that when he is back
  * 13:53 &lt;mele&gt; yeah i saw that it works better now but i'm worried people still won't see or understand the button as-is
  * 13:55 &lt;demory&gt; ok. that button is part of the Ext widget -- i'll see if there's a way to make it more prominent
  * 13:56 &lt;mele&gt; thanks! I think it just threw off some older users that just take transit and wanted the elevation out of the way so they could get map space. they couldn't figure out how to hide it.
  * 13:58 &lt;demory&gt; yeah, another option would be to incorporate a more obvious "hide" button/link into the panel itself. but i'll see if there's anything quick w/ Ext first
  * 13:59 &lt;demory&gt; so, anything else?
  * 14:00 &lt;novalis_dt&gt; Nothing here
  * 14:00 &lt;demory&gt; Oh, one quick plug -- we're in the home stretch of the OTP/iOS kickstarter campaign. please share w/ your circles if you haven't already!
  * 14:00 &lt;demory&gt; http://www.kickstarter.com/projects/228865951/transit-app-for-ios-6-and-beyond 
  * 14:00 &lt;mele&gt; yep, all over it :)
  * 14:01 &lt;demory&gt; awesome, thanks!
  * 14:02 &lt;demory&gt; ok, sounds like that's it for today. have a good week everyone!
  * 14:02 &lt;novalis_dt&gt; Later!