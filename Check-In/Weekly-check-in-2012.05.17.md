  * 13:32 &lt;demory&gt; say, its check-in time!
  * 13:32 &lt;demory&gt; shall we get started?
  * 13:32 &lt;kpw_&gt; demory, thanks!
  * 13:33 &lt;demory&gt; sure -- perhaps the graph will be ready after we finish the check in!
  * 13:33 &lt;demory&gt; my update: mainly working on this demo of the planned nyc bikeshare system using otp. look for something public soon!
  * 13:33 &lt;demory&gt; btw, lots of front-end work being done for this that should evolve into a more general new otp webapp
  * 13:34 &lt;FrankP&gt; demory ... mobile web browser compatable too?
  * 13:35 &lt;novalis_dt&gt; I've been working on random bugs reported by users.  I just noticed, however, that we had gotten a little sloppy with our use of GeometryFactory, so I just cleaned that up.
  * 13:36 &lt;novalis_dt&gt; And Andew and I have been thinking about more general memory improvements
  * 13:36 &lt;novalis_dt&gt; Most of which, unfortunately, are just working around Java's weakness.
  * 13:38 &lt;FrankP&gt; I've fixed a few issues with the UI...also met with customer service folks this week (field trips).  Interesting thing, routing wise, they need a booking system (internal tool, maybe external) that can block out trips (or trip segments), where a previous school fieldtrip has been booked.
  * 13:38 &lt;novalis_dt&gt; BTW, FrankP and mele, I've been thinking hard about this bike-walking thing, and I still don't have a good solution
  * 13:39 &lt;mele&gt; that's okay, just keep thinking. :) the request came from kind of a bike-celebrity over here so it would be nice to get it to work right
  * 13:39 &lt;novalis_dt&gt; Yep
  * 13:39 &lt;novalis_dt&gt; For humans, it's clear, but for the machine, much less so
  * 13:39 &lt;mele&gt; yeah
  * 13:40 &lt;FrankP&gt; simple thinker asks, can't just jack up the penalty to dismount / mount the bike
  * 13:40 &lt;novalis_dt&gt; Last time we messed with this, we ended up going a very long way around to avoid a bridge
  * 13:40 &lt;novalis_dt&gt; Or, more generally, to avoid walking the first/last half-block
  * 13:41 &lt;novalis_dt&gt; The parameter was tuned more-or-less correctly until we started getting more crosswalks etc
  * 13:42 &lt;novalis_dt&gt; Also, there are bikeable crosswalks and sidewalks
  * 13:42 &lt;novalis_dt&gt; which make things worse
  * 13:43 &lt;demory&gt; FrankP, yes, this ui should be more mobile-friendly than the current one
  * 13:44 &lt;mele&gt; yay for mobile-friendly!
  * 13:44 &lt;FrankP&gt; what api(s) does it use?
  * 13:45 &lt;novalis_dt&gt; Leaflet, at least
  * 13:46 &lt;demory&gt; leaflet for the mapping, jquery (+ ui) under the hood
  * 13:46 &lt;FrankP&gt; think we could use jQuery mobile for both desktop & mobile?
  * 13:46 &lt;demory&gt; leaflet has capability for mobile optimizations that I still need to look in to
  * 13:46 &lt;demory&gt; the initial focus is on the desktop
  * 13:47 &lt;FrankP&gt; yeah, I see maps that work with both touch and mouse with leaflet...wasn't sure it was doing that automatically, or...
  * 13:47 &lt;kpw_&gt; demory, some mobile optimziation underway now!
  * 13:47 &lt;demory&gt; FrankP, haven't worked w/ JQuery mobile
  * 13:47 &lt;demory&gt; does it replace JQ UI?
  * 13:48 &lt;demory&gt; kpw_, awesome
  * 13:49 &lt;FrankP&gt; you still include the jquery core library, then use the mobile stuff.  it has more limited widgets & windows...but those limits can be a good thing...
  * 13:50 &lt;FrankP&gt; I like the idea of having a single UI for both web and desktop.  maybe it's unrealistic though.
  * 13:51 &lt;demory&gt; well we're currently making very limited use of the jquery ui stuff, so it might be feasible to drop in the mobile library instead
  * 13:51 &lt;FrankP&gt; fwiw, this was done with jquery mobile (beta version last year): http://maps5.trimet.org/bh/m.html 
  * 13:51 &lt;mele&gt; oh no our old project.. haha
  * 13:52 &lt;mele&gt; FrankP I have something similar I just  finished building off of it to show you sometime
  * 13:53 &lt;demory&gt; btw, this is that nyc bikeshare demo (and new ui): http://cibi.me/ 
  * 13:53 &lt;demory&gt; still a work in progress, but it's getting there!
  * 13:54 &lt;FrankP&gt; one last question on the new ui: any plans to change the localization (e.g., use the portable objects)?
  * 13:55 &lt;demory&gt; we're sort of putting off localization until the next rev of this (i.e. after the initial launch of this NYC demo)
  * 13:56 &lt;demory&gt; but we definitely want to put some real thought into that
  * 13:56 &lt;demory&gt; and make sure we're doing whatever is most up to date w/ that
  * 13:57 &lt;demory&gt; i'm certainly open to specific input / suggestions there -- localization isn't really an area of expertise for me
  * 13:58 &lt;FrankP&gt; cool.  the url (port) got firewalled from my desktop, but my iPhone worked well.  Looks really good.
  * 13:58 &lt;kpw_&gt; frankp, what port?
  * 13:58 &lt;kpw_&gt; we must be doing something wrong...
  * 13:58 &lt;FrankP&gt; oh forget it, that port is from websense:  http://172.25.90.50:15871/cgi-bin/blockpage.cgi?ws-session=3221339553 
  * 13:59 &lt;FrankP&gt; kpw_, not your wrong...that silly firewall we have here is wrong.  probably doesn't like the .me domain
  * 14:00 &lt;mele&gt; frank you can visit it from http://nyc-bike.deployer.opentripplanner.org/#/ too 
  * 14:04 &lt;demory&gt; anything else for the check in?
  * 14:04 &lt;novalis_dt&gt; Nothing here
  * 14:05 &lt;abyrd&gt; just updated the Analyst demo to 0.7.5
  * 14:05 &lt;demory&gt; yes, thanks -- deployer is updated, rebuilding the nyc bikeshare graph now
  * 14:06 &lt;demory&gt; that should fix some of the trips that aren't planning right now
  * 14:07 &lt;demory&gt; oh, also, mark your calendars for an OTP webinar hosted by CUTR on the 31st, two weeks from today
  * 14:07 &lt;demory&gt; 1 pm ET -- it will likely pre-empt our check in that week
  * 14:07 &lt;novalis_dt&gt; Ok, we'll reschedule
