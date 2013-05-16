  * 13:32 &lt;demory&gt; hello everyone
  * 13:33 &lt;FrankP&gt; Hey demory ... if you didn't see, a question you might want to answer in the user group today: https://groups.google.com/forum/?fromgroups=#!msg/opentripplanner-users/37cMdiE-dZw/sFWMPOy-w10J 
  * 13:34 &lt;demory&gt; ah, thanks FrankP
  * 13:34 &lt;demory&gt; I know Stephane, we've worked together on some OTP stuff before
  * 13:35 &lt;demory&gt; i'll get in touch w/ him and bring him up to speed on the new company, SFC, etc.
  * 13:35 &lt;demory&gt; I wonder if the strange routing issues are related to what you've been seeing
  * 13:36 &lt;demory&gt; abyrd is working on that this week, btw
  * 13:36 &lt;mattwigway&gt; It might also just be unlinked stops (which is a common problem, I think... something I had when first starting with OTP)
  * 13:36 &lt;FrankP&gt; not sure ... sounds more like lack of paths in OSM (but it could be the stuff I've seen)
  * 13:36 &lt;demory&gt; (he is unable to join today -- in Delft for a code sprint on the OTP NL project)
  * 13:37 &lt;FrankP&gt; cool
  * 13:39 &lt;demory&gt; my update -- just checked in a series of new UI enhancements, and *just*  updated the demo at http://trimet-ctm.deployer.opentripplanner.org/ -- still need to make sure everything's working there 
  * 13:40 &lt;mattwigway&gt; I'm still working on accessibility analysis with batch analyst, although this week I've been sidetracked on OSM fixes.
  * 13:40 &lt;FrankP&gt; On the bug front, Andrew asked about 1 of my bugs ... he couldn't reproduce, but I'm still seeing it happen.  There are a few new bugs added on Monday.  OTP seems not to be using (or not weighting highly enough) preferred transfers.
  * 13:41 &lt;demory&gt; yeah, i know he saw the ones you posted Monday; was going to work on that this week
  * 13:42 &lt;demory&gt; i'll be working next on the Field Trip module -- need to do some debugging there
  * 13:44 &lt;demory&gt; on another topic -- is anyone here going to State of the Map US in SF in June?
  * 13:44 &lt;mattwigway&gt; When is it in June?
  * 13:44 &lt;demory&gt; I am planning being there -- am out in CA then anyway
  * 13:44 &lt;demory&gt; June 8-9
  * 13:44 &lt;mattwigway&gt; Ah, then no :(
  * 13:44 &lt;demory&gt; w/ optional days on the 7th and 10th
  * 13:45 &lt;FrankP&gt; nope
  * 13:45 &lt;demory&gt; ok. well I'll be there and am planning on proposing an OTP-related session
  * 13:45 &lt;FrankP&gt; BTW David...new UI is looking really nice
  * 13:45 &lt;demory&gt; tomorrow is the deadline for proposals
  * 13:46 &lt;demory&gt; thanks Frank!
  * 13:46 &lt;demory&gt; looks like the new integrated Analyst module isn't working online -- that's something I'd like to have for the meetings in two weeks
  * 13:47 &lt;demory&gt; I know there is interest in Analyst from ODOT and the TriMet planning folks
  * 13:47 &lt;mattwigway&gt; What exactly does the integrated analyst module do? Is it stock OTP analyst or batch analyst?
  * 13:47 &lt;mattwigway&gt; I'm finding that batch analyst is much more powerful.
  * 13:48 &lt;demory&gt; it just uses the stock analyst now
  * 13:48 &lt;demory&gt; though it isn't doing anything on that demo -- I'll look into that
  * 13:48 &lt;mattwigway&gt; I think batch analyst is something that would be more useful were it to have a GIS plugin front end.
  * 13:49 &lt;demory&gt; but it's supposed to be drawing the isochrone rasters as the default behavior
  * 13:49 &lt;demory&gt; so, mattwigway, before I go to Portland (the week of May 6th) we should probably talk more about the status of your work on batch analyst
  * 13:50 &lt;mattwigway&gt; sure, that'd be great
  * 13:50 &lt;demory&gt; i agree it is more powerful, and probably of greater interest to the planning folks there
  * 13:50 &lt;mattwigway&gt; I haven't written much code (I came up with one new accessibility measure)
  * 13:50 &lt;mattwigway&gt; but yes for planning it can do everything stock analyst can do and a lot more
  * 13:51 &lt;mattwigway&gt; well, I need to write one more class to make it generate isochrones, but that's definitely possible
  * 13:51 &lt;mattwigway&gt; I'm using it for accessibility analysis, using a gravity model right now, but it has the potential for much more powerful models of accessibility
  * 13:52 &lt;mattwigway&gt; probably the most applicable paper from the transit side is Busby 2004
  * 13:52 &lt;mattwigway&gt; And Geurs et al from the math side
  * 13:53 &lt;mattwigway&gt; That's Busby, Jeffrey R. 2004. �Accessibility-Based Transit Planning�. Massachusetts Institute of Technology. http://hdl.handle.net/1721.1/32414. 
  * 13:53 &lt;mattwigway&gt; and Geurs, Karst T, and Bert van Wee. 2004. �Accessibility Evaluation of Land-use and Transport Strategies: Review and Research Directions.� Journal of Transport Geography 12 (2): 127�140. doi:10.1016/j.jtrangeo.2003.10.005. http://www.sciencedirect.com/science/article/pii/S0966692303000607. 
  * 13:53 &lt;demory&gt; great -- maybe we can connect by phone sometime? I'd like to talk this through in more detail before my trip
  * 13:53 &lt;mattwigway&gt; yeah that would be great; this week[end] is pretty busy for me but maybe next week?
  * 13:54 &lt;demory&gt; yeah, next week is pretty open for me
  * 13:54 &lt;mattwigway&gt; I'll have to look at my schedule but I can email you.
  * 13:55 &lt;mattwigway&gt; abyrd probably know more about it than I do at this point though.
  * 13:55 &lt;mattwigway&gt; I think batch analyst is potentially material for a webinar though.
  * 13:55 &lt;demory&gt; great. I may loop in abyrd too; he may want to sit in on this as well
  * 13:55 &lt;mattwigway&gt; It can definitely do things that we don't see too much outside of academia.
  * 13:56 &lt;demory&gt; yeah, sounds like it
  * 13:56 &lt;demory&gt; ok, we'll follow up by email there
  * 13:56 &lt;mattwigway&gt; The Busby thesis has some great case studies of accessibility-based transit planning in Chicago, and is the only example I know of of before-and-after accessibility analysis.
  * 13:57 &lt;mattwigway&gt; in a real-world transit setting.
  * 13:57 &lt;demory&gt; Ok, I'll take a look at those before we chat. Thanks for the links
  * 13:57 &lt;mattwigway&gt; So I'd recommend a glance at that, esp. pages 20-25 and around 91.
  * 13:57 &lt;mattwigway&gt; It's also free because it's an MIT thesis :)
  * 13:58 &lt;mattwigway&gt; Geurs et al. is probably more applicable for developers than for users.
  * 14:00 &lt;demory&gt; sure, i'll take a look at both. thanks!
  * 14:00 &lt;mattwigway&gt; you're welcome!
  * 14:00 &lt;demory&gt; so, anything else for the check-in today?
  * 14:03 &lt;mattwigway&gt; nothing here.