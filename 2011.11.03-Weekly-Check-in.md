  * 13:30 &lt;novalis_&gt; Good afternoon, everyone.
  * 13:30 &lt;demory&gt; good afternoon! (or morning, for some of you)
  * 13:30 &lt;Mele&gt; hi, good mornafternoon :)
  * 13:31 &lt;grant_h&gt; Hi
  * 13:31 &lt;demory&gt; are we expecting anyone else on Trimet's end?
  * 13:31 &lt;grant_h&gt; maybe Frank
  * 13:32 &lt;demory&gt; ok why don't we wait another min or two -- perhaps Andrew will join as well
  * 13:35 &lt;novalis_&gt; demory, did you send out a reminder email?  I don't think I saw one this morning.
  * 13:35 &lt;demory&gt; well why don't we get started. perhaps others will join over time
  * 13:36 &lt;demory&gt; no, I guess I didn't, sorry.
  * 13:36 &lt;novalis_&gt; OK, so let's get started.
  * 13:36 &lt;novalis_&gt; I fixed a couple of bugs reported by the interns over the past week
  * 13:37 &lt;novalis_&gt; But the big one, with insane bike transfers, can't be fixed without help from Andrew.
  * 13:37 &lt;demory&gt; OK
  * 13:37 &lt;novalis_&gt; Where by "help", I mean the multi-objective search which he has been working on
  * 13:38 &lt;demory&gt; So i checked in a couple UI fixes yesterday
  * 13:38 &lt;demory&gt; or enhancements, really
  * 13:38 &lt;demory&gt; one is the elevation graph for walking trips
  * 13:39 &lt;demory&gt; David everything is working great after your check-in, thanks
  * 13:39 &lt;novalis_&gt; demory, glad to hear it
  * 13:39 &lt;demory&gt; the other is some tweaks to the bike triangle we discussed last time
  * 13:40 &lt;Mele&gt; Nice, can't wait to check them out
  * 13:40 &lt;demory&gt; these are recent checkins os you Trimet folks probably haven't seem them yet, but when you do let me know what you think
  * 13:40 &lt;Mele&gt; Will do
  * 13:41 &lt;demory&gt; Otherwise most of my work this week has been on more experimental / non-TriMet stuff
  * 13:42 &lt;grant_h&gt; For the interns our main project this week has been adding speed limits into OSM
  * 13:43 &lt;novalis_&gt; Interesting.  Do you intend for that to feed into OTP?
  * 13:43 &lt;demory&gt; Is this in anticipation of adding support for cars?
  * 13:43 &lt;grant_h&gt; yes
  * 13:43 &lt;Mele&gt; but mostly it's for the operations needs first
  * 13:43 &lt;Mele&gt; & so we can have the police check them & see if they're right
  * 13:44 &lt;demory&gt; ok
  * 13:44 &lt;novalis_&gt; great.
  * 13:44 &lt;Mele&gt; The islands we talked about last week are routing now, but we still need a better error message
  * 13:44 &lt;Mele&gt; for when you really can't get to them
  * 13:44 &lt;novalis_&gt; Mele, what do you suggest?
  * 13:45 &lt;Mele&gt; Well at least get rid of "not within bound of map
  * 13:46 &lt;Mele&gt; I'm not sure really
  * 13:46 &lt;novalis_&gt; I'll see if I can rephrase it.
  * 13:46 &lt;novalis_&gt; ok, so are there any other bugs that you think particularly need our attention?
  * 13:46 &lt;Mele&gt; The idea is to let them know that they can't walk/bike/bus to that location because of permissions or lack of service
  * 13:47 &lt;Mele&gt; I guess we're mostly waiting for some of the issues we've already posted, new features like a bike speed slider, multiple destinations
  * 13:48 &lt;novalis_&gt; Mele, the problem is that the reason is difficult to see -- I was just going to rewrite the current message to include more options
  * 13:48 &lt;novalis_&gt; Multiple destinations are supported on the back-end
  * 13:49 &lt;Mele&gt; Yeah, that sounds fine for now, we just need to get rid of that outside bounds bit because it's confusing
  * 13:49 &lt;novalis_&gt; OK.
  * 13:49 &lt;Mele&gt; yeah I guess most of what we're hearing about is UI stuff
  * 13:49 &lt;demory&gt; I can take on some of that stuff this week
  * 13:50 &lt;demory&gt; I'll assign the bike speed slider to myself. That should be pretty straightforward
  * 13:51 &lt;demory&gt; I'll also look into the UI side for multiple destinations
  * 13:51 &lt;demory&gt; David I may want to chat w/ you later about what you've written there on the back end
  * 13:52 &lt;novalis_&gt; OK
  * 13:52 &lt;demory&gt; But let me look over it first
  * 13:52 &lt;novalis_&gt; I am free at your convenience.
  * 13:52 &lt;Mele&gt; Thanks, yeah we just have a bunch of issues posted if anyone is looking for something to do
  * 13:53 &lt;grant_h&gt; Also I'd be cool to get the per-step notes in there if possible
  * 13:54 &lt;demory&gt; Which issue # is that?
  * 13:54 &lt;novalis_&gt; They are also in the API.
  * 13:54 &lt;grant_h&gt; Don't think there's a ticket for it yet, I can write that up today
  * 13:55 &lt;novalis_&gt; There is, IIRC
  * 13:55 &lt;novalis_&gt; #489, sort of.
  * 13:58 &lt;grant_h&gt; Ok, I have a couple questions about how OTP interprets particular tags for novalis_
  * 13:59 &lt;novalis_&gt; OK.
  * 13:59 &lt;grant_h&gt; when there's a closed way that is tagged highway=pedestrian, area=yes, is it possible to route over this feature?
  * 14:00 &lt;novalis_&gt; I don't actually know off the top of my head
  * 14:00 &lt;novalis_&gt; It looks like the answer is yes with the caveat that there may be a discontinuity between the first and the last node.
  * 14:01 &lt;Mele&gt; I've noticed that it usually just routes around the edge
  * 14:01 &lt;novalis_&gt; That is, I don't see anything in the code which says that area=yes is non-routeable.
  * 14:01 &lt;novalis_&gt; "routes around"?
  * 14:01 &lt;Mele&gt; it follows the line, but won't go through the middle
  * 14:01 &lt;novalis_&gt; Oh, right
  * 14:01 &lt;novalis_&gt; You want it to walk through the middle?
  * 14:02 &lt;Mele&gt; in that case i usually just add a footway or path through the middle
  * 14:02 &lt;novalis_&gt; Can you point me to a few examples of this?
  * 14:02 &lt;Mele&gt; No it's OK
  * 14:02 &lt;Mele&gt; Sure I'll email some over
  * 14:02 &lt;novalis_&gt; Because area-based routing is something that we have considered in another context.
  * 14:03 &lt;Mele&gt; I mean it makes sense, if we could do it that would be great
  * 14:03 &lt;novalis_&gt; It doesn't seem that hard in the OSM context, but maybe that's just because I haven't looked hard enough at it
  * 14:03 &lt;Mele&gt; but I don't think it's a super high priority, we have  a workaround for now
  * 14:03 &lt;novalis_&gt; OK, we'll put it on the back burner.
  * 14:05 &lt;demory&gt; Any other particular high priorities besides what we've already discussed (multiple dests, UI improvements, #489)?
  * 14:05 &lt;Mele&gt; Hmmm... I think the TM crew needs to get together and discuss actually, we'll try to send you a prioritized list in the next couple of days
  * 14:06 &lt;novalis_&gt; Awesome!
  * 14:06 &lt;demory&gt; Ok, thanks.
  * 14:07 &lt;grant_h&gt; The only other thing I see as high priority is printable directions, but I think that may be something frank has to?
  * 14:07 &lt;grant_h&gt; do
  * 14:07 &lt;novalis_&gt; Yeah, I think Frank was going to work on those.
  * 14:09 &lt;Mele&gt; Yeah, we'll sort out between Frank issues & OpenPlans issues
  * 14:09 &lt;demory&gt; Also, this may be more of a Frank question but do you know if there are still any issues w/ south panel behavior? Specifically conflicts between the elev graph and the real time location display.
  * 14:11 &lt;demory&gt; I can follow up w/ him directly about that.
  * 14:11 &lt;grant_h&gt; I have noticed any problems
  * 14:11 &lt;grant_h&gt; *haven't
  * 14:11 &lt;demory&gt; ok thanks
  * 14:12 &lt;Mele&gt; When I turn off buses, the elev graph goes away... but otherwise looks ok
  * 14:12 &lt;Mele&gt; Re-plan, it'll show up again
  * 14:14 &lt;demory&gt; yeah I think that's what he was talking about. We're trying to do a couple different things w/ that panel
  * 14:15 &lt;demory&gt; i'll follow up w/ him later. I think he's done some recent work on that, just not sure what exactly
  * 14:16 &lt;demory&gt; Anything else?
  * 14:16 &lt;Mele&gt; I think that's it from us
  * 14:17 &lt;novalis_&gt; Cool.
  * 14:17 &lt;demory&gt; great, thanks.
  * 14:17 &lt;novalis_&gt; We'll talk on the phone next week, and by email before then.
  * 14:17 &lt;demory&gt; yep
  * 14:17 &lt;grant_h&gt; sounds good
  * 14:19 &lt;demory&gt; kpw are you there? Do you still want to chat about the hosted deployment stuff?
  * 14:20 &lt;demory&gt; novalis_ did you and Kevin chat about that at all yesterday? I never heard anything after the AM check-in
  * 14:20 &lt;novalis_&gt; We did, yeah
  * 14:20 &lt;kpw&gt; demory: yes
  * 14:20 &lt;kpw&gt; and aorry about the delay on my part
  * 14:20 &lt;novalis_&gt; We worked out a basic architecture (photo available from kpw)
  * 14:20 &lt;demory&gt; ok, great
  * 14:21 &lt;kpw&gt; i've been swamped on the arc stuff
  * 14:21 &lt;demory&gt; no worries
  * 14:21 &lt;demory&gt; i understand how that goes!
  * 14:21 &lt;kpw&gt; but want to share the diagram that dt and i came up with so we can start divying up tasks
  * 14:21 &lt;demory&gt; but let me know if you want me to review anything, etc.\
  * 14:21 &lt;demory&gt; ok
  * 14:21 &lt;kpw&gt; i do--i as soon as i can transcribe our conversation i want to loop you in
  * 14:22 &lt;kpw&gt; i think between the three of us (kw, dt, de)
  * 14:22 &lt;novalis_&gt; Should we put this stuff on the OTP wiki or something?
  * 14:22 &lt;demory&gt; sure, no rush. just wanted to touch base on that
  * 14:22 &lt;kpw&gt; yeah, that would be great
  * 14:23 &lt;demory&gt; ok if you send me the graphics, notes, etc I am happy to format/upload
  * 14:23 &lt;kpw&gt; i'm going to create an achitecture diagram in google docs that we can migrate over and do all the design documentation there
  * 14:23 &lt;kpw&gt; thanks!
  * 14:23 &lt;novalis_&gt; OK, awesome.
  * 14:23 &lt;kpw&gt; also!
  * 14:23 &lt;kpw&gt; evan set up the analyst server yesterday
  * 14:24 &lt;kpw&gt; so we can start the deployment stuff there
  * 14:24 &lt;demory&gt; ok, great
  * 14:24 &lt;demory&gt; is it going to be analyst.otp.org?
  * 14:24 &lt;kpw&gt; yep
  * 14:24 &lt;kpw&gt; if i shoot you an email with the login info can you work on the deployment?
  * 14:26 &lt;demory&gt; sure. is that url supposed to be loading yet? (it isn't for me right now)
  * 14:28 &lt;kpw&gt; nothing on http yet but you should be able to ssh (analyst.opentripplanner.org) via our normal port
  * 14:30 -!- andrewbyrd [~syncopate@78.129.48.190] has joined #opentripplanner
  * 14:30 &lt;andrewbyrd&gt; hi
  * 14:30 &lt;novalis_&gt; hey andrewbyrd
  * 14:31 &lt;novalis_&gt; I think you guys ended daylight saving time a week earlier than we did.
  * 14:32 &lt;andrewbyrd&gt; yes, I just realized that.
  * 14:32 &lt;andrewbyrd&gt; did I miss anything exciting?
  * 14:32 &lt;novalis_&gt; Nothing super-exciting.  I just notied that #472 is waiting on multi-objective.
  * 14:32 &lt;novalis_&gt; Most of the issues are front-end these days.
  * 14:33 &lt;novalis_&gt; We contemplated, briefly, routing on areas, which would be interesting but is not a priority.
  * 14:33 &lt;novalis_&gt; I think that's about it.
  * 14:37 &lt;andrewbyrd&gt; thanks for the update. basic multi-objective just needs some cleaning up, I should have that done tomorrow so things can progress. I will try to finish the graphvertex merge this weekend.
  * 14:37 &lt;novalis_&gt; Cool.
