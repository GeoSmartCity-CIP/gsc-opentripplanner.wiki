  * 13:31 &lt;demory&gt; Hello everyone
  * 13:31 -!- mattwigway [~matthewc@adsl-75-36-147-252.dsl.pltn13.sbcglobal.net] has joined #opentripplanner
  * 13:32 -!- grant_h [d819d2df@gateway/web/freenode/ip.216.25.210.223] has joined #opentripplanner
  * 13:32 &lt;novalis_&gt; hi demory
  * 13:33 &lt;demory&gt; well, why don't we get started
  * 13:34 &lt;demory&gt; My update: OTPSetup (which we're branding as OTP-Deployer) is live! http://deployer.opentripplanner.org. I'm still doing some fine-tuning but you are welcome to give it a try. We'll probably do some sort of formal announcement in the next week or so. 
  * 13:34 &lt;novalis_&gt;  I finished up the segment matching code, and have started working on random bugs.
  * 13:35 &lt;demory&gt; novalis_ I'm just starting to look at the segment matching code, i
  * 13:35 &lt;novalis_&gt; demory, I hope it makes some sense.
  * 13:36 &lt;mele&gt; what is it going to be used for?
  * 13:36 &lt;demory&gt; thanks, i'll let you know if I have questions
  * 13:36 &lt;novalis_&gt; mele, actually, a few things
  * 13:36 &lt;novalis_&gt; What it does is matches arbitrary shapes (as in GTFS shapes.txt) to a street network
  * 13:37 &lt;novalis_&gt; So, could use it to clean up your shapes.txt file
  * 13:37 &lt;PJ_____&gt; oo, does that mean we can fix the horrible gtfs on interstate?
  * 13:37 &lt;mele&gt; haha no that's up to hastus starting to use OSM
  * 13:37 &lt;mele&gt; but i'm thinking it might be useful for us to track changes
  * 13:37 &lt;novalis_&gt; We also hope to use it for some system mapping
  * 13:37 &lt;mattwigway&gt; novalis, around here we don't even have shapes.txt. Could it be used to generate a baseline shapes.txt?
  * 13:37 &lt;novalis_&gt; mattwigway, actually, probably
  * 13:38 &lt;novalis_&gt; We would like to integrate it into Kevin's GTFS editing tool
  * 13:38 &lt;mattwigway&gt; That would be cool - our area is kind of U shaped, so the express buses that go through the bay from E San José to Palo Alto look strange.
  * 13:38 &lt;demory&gt; mattwigway, kpw has been working on a GTFS editor tool that would be well suited to that, tho novalis_' work could help with it too
  * 13:38 &lt;novalis_&gt; But that will require a bunch of work, since it presently operates on OTP internal edges rather than on generic lines
  * 13:39 &lt;novalis_&gt; But that would be easy enough to fix.
  * 13:39 &lt;mattwigway&gt; Cool, I haven't seen kpw's tool
  * 13:39 &lt;novalis_&gt; Maybe we'll finally find a use for JTS planargraph
  * 13:39 &lt;demory&gt; its not reallly public yet, but there are plans to open source it in the future
  * 13:39 &lt;novalis_&gt; I thought it was in public SVN somewhere?
  * 13:40 &lt;demory&gt; hmm it may be, we'd have to check w/ kpw
  * 13:40 &lt;demory&gt; i've been kind of walled off from that work since the client is my old employer :)
  * 13:40 &lt;novalis_&gt; Ah.
  * 13:41 &lt;novalis_&gt; https://svn.openplans.org/svn/arc/ &lt;-- here 
  * 13:41 -!- andrewbyrd [~yaaic@90.84.146.249] has joined #opentripplanner
  * 13:41 &lt;mattwigway&gt; Thanks!
  * 13:42 &lt;FrankP_&gt; UPDATE -- I'm getting ready to release an RTP update (uses SOLR as the geocoder/search).  Waiting on a fix to #211 (bug Mele found yesterday).  Stagging: http://maps5.trimet.org/otp.html 
  * 13:42 &lt;novalis_&gt; Cool!
  * 13:42 &lt;mattwigway&gt; @FrankP is that #611?
  * 13:42 &lt;mele&gt; yay SOLR!
  * 13:43 -!- andrewbyrd [~yaaic@90.84.146.249] has quit [Client Quit]
  * 13:43 &lt;demory&gt; mattwigway i'd check w/ kpw before doing much w/ that code, not sure of the status of that work
  * 13:43 &lt;FrankP_&gt; yeah, sorry #611 -- https://github.com/openplans/OpenTripPlanner/issues/611 
  * 13:43 &lt;novalis_&gt; Looks like it was last touched in December
  * 13:44 -!- andrewbyrd [~andrewbyr@90.84.146.249] has joined #opentripplanner
  * 13:45 &lt;novalis_&gt; FrankP, actually, is it possible for me to use TriMet's geocoder locally on my version of OTP?
  * 13:45 &lt;novalis_&gt; I just want to try to fix #557.
  * 13:47 &lt;FrankP_&gt; make calls to SOLR at maps.trimet.org, novalis_?   That's okay with me.  I can also publish the solr config direction, and the data if you like, so you could run SOLR on your end without much trouble (e.g., populating it)
  * 13:47 &lt;novalis_&gt; I think it would be easier for me to make calls to SOLR at maps.trimet.
  * 13:47 &lt;novalis_&gt; I just have to remember how to configure the webapp
  * 13:48 &lt;novalis_&gt; Ok, andrewbyrd, what's new with you?
  * 13:50 &lt;FrankP_&gt; (I'll send you the config I use for SOLR, as well as a url -- you'll have to proxy on your end, I think).
  * 13:50 -!- andrewbyrd [~andrewbyr@90.84.146.249] has quit [Ping timeout: 276 seconds]
  * 13:50 -!- EvanCC [~EvanCC2@ppp-69-232-182-244.dsl.irvnca.pacbell.net] has quit [Quit: This computer has gone to sleep]
  * 13:50 &lt;novalis_&gt; Oh, because of the same-origin stuff, right
  * 13:51 &lt;FrankP_&gt; Part of Andrew's update -- struggling with IRC :-)
  * 13:51 &lt;novalis_&gt; yep.  I guess he's in a bad wifi zone.
  * 13:51 &lt;novalis_&gt; Hey, that's my house half the time.
  * 13:51  * novalis_ looks under the couch for Andrew
  * 13:51 &lt;PJ_____&gt; ha
  * 13:51 &lt;novalis_&gt; (nope, just a bunch of cat fur)
  * 13:52 &lt;demory&gt; One quick thing in the meantime: the call for Railvolution proposals went out today, http://railvolution.org/conference-program/call-for-speakers. OP will probably submit something OTP related, so let me know if you have any thoughts 
  * 13:52 &lt;demory&gt; I think the Analyst work in particular could be of interest there
  * 13:53 &lt;novalis_&gt; Yeah, definitely.
  * 13:53 &lt;mattwigway&gt; Speaking of Analyst, I may give a poster presentation at the Cal Geog conference on it.
  * 13:53 &lt;novalis_&gt; Cool!  Let us know how that goes
  * 13:53 &lt;mattwigway&gt; Does anyone have scholarly references about analyst or isochrones in general?
  * 13:54 &lt;novalis_&gt; If you search the archives of OTP-dev, you can find a paper from like a few years ago about using OTP (pre-analyst) to do some analysis task
  * 13:54 &lt;novalis_&gt; I don't remember the details
  * 13:55 &lt;demory&gt; there are a couple at https://github.com/openplans/OpenTripPlanner/wiki/AnalyticsBibliography 
  * 13:56 &lt;mattwigway&gt; Thanks, I'll take a look.
  * 13:58 &lt;FrankP_&gt; novalis_, in fixing #557 (which I'm interested in seeing fixed), a poor man's approach would be to copy the fromPlace=XXX::lat,lon and toPlace params from maps5.trimet.org to the url line of your local (no geocoder) instance of OTP
  * 13:58 &lt;novalis_&gt; Yeah, that's fair
  * 13:58 &lt;novalis_&gt; I'm going to do that for now
  * 13:59 -!- EvanCC [~EvanCC2@ppp-69-232-182-244.dsl.irvnca.pacbell.net] has joined #opentripplanner
  * 13:59 &lt;demory&gt; Well Andrew just wrote me saying he's having connection issues (obviously), will touch base w/ us tomorrow
  * 14:00 &lt;novalis_&gt; OK, anyone else have anything?
  * 14:00 &lt;demory&gt; nothing here
  * 14:01 &lt;PJ_____&gt; i don't. mele? grant?
  * 14:01 &lt;mele&gt; nope
  * 14:01 &lt;grant_h&gt; me niether
  * 14:01 &lt;FrankP_&gt; take care, everybody...
  * 14:01 &lt;novalis_&gt; You too
  * 14:02 &lt;demory&gt; thanks everyone! talk next week
