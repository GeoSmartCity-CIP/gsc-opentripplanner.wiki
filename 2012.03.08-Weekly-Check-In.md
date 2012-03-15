  * 13:31 &lt;demory&gt; Hello everyone
  * 13:32 &lt;mele&gt; hi
  * 13:32 -!- grant_h [d13f0ac4@gateway/web/freenode/ip.209.63.10.196] has joined #opentripplanner
  * 13:33 &lt;demory&gt; Looks like we have everyone except Andrew (who said he prob won't make it today)
  * 13:33 &lt;demory&gt; so let's get started
  * 13:33 &lt;demory&gt; My update -- been working mainly on OTP mapping stuff using David's transit data API extension. Right now I'm generating a simple color-coded map that could conceivably replace the old OTP map overlay module (which was never particularly easy to deploy). 
  * 13:33 &lt;demory&gt; But the real goal is to get to get to the point where we're automatically generating "stylized" maps w/ constrained geometry, line offsetting, etc. for imporved readability -- still some work to do on that.
  * 13:34 &lt;demory&gt; Other than that, I also will be working working on OTPSetup stuff later -- hopefully updating it for the new release, plus looking at some new AWS deployment options that were just made available.
  * 13:34 &lt;demory&gt; That's it for me!
  * 13:36 &lt;mele&gt; hmm, well if nobody else is going... Grant and I are about to start mapping the platforms/sidewalks where each bus and train stop are, and adding some tags around like wheelchair=yes, noting sidewalks, etc.
  * 13:36 &lt;mele&gt; hopefully to support some more robust accessibility routing in the future
  * 13:37 &lt;novalis_dt&gt; Sorry for the delay.  I've been working on some fixes to the network linker.
  * 13:37 &lt;novalis_dt&gt; And actually fixing a number of other bugs and feature requests
  * 13:38 &lt;novalis_dt&gt; i.e. units in ele tags, redoing floating island removal; a bunch of refactoring; new transit data apis.
  * 13:39 &lt;novalis_dt&gt; The network linker needs to prefer to link to platforms, which is what I'm about to start on.
  * 13:39 &lt;grant_h&gt; w/r/t the bridge eles, I took a couple of gps readings yesterday, need to do some post processing now and see if they seem like they're in the right ball-park
  * 13:40 &lt;novalis_dt&gt; Oh, cool.  Are you getting better routes now that the Morrison St bridge is mostly-fixed?
  * 13:41 &lt;grant_h&gt; haven't checked yet, I'll be sure to test that soon
  * 13:41 &lt;novalis_dt&gt; Cool.
  * 13:41 &lt;novalis_dt&gt; FrankP, what's up with you?
  * 13:43 &lt;novalis_dt&gt; Oh, also, I have a weird error where clicking on "show details" doesn't show anything sometimes
  * 13:43 &lt;FrankP&gt; just hangin'  ... renaming Southwest to SW for our base layer
  * 13:43 &lt;novalis_dt&gt; Ah, yes, that will be nice.
  * 13:43 &lt;FrankP&gt; Yeah, I'm not using a unique id on show details...it's on the todo list
  * 13:43 &lt;FrankP&gt; multiple itineraries messes that up...
  * 13:43 &lt;novalis_dt&gt; Ah, I see.
  * 13:44 &lt;novalis_dt&gt; That's making it a bit harder to debug linkage issues, but I can work around it.
  * 13:45 &lt;FrankP&gt; Do you guys know Andrea Anime?  He wrote about elevations with the trailing m (eters) ... he used to work at OpenGeo?  Main contributor to GeoServer.
  * 13:45 &lt;novalis_dt&gt; Yep.
  * 13:46 &lt;novalis_dt&gt; I pestered him with questions about Geotools way back when OTP was starting
  * 13:46 &lt;FrankP&gt; He's a good guy to have as a user of OTP.
  * 13:46 &lt;mattwigway&gt; novalis, I found that bug too. If you click show details and then click immediately to the right of the link, the details roll down.
  * 13:47 &lt;novalis_dt&gt; oh, cool!
  * 13:47 &lt;novalis_dt&gt; Thanks!
  * 13:48 &lt;mattwigway&gt; There also appears to be a similar problem where the request doesn't get put in the URL. Also the link-to-trip stuff (which is now automatic) doesn't seem to be URL-encoded.
  * 13:49 &lt;novalis_dt&gt; OK, that's probably worth ticketing
  * 13:49 &lt;mattwigway&gt; Right then.
  * 13:50 &lt;novalis_dt&gt; Anyone have anything else?
  * 13:50 &lt;grant_h&gt; Bibiana let us know that she finalized the disabilities grant in the last couple of days, so we'll have some funding for you guys to work on a walk speed slider (and possibly other disabilities features) soon
  * 13:50 &lt;novalis_dt&gt; grant_h, fantastic, thanks.  Let us know what features you want on that grant, and we'll get on them.
  * 13:51 &lt;demory&gt; great!
  * 13:51 &lt;grant_h&gt; will do
  * 13:52 &lt;demory&gt; nothing else here -- novalis_dt, kpw, i'm going to follow up by email w/ more about the mapping stuff i'm working on
  * 13:52 &lt;kpw&gt; great!
  * 13:52 &lt;novalis_dt&gt; Awesome.
  * 13:52 &lt;novalis_dt&gt; kpw, can you send me that Cebu stuff?
  * 13:52 &lt;kpw&gt; yes!
  * 13:52 &lt;kpw&gt; email inbound
  * 13:52 &lt;novalis_dt&gt; Great.
  * 13:53 &lt;demory&gt; anything else for today?
  * 13:53 -!- aabluedragon [~Alon@87.69.36.84.cable.012.net.il] has quit [Quit: Leaving.]
  * 13:55 &lt;demory&gt; oh, Andrew said he was planning to cut the release this evening so look for an update on that later
  * 13:55 &lt;demory&gt; otherwise, i guess that's it. thanks everyone!
  * 13:56 &lt;novalis_dt&gt; see you all next week.
  * 13:56 &lt;mele&gt; yep yep, bye!
  * 13:56 &lt;grant_h&gt; see you'll later
