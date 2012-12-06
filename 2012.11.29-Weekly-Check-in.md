  * 13:31 &lt;demory&gt; hi folks, should we get started?
  * 13:31 &lt;mattwigway&gt; hello
  * 13:32 &lt;mele&gt; hi
  * 13:32 &lt;mattwigway&gt; Is OTP 1.0 still planned for tomorrow?
  * 13:33 &lt;demory&gt; mattwigway, I had forgotten about that. but no, probably not happening
  * 13:33 &lt;demory&gt; maybe the end of the year is a better target, esp. if we want to include the leaflet UI
  * 13:33 &lt;mattwigway&gt; there's one bug I need to get around to fixing with car routing that causes intersections to be over-weighted-against
  * 13:34 &lt;mattwigway&gt; (actually, I need to get around to opening a ticket first)
  * 13:34 &lt;mele&gt; I know FrankP is hoping for a stable release soon so we can finally get caught up with a number of bug fixes
  * 13:35 &lt;FrankP&gt; Yeah, maybe not a 1.0 ... but something to bring the stable branch in line with all the good work in head would be appreciated...
  * 13:36 &lt;demory&gt; yeah, there hasn't been a bugfix release in a while -- maybe we shoot for a 0.9.2 in the next week or so, and 1.0 for the new year?
  * 13:36 &lt;mattwigway&gt; sounds good to me. That should give me time to fix the weighting issue
  * 13:36 &lt;FrankP&gt; (BTW, not a huge rush on that though, and we could certainly wait till end of year / Jan...)
  * 13:38 &lt;demory&gt; so, speaking of UI work, my update for the week: still focused primarily on the call center UI, making good progress there. also some general deployer/Joyride backend stuff
  * 13:39 &lt;grant_h&gt; demory: I looked into the call-taker log-in issue
  * 13:40 &lt;grant_h&gt; the old system required the call-takers to log in, but I was pointed to someone else at trimet to let me know if it is neccessary in the new system
  * 13:41 &lt;grant_h&gt; I've contacted this person a few times, but haven't heard back yet
  * 13:41 &lt;grant_h&gt; I'll try again today
  * 13:42 &lt;demory&gt; grant_h, ok, thanks for the update. no real rush on that, but let know if you do hear anythign back
  * 13:42 &lt;grant_h&gt; will do
  * 13:43 &lt;mattwigway&gt; I need to run now, talk to you all later!
  * 13:43 &lt;novalis_dt&gt; Sorry for the delay.   I've been looking into the field trip module
  * 13:43 &lt;novalis_dt&gt; And fixing misc bugs
  * 13:46 &lt;demory&gt; ok, any other check-ins?
  * 13:46 &lt;novalis_dt&gt; I think the current codebase is pretty stable, actually.
  * 13:46 &lt;novalis_dt&gt; I guess it would be nice if it had some testing.
  * 13:46 &lt;abyrd&gt; I've been working on various combinations of heuristics and stop linking for the dutch use cases
  * 13:47 -!- mattwigway [~mattwigwa@169-231-127-234.wireless.ucsb.edu] has quit [Ping timeout: 244 seconds]
  * 13:48 &lt;demory&gt; novalis_dt, ok, should we schedule a 0.9.2 release then?
  * 13:49 &lt;novalis_dt&gt; grant_h, is it possible to run the TriMet test suite?
  * 13:49 &lt;grant_h&gt; sure
  * 13:49 &lt;novalis_dt&gt; Thanks
  * 13:50 &lt;demory&gt; maybe we plan on early next week for release -- gives us time to run the test suite and perhaps for mattwigway to include his car weighting fix
  * 13:51 &lt;novalis_dt&gt; OK, cool
  * 13:52 &lt;grant_h&gt; novalis_dt: so which branch should we test?
  * 13:52 &lt;abyrd&gt; sounds good
  * 13:53 &lt;novalis_dt&gt; master
  * 13:55 &lt;demory&gt; so, anything else for the check-in?
  * 13:56 &lt;novalis_dt&gt; Nope
  * 13:56 &lt;mele&gt; I don't think so
  * 13:57 &lt;demory&gt; alright, chat next week then!
