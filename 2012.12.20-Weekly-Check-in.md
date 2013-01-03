  * 13:32 &lt;demory&gt; hi folks. my internet connection is suddenly flaking on me so i may have intermittent connectivity today
  * 13:33 &lt;demory&gt; are we waiting for anyone? Frank perhaps?
  * 13:34 &lt;mele&gt; not sure what he's up to
  * 13:35 &lt;novalis_dt&gt; Nothing to report here.
  * 13:36 &lt;demory&gt; my update -- still focused on the TriMet work, thanks Grant for the detailed feedback this week. should have another iteration to share by tomorrow
  * 13:36 &lt;grant_h&gt; no problem!
  * 13:37 &lt;demory&gt; i'll also provide responses to the specific questions you asked in the email
  * 13:37 &lt;grant_h&gt; sounds good
  * 13:39 &lt;demory&gt; abyrd, you around? Perhaps we can talk about the release schedule
  * 13:41 &lt;demory&gt; hmm, he may not be on. let's hold off on the release discussion then
  * 13:42 &lt;demory&gt; oh, grant_h, one question for you -- do you all run the OneBusAway API in addition to OTP (and if so could the calltaker module access it?)
  * 13:43 &lt;demory&gt; I ask because some of the schedule-viewing functionality we've discussed might be better served by OBA than OTP
  * 13:43 &lt;novalis_dt&gt; I think it would be nice to extend OTP to include that stuff
  * 13:43 &lt;novalis_dt&gt; Because OBA is kind of a big hassle to get running
  * 13:44 &lt;novalis_dt&gt; Like, I recently tried to get it working to do some BusTime testing and ran into a nightmare of dependency insanity
  * 13:44 &lt;novalis_dt&gt; Ultimately Camsys had to set up a VM for me.
  * 13:44 &lt;novalis_dt&gt; And I'm not totally stupid about Java dependency stuff
  * 13:44 &lt;grant_h&gt; demory: Not sure,  I'll ask Frank
  * 13:44 &lt;novalis_dt&gt; (just a little stupid)
  * 13:44 &lt;demory&gt; yeah, the TransitIndex API is a definitely a step in that direction, but I don't that it provides everything we'd need right now
  * 13:45 &lt;demory&gt; novalis_dt, I agree about OBA being a big hassle. ideally it should be avoided for OTP setups
  * 13:45 -!- mattwigway [~mattwigwa@adsl-75-36-145-75.dsl.pltn13.sbcglobal.net] has joined #opentripplanner
  * 13:46 &lt;demory&gt; I may be able to get by w/ stopTimesForTrip for now, let me do some experimenting
  * 13:47 &lt;novalis_dt&gt; If you do need something added, email me and I'll try to find some time.
  * 13:47 &lt;demory&gt; sure, thanks. I may have time to work on the TransitIndex API myself too. I'd like to get to know that part of the code better anyway
  * 13:49 &lt;demory&gt; well, anything else for today?
  * 13:50 &lt;demory&gt; also, should we plan on a chat next Thurs (the 27th)? I'll be around..
  * 13:50 -!- mattwigway [~mattwigwa@adsl-75-36-145-75.dsl.pltn13.sbcglobal.net] has quit [Ping timeout: 265 seconds]
  * 13:50 &lt;mele&gt; I'll be around as well
  * 13:50 &lt;mele&gt; nothing for today though
  * 13:51 &lt;demory&gt; ok, let's plan on a quick check in then
  * 13:52 &lt;demory&gt; guess that's it for today
  * 13:53 &lt;demory&gt; have a good week everyone!