  * 13:30 &lt;novalis_dt&gt; Hello, everyone
  * 13:31 &lt;mele&gt; hi
  * 13:31 &lt;demory&gt; hey there
  * 13:32 &lt;demory&gt; mele should we wait for Frank / Grant?
  * 13:33 &lt;mele&gt; I think Frank is at something else this morning, I don't think he will be able to make it
  * 13:33 &lt;mele&gt; Grant should be along shortly
  * 13:33 -!- grant_h [d819d1f2@gateway/web/freenode/ip.216.25.209.242] has joined #opentripplanner
  * 13:33 &lt;mele&gt; but we can probably go ahead
  * 13:34 &lt;mele&gt; oh speak of the devil :)
  * 13:34 &lt;grant_h&gt; just in time
  * 13:34 &lt;novalis_dt&gt; I've spent the past week fixing misc bugs and adding features.
  * 13:35 &lt;demory&gt; my update: have an authenticated version of the unified OTP endpoint w/ about 50 metros behind it. also getting ready to migrate the public deployer site to the new workflow, which has been in "test" mode for the last several weeks. And busy w/ the IDEA Analyst proposal
  * 13:38 &lt;novalis_dt&gt; I also wanted to chat with Andrew and mattwigway  about the reversing issue.
  * 13:39 &lt;demory&gt; sure.. first, any other "general" updates?
  * 13:39 &lt;abyrd&gt; I'm checking out the quality of Paris biking routes and the first public GTFS feed for Paris (regional rail),  working on the IDEA grant with demory, and now merging the classes and methods used in map-tile-analyst with those used in batch-analyst
  * 13:40 &lt;mattwigway&gt; novalis_dt, I actually have to jump off and go to class now
  * 13:41 &lt;mattwigway&gt; I'll be back on around ~4pm ET
  * 13:41 &lt;novalis_dt&gt; mattwigway, ok, chat with you then
  * 13:41 &lt;mattwigway&gt; actually make that 4:30
  * 13:41 &lt;novalis_dt&gt; sure
  * 13:41 &lt;abyrd&gt; which should facilitate using analyst more flexibly via a web API
  * 13:41 -!- mattwigway [~mattwigwa@169-231-127-84.wireless.ucsb.edu] has quit [Remote host closed the connection]
  * 13:43 &lt;demory&gt; anything worth mentioning here from SotM?
  * 13:44 &lt;mele&gt; it was awesome
  * 13:44 &lt;mele&gt; that is all
  * 13:44 &lt;demory&gt; good!
  * 13:44 &lt;grant_h&gt; I concur
  * 13:45 &lt;grant_h&gt; you can view all the talks on the osm wiki
  * 13:45 &lt;grant_h&gt; they should be up in the next few days
  * 13:45 &lt;mele&gt; http://wiki.openstreetmap.org/wiki/State_Of_The_Map_U.S._2012/Schedule 
  * 13:45 &lt;grant_h&gt; here's the link http://wiki.openstreetmap.org/wiki/State_Of_The_Map_U.S._2012/Schedule 
  * 13:45 &lt;demory&gt; great, thanks
  * 13:45 &lt;mele&gt; beat you!
  * 13:45 &lt;mele&gt; they should be posting videos soon too
  * 13:45 &lt;grant_h&gt; dang it!
  * 13:46 &lt;demory&gt; i'll add links to the OTP-relevant ones from our wiki too
  * 13:47 &lt;novalis_dt&gt; I should post my slides somewhere
  * 13:47 &lt;mele&gt; yes, you should post them at the link above! :)
  * 13:47 &lt;demory&gt; novalis_dt, will they be uploaded to the osm wiki eventually?
  * 13:48 &lt;novalis_dt&gt; I guess I'll link to them from the wiki
  * 13:48 &lt;demory&gt; ah, so it's up to the individual presenters
  * 13:49 &lt;demory&gt; ok, anything else for the check in?
  * 13:50 &lt;demory&gt; oh, i have one thing I've been meaning to ask about:
  * 13:51 &lt;demory&gt; anyone know what happened to the formatting at http://opentripplanner.org/apidoc/ 
  * 13:51 &lt;demory&gt; ?
  * 13:51 &lt;demory&gt; looks like it's trying to read a stylesheet that no longer exists
  * 13:52 &lt;novalis_dt&gt; Weird.
  * 13:52 &lt;demory&gt; that's enunciate-generated, right?
  * 13:52 &lt;novalis_dt&gt; yep
  * 13:52 &lt;novalis_dt&gt; (BTW, I added a link to the slides)
  * 13:52 &lt;demory&gt; thanks
  * 13:53 &lt;abyrd&gt; I imagine this is due to changing the version of enunciate
  * 13:54 &lt;demory&gt; ok. should i ticket it?
  * 13:54 &lt;abyrd&gt; I'll ticket it and take a look at it.
  * 13:54 &lt;demory&gt; ok, thanks
  * 13:55 &lt;demory&gt; alright, anything else?
  * 13:55 &lt;novalis_dt&gt; nope
  * 13:55 &lt;abyrd&gt; one other thing:
  * 13:55 &lt;abyrd&gt; do we have a target date for the 1.0 release?
  * 13:56 &lt;kpw_&gt; abyrd, we should push 1.0 when we launch the api for the app
  * 13:56 &lt;kpw_&gt; what's pending?
  * 13:57 &lt;abyrd&gt; I was going through issues and closed out the old milestones, and was thinking about what should fall under 1.0
  * 13:57 &lt;novalis_dt&gt; There are a bunch of bugs that I would like to squash
  * 13:57 &lt;abyrd&gt; not sure exactly what we want in there, but anyone can move tickets in or out of 1.0
  * 13:58 &lt;demory&gt; so, two larger things i'd love to see in 1.0 are: (1) the leaflet ui, and (2) expanded support for realtime locations
  * 13:58 &lt;abyrd&gt; maybe we should all take a quick look through and triage a bit
  * 13:58 &lt;demory&gt; i can handle (1), but that's at least a week of work, probably
  * 13:59 &lt;mele&gt; and I'm sure Frank will want to talk to you about what that will mean for us
  * 13:59 &lt;mele&gt; re: Leaflet UI
  * 14:00 &lt;demory&gt; yeah, there needs to be some coordination on that. i know the folks in Poland are working on something too
  * 14:00 &lt;demory&gt; for the record, i don't see the openlayers UI as going away, and i think we can have some shared code between the two
  * 14:01 &lt;mele&gt; cool
  * 14:01 &lt;demory&gt; but i do think we need a mobile-friendly ui for the next big release
  * 14:01 &lt;demory&gt; let's chat more next time Frank is on
  * 14:01 &lt;mele&gt; I agree, and I know Frank would like a mobile-friendly UI too, but I don't think he's anywhere close to switching to Leaflet for the main UI
  * 14:01 &lt;mele&gt; yep
  * 14:02 &lt;demory&gt; sure
  * 14:03 &lt;demory&gt; anyway, abyrd, we didn't directly answer your question about a release date
  * 14:03 &lt;demory&gt; kpw_, you have a target date in mind for the api
  * 14:03 &lt;demory&gt; ?
  * 14:03 &lt;abyrd&gt; well, I think no one is absolutely sure, but I thought we should stick a date on the milestone and tag a few important issues
  * 14:04 &lt;demory&gt; abyrd, what do you think about including expanded support for realtime in 1.0 (i.e. supporting GTFS-RT)? how much work is left there?
  * 14:07 &lt;demory&gt; well, i'll throw out a date: how about Nov 30? gives us about a month and a half..
  * 14:07 &lt;abyrd&gt; basic support is just a matter of a) polling rather than streaming the data, which is trivial
  * 14:08 &lt;abyrd&gt; and b) making a module that makes trip updates out of GTFS RT instead of dutch KV8. It will probably pose no problem, I just need a data source to test with.
  * 14:09 &lt;abyrd&gt; I can ask the OpenOV guys to export me some GTFS-RT, I think they already have a converter.
  * 14:09 &lt;abyrd&gt; I'll ticket this as well and put it under 1.0
  * 14:09 &lt;demory&gt; ok, cool
  * 14:10 &lt;demory&gt; btw, I was part of a hackathon team here recently that wrote a dummy GTFS-RT feed for the trains in Atlanta
  * 14:10 &lt;demory&gt; I can expose that if it would be helpful for testing
  * 14:11 &lt;demory&gt; (dummy in the sense that's it's just based on schedules -- there's no *real* realtime feed available)