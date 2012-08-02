  * 13:32 &lt;demory&gt; hey everyone
  * 13:33 &lt;jcwong86&gt; hi
  * 13:33 &lt;abyrd&gt; hi all
  * 13:33 &lt;demory&gt; let's go ahead with the check-in, looks like most of us are here
  * 13:33 &lt;demory&gt; My update: just upgraded Deployer to 0.7.8; fairly busy week for requests. But mainly working on OTP front-end, hope to have a more generalized version of the leaflet-based cibi.me front-end ready for some initial testing in the coming week
  * 13:35 &lt;novalis_dt&gt; I have been working on implementing an alternate routing algorithm
  * 13:35 &lt;novalis_dt&gt; It's now better for long trips
  * 13:35 &lt;novalis_dt&gt; but I think there are still some improvements that can be made
  * 13:35 &lt;novalis_dt&gt; I also fixed various bugs
  * 13:36 &lt;novalis_dt&gt; And, this morning, I decided to test the hypothesis that perhaps Java itself is responsible for some of our speed issues
  * 13:36 &lt;abyrd&gt; meaning the strict math?
  * 13:36 &lt;novalis_dt&gt; No, meaning all the rest
  * 13:37 &lt;FrankP&gt; Released new http://rtp.trimet.org into the wild yesterday...TriMet tiles now (which are the last things to improve before replacing maps.trimet.org with this site. 
  * 13:37 &lt;novalis_dt&gt; The strict math can't be helping, tho
  * 13:37 &lt;novalis_dt&gt; So I wrote equivalent implementations of a simple A* in Java and golang.
  * 13:37 &lt;novalis_dt&gt; Java was 6x faster. So, that's the end of that experiment
  * 13:38 &lt;abyrd&gt; great to have another data point on that.
  * 13:39 &lt;demory&gt; FrankP, are the changes I made to the elevation panel working out for you?
  * 13:39 &lt;FrankP&gt; BTW, http://www.kickstarter.com/projects/georgeaye/designing-chicago-new-tools-for-public-transit (looks like OpenPlans isn't the only transport kickstarter here) 
  * 13:39 &lt;abyrd&gt; I'm piecing together data for this NYC analyst example, working on configurable input data filtering/clamping, potentially by geographic area
  * 13:40 &lt;abyrd&gt; and reading the raptor paper
  * 13:42 &lt;grant_h&gt; Mele and I finished cleaning up the dtata loss in OSM from the license change redaction this week
  * 13:42 &lt;FrankP&gt; demory, I appreciate the work, and it's exactly what I needed; but I've yet to use your fix ... will do so after the Aug 6 release.  My code didn't play well with your changes, and was taking control and not giving it up to the elevation graph.  I'm running out of time for Aug 6th, so froze .js changes until a patch later in August
  * 13:43 &lt;demory&gt; FrankP, ok. Let me know if I can help any further w/ that.
  * 13:44 &lt;FrankP&gt; grant_h and novalis_dt -- have there been fixes to osm / otp since Tuesday that I should consider getting into the Aug 6th release?
  * 13:44 &lt;FrankP&gt; This release: http://maps.trimet.org/otp.v 
  * 13:45 &lt;FrankP&gt; commit 62bb0b4a9ac52c9ec293ab05afbeaa70b715309b Author: novalis &lt;novalis@openplans.org&gt; Date: Mon Jul 23 20:10:25 2012 -0400 fix #787
  * 13:45 &lt;novalis_dt&gt; There are not.
  * 13:45 &lt;novalis_dt&gt; The fixes since then are bike rental stuff
  * 13:45 &lt;FrankP&gt; Cool...thanks.
  * 13:46 &lt;grant_h&gt; FrankP: As far as OSM, I've found some errors due to the redaction in the past couple days and still have a little bit of ground to cover, so maybe early next week would be a good time to grab the data
  * 13:47 &lt;FrankP&gt; OK Grant...I'll do that
  * 13:52 &lt;demory&gt; any other updates?
  * 13:52 &lt;novalis_dt&gt; Nope.
  * 13:53 &lt;demory&gt; btw, i assume people got my email -- let me know if you have any "news" items for the website. I want to start doing that fairly regularly
  * 13:53 &lt;demory&gt; otherwise, i guess we're done
  * 13:54 &lt;FrankP&gt; thanks, David...take care all