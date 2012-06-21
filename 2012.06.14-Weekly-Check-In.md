  * 13:31 &lt;demory&gt; good afternoon/morning/evening everyone
  * 13:32 &lt;demory&gt; grant_h mele, is Frank joining today? should we wait for him?
  * 13:33 &lt;mele&gt; Hm, no reason why he wouldn't be that I know of
  * 13:33 &lt;grant_h&gt; Yeah, I think he'll join, but I doubt he'll mind if we go ahead and get started
  * 13:34 &lt;demory&gt; ok
  * 13:34 &lt;demory&gt; we'll let's go ahead then
  * 13:34 &lt;demory&gt; my update -- opentripplanner.com live! otp.org continues to point to wiki for technical reasons but eventually it will redirect as well. also, working on some deployer workflow / demo issues and announcement to transit developers list. and beginning to look at logging issues discussed last week.
  * 13:35 &lt;novalis_dt&gt; FYI, otp.org has some apidocs which we don't want to lose
  * 13:35 &lt;demory&gt; i know, that's part of why we're waiting to do anything w/ that domain
  * 13:35 &lt;demory&gt; i want to sit down w/ Evan sometime and go over the whole domain siutation top to bottom
  * 13:37 &lt;demory&gt; any other updates?
  * 13:37 &lt;novalis_dt&gt; I restored the TSP code, which seems to work
  * 13:38 &lt;novalis_dt&gt; And fixed a few other bugs, including the turn-restriction-circumvention bug
  * 13:38 &lt;novalis_dt&gt; Which was fun times
  * 13:38 &lt;mele&gt; yeah thanks for that, it seems to be running perfectly now
  * 13:39 &lt;jcwong86&gt; The CaBi/transit analysis work is complete with posts on GGW and OpenPlans and a rep on github. There was someone on earlier @cathal who was doing similar work and was curious about whether or not OTP could handle multiple simultaneous requests. If I get bored, there are some comments on the blog with other things to do with that data.
  * 13:40 &lt;novalis_dt&gt; mele, awesome.  I'm just thrilled that my semi-joke proposal of using DFAs to model path restrictions turned out to make sense
  * 13:40 &lt;novalis_dt&gt; jcwong86, are you on the mailing list?
  * 13:40 &lt;jcwong86&gt; i don't think i am
  * 13:40 &lt;novalis_dt&gt; jcwong86, there were also some responses to cathal there
  * 13:40 &lt;novalis_dt&gt; So you might want to check that out.
  * 13:41 &lt;demory&gt; jcwong86: http://groups.google.com/group/opentripplanner-users 
  * 13:41 &lt;demory&gt; and http://groups.google.com/group/opentripplanner-dev 
  * 13:41 &lt;abyrd&gt; I'm mavenizing the previously hard-coded analyst many-to-many mode a bit
  * 13:42 &lt;abyrd&gt; and using it to prepare some plots for a seminar tomorrow
  * 13:42 &lt;abyrd&gt; erm, I mean springifying
  * 13:42 -!- FrankP [d819d197@gateway/web/freenode/ip.216.25.209.151] has joined #opentripplanner
  * 13:43 &lt;abyrd&gt; thanks David for restoring that TSP code. sorry you got stuck with that.
  * 13:43 &lt;novalis_dt&gt; abyrd, eh, it happens
  * 13:44 &lt;abyrd&gt; jcwong86, are you still interested in feedback on your methodology paper?
  * 13:44 &lt;jcwong86&gt; sure
  * 13:45 &lt;jcwong86&gt; i don't have a real plan for it, but would like it to be as accurate/correct as possible so it makes sense to someone else if they go to the repo
  * 13:46 &lt;kpw&gt; also: we're talking about a response to the iOS 6 developments from this week
  * 13:46 &lt;abyrd&gt; novalis_dt, actually there are several papers suggesting use of DFAs for blocking nonsensical mode transitions
  * 13:46 &lt;abyrd&gt; so it's taken seriously by others as well
  * 13:47 &lt;novalis_dt&gt; abyrd, Good to know.
  * 13:47 &lt;kpw&gt; current plans include: developent of an open source iOS client
  * 13:47 &lt;demory&gt; yay!
  * 13:47 &lt;novalis_dt&gt; jcwong86, I am curious to see what results you get on DC Bikeshare time vs OTP planned time given the new slower bikeshare speeds I put in.
  * 13:47 &lt;kpw&gt; and examining ways to provide comprehensive coverage for public GTFS feeds
  * 13:48 &lt;mele&gt; YAY!
  * 13:48 &lt;kpw&gt; lookign at some creative ways to route searches to the right otp instance
  * 13:48 &lt;kpw&gt; based on lat/lon
  * 13:48 &lt;kpw&gt; should be fun
  * 13:48 &lt;kpw&gt; our line is that iOS is the best thing for transit since GTFS
  * 13:48 &lt;kpw&gt; er iOS 6
  * 13:49 &lt;demory&gt; yeah this is a great opportunity for the app developer community
  * 13:49 &lt;demory&gt; and we want OTP to be out in front
  * 13:49 &lt;demory&gt; what's the timeframe on iOS 6?
  * 13:50 &lt;mele&gt; I'm so happy to hear this, guys. I agree that OTP has a great opportunity here. I think it's sometime in the fall, right?
  * 13:50 &lt;novalis_dt&gt; Apple typically doesn't announce release dates IIRC
  * 13:50 &lt;novalis_dt&gt; Apparently, "Fall" is as good as we get.
  * 13:50 &lt;demory&gt; ok
  * 13:50 &lt;kpw&gt; fall
  * 13:53 &lt;FrankP&gt; Is there a foundation to start on the iOS app?   PdxBus code is open source, and it's the most popular app here...
  * 13:53 &lt;mele&gt; it's a really excellent app, I'd love to see a lot of the features carried over
  * 13:53 &lt;mele&gt; https://github.com/pdxbus/PDX-Bus 
  * 13:53 &lt;FrankP&gt; https://github.com/pdxbus/PDX-Bus 
  * 13:54 &lt;FrankP&gt; jinx
  * 13:54 &lt;mele&gt; ha, beat ya!
  * 13:54 &lt;FrankP&gt; but I said jinx, so no talking till someone says your name, Mele...doh!
  * 13:54 &lt;novalis_dt&gt; kpw, you were going to be the one writing the ios app, right?
  * 13:55 &lt;demory&gt; what does PDXBus currently use for trip planning?
  * 13:55 &lt;demory&gt; your OTP API by chance?
  * 13:55 &lt;FrankP&gt; my current ATIS wrapper.
  * 13:55 &lt;demory&gt; ah
  * 13:55 &lt;novalis_dt&gt; Which is very similar to OTP
  * 13:56 &lt;FrankP&gt; I have it on my plate to wrap OTP with the same api (so that abandoned apps that are still used by customers don't break)
  * 13:57 &lt;FrankP&gt; (e.g., don't break when we turn off ATIS)
  * 13:57 &lt;demory&gt; right
  * 13:58 &lt;demory&gt; but i guess the thinking is that actively maintained apps would migrate to the OTP api?
  * 14:00 &lt;FrankP&gt; Yes, I hope so.   That said, the wrapper is different than OTP, in that you can specify just a name in the request, and the wrapper will geocode that for you...so that might be a disincentive to switching (just having a bridge might be a disincentive)
  * 14:00 &lt;FrankP&gt; Honestly, I'd rather get out of the API hosting business...but a member of the press asked me specifically whether "we'd continue to support our customers" (him), so I feel like I'm on the hook here.
  * 14:02 &lt;demory&gt; hmm, ok
  * 14:04 &lt;demory&gt; well, there will be plenty more to discuss about the IOS stuff going forward. we're just getting started w/ it now
  * 14:04 &lt;demory&gt; anything else for today's check-in?
  * 14:04 &lt;novalis_dt&gt; Nothing here
