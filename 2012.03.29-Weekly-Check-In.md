  * 13:33 &lt;demory&gt; hello everyone!
  * 13:34 &lt;grant_h&gt; hello
  * 13:34 &lt;novalis_dt&gt; andrewbyrd, what's up with Graph.nearestVertex?
  * 13:35 &lt;novalis_dt&gt; Re meeting, I'm working on optionally treating transfers.txt as a source of pathways, to handle NYCT subways.
  * 13:36 &lt;demory&gt; my update is pretty quick -- various workflow improvements and testing / debugging for OTPSetup. the public version at deployer.otp.org now supports fare factory selection, direct downloading of graphs. and a number of enhancements on the admin side
  * 13:36 &lt;demory&gt; currently trying to figure out what's going on w/ a large (13 feed!) build we're trying for the NY/NJ area
  * 13:37 &lt;mele&gt; sounds fun
  * 13:38 &lt;andrewbyrd&gt; novalis_dt: it's a very inefficient method to find the nearest vertex. doesn't appear to be used anywhere. Why do you ask?
  * 13:38 &lt;novalis_dt&gt; andrewbyrd, well, I thought you might have some use in mind for it -- if not, I'm going to delete it
  * 13:38 &lt;andrewbyrd&gt; yeah, i would hate for someone to call that in a loop.
  * 13:40 &lt;andrewbyrd&gt; I'm looking at some MOA* bugs, and looking into automated stop time filtering.
  * 13:42 &lt;andrewbyrd&gt; we did another bugfix release yesterday
  * 13:42 &lt;andrewbyrd&gt; and I just asked the OBA list about this string intern slowdown issue
  * 13:43 &lt;demory&gt; re 0.5.3 -- you did turn string interning off, right?
  * 13:43 &lt;andrewbyrd&gt; demory: yes, it's off.
  * 13:44 &lt;demory&gt; ok, thanks
  * 13:44 &lt;andrewbyrd&gt; and speaking of OBA it looks like we have an indirect dependency on a one-year-old version of the CSV reader... should we just move up to the most recent release of OBA-GTFS?
  * 13:44 &lt;demory&gt; i don't think that's the problem w/ ny but I'll do some more testing after the current test build
  * 13:45 &lt;andrewbyrd&gt; demory, I don't think it should cause any crashes. I've been doing NYC builds locally for a couple of days and varying that method.
  * 13:45 &lt;kpw&gt; what's with the old dependency?
  * 13:45 &lt;novalis_dt&gt; andrewbyrd, actually, I was going to upgrade OBA-GTFS anyway
  * 13:45 &lt;novalis_dt&gt; Because the new version has a method I need.
  * 13:47 &lt;andrewbyrd&gt; I don't know, but I just cloned OBA-GTFS and the csv reader to make a patch, and there has been a bit of change since the version we are using
  * 13:50 &lt;demory&gt; OK any other check-ins / updates? TriMet folks, anything on your end?
  * 13:50 &lt;mele&gt; we've been mostly focusing on making sure the license change doesn't break everything
  * 13:51 -!- mattwigway [9912236f@gateway/web/freenode/ip.153.18.35.111] has joined #opentripplanner
  * 13:51 &lt;kpw&gt; oh yeah, how big of an impact is that having?
  * 13:51 &lt;mele&gt; everything looks good here now but it's a big issue in other places
  * 13:51 &lt;kpw&gt; yikes!
  * 13:51 &lt;novalis_dt&gt; Which license change?
  * 13:51 &lt;kpw&gt; how much data is going away?
  * 13:51 &lt;mele&gt; i'm not  sure what the data situation is over there...
  * 13:51 &lt;mele&gt; it depends, let me get a link for you
  * 13:52 &lt;grant_h&gt; yeah, I know parts of California are going to lose a lot of data
  * 13:52 &lt;mattwigway&gt; Is this the OSM license change we're discussing?
  * 13:52 &lt;mele&gt; openstreetmap
  * 13:52 &lt;mele&gt; they're deleting all edits by everyone that hasn't agreed to the new terms starting on sunday
  * 13:52 &lt;mele&gt; and the database will be read-only for at least a few days
  * 13:52 &lt;novalis_dt&gt; Oy.
  * 13:52 &lt;demory&gt; wow
  * 13:52 &lt;kpw&gt; yeah, that's really scary
  * 13:53 &lt;mele&gt; looks pretty good where you are
  * 13:53 &lt;mele&gt; http://cleanmap.poole.ch/?zoom=12&lat=40.75346&lon=-74.00342&layers=00B0 
  * 13:53 &lt;mele&gt; people have been working hard to get things caught up
  * 13:53 &lt;demory&gt; perhaps this is a good time to refresh planet.osm on the deployer server
  * 13:53 &lt;mele&gt; the "badmap" shows things that will probably go misisng
  * 13:54 &lt;mele&gt; demory: yeah it would be a really good time to do that
  * 13:55 &lt;novalis_dt&gt; Looks like we're losing some subway stations -- someone should run go-sync.
  * 13:55 &lt;mele&gt; Los Angeles is in a world of hurt, and some other towns and cities, but mostly things look ok
  * 13:55 &lt;novalis_dt&gt; Whoa, and Mosco St, where I get my thai groceries and 5/$1 dumplings!
  * 13:55 &lt;grant_h&gt; I know South Carolina is in really bad shape as well
  * 13:56 &lt;kpw&gt; that's really sad
  * 13:56 &lt;kpw&gt; folks should have triaged this and tried to patch those gaps...
  * 13:56 &lt;kpw&gt; this is going to be a big setback for osm
  * 13:56 &lt;mattwigway&gt; Holy cow, whole streets missing in SF, and Golden Gate Park!
  * 13:56 &lt;novalis_dt&gt; Are people just refusing to relicense? Or has nobody contacted them?  Or do they juts not respond to email?
  * 13:56 &lt;mele&gt; yeah i'm a little worried about how much it will piss off the data consumers
  * 13:56 &lt;kpw&gt; it will big time
  * 13:56 &lt;mele&gt; people have been trying to contact them for a long time
  * 13:56 &lt;kpw&gt; google will be all over this
  * 13:57 &lt;mele&gt; some have must moved on, some are refusing out of spite/silliness
  * 13:57 &lt;kpw&gt; i think the osm folks should have pusehd to replace the important data
  * 13:57 &lt;mele&gt; oh they have
  * 13:57 &lt;mele&gt; there just aren't enough people to actually get everything done in time
  * 13:57 &lt;kpw&gt; oh wow, yikes
  * 13:58 &lt;mele&gt; yeah so we've been working on that, and adding platforms for bus and train stops etc
  * 13:59 &lt;novalis_dt&gt; I think the new license is not very good.
  * 13:59 &lt;mele&gt; yeah some people have refused it because they really don't agree with it too, and so their work will be lost
  * 13:59 &lt;kpw&gt; why?
  * 13:59 &lt;mele&gt; it's a shame
  * 14:00 &lt;novalis_dt&gt; It specifies various specific EU laws rather than being something that would work everywhere
  * 14:00 &lt;novalis_dt&gt; Some of it is barely English.
  * 14:00 &lt;mele&gt; i think we're going to be losing most of the west coast's coastline -- should be fun
  * 14:01 &lt;mattwigway&gt; I would assume that they would fall back to the TIGER import, but it looks like there are even some TIGER streets missing.
  * 14:01 &lt;mele&gt; right things have definetly happened since the tiger import
  * 14:02 &lt;mele&gt; and whenever someone (who didn't agree to the license) split a tiger street, that becomes something they created
  * 14:02 &lt;grant_h&gt; mele: I heard that, but i know mapnik doesn't even use the coastlines in osm for their rendering (they use a separate shapefile
  * 14:02 &lt;mele&gt; yeah i hope they figure out the right way to approach it, grant, i just don't really know that they'll have a handle on everything right away
  * 14:02 &lt;mele&gt; i expect some chaos for a few weeks
  * 14:02 &lt;mele&gt; hopefully i'm just being pessimistic
  * 14:03 &lt;mele&gt; it's pretty bad timing though with all the good press osm has been getting lately
  * 14:03 &lt;mattwigway&gt; RE: tiger, will the old TIGER streets be reinstated if those edits are reverted?
  * 14:04 &lt;novalis_dt&gt; It is not necessarily possible to do that
  * 14:04 &lt;grant_h&gt; I thik things will be fine, most major cities are in really good shape plus I think this whole process has and will encourage people to more actively map
  * 14:04 &lt;mele&gt; mattwigway: i haven't been able to sort out exactly what they're going to do
  * 14:04 &lt;mele&gt; yeah grant is generally more optimistic than i am :)
  * 14:06 &lt;novalis_dt&gt; OK, so OSMpocalypse aside, anyone else have anything?
  * 14:06 &lt;grant_h&gt; mattwigway: the details on what exactly is retained are a bit murky, but is a feature is created by somone that hasn't agreed to the new license it definitely gets deleted (and this the case with one half a of tiger way when it's split in two by a non-agreer)
  * 14:07 &lt;kpw&gt; so team otp, let's keep our planet.pfb...
  * 14:07 &lt;demory&gt; oh one quick thing
  * 14:07 &lt;demory&gt; the deadline for railvolution submittals is tomorrow
  * 14:07 &lt;andrewbyrd&gt; there was talk a few days ago about improved stop time interpolation, is that something you want to work on sooner or later?
  * 14:08 &lt;demory&gt; anyone doing anything otp-related? we are planning to submit something focused on the analyst work
  * 14:08 &lt;novalis_dt&gt; What systems does it affect?
  * 14:08 &lt;andrewbyrd&gt; because I need to apply interpolation to repeated stop times, for at least one project
  * 14:09 &lt;novalis_dt&gt; repeated stop times?
  * 14:09 &lt;andrewbyrd&gt; kpw: looks like the current planet file will continue to be available "forever" under CC license
  * 14:10 &lt;kpw&gt; oh! cool
  * 14:10 &lt;novalis_dt&gt; Sure, but it will get more and more out of date.
  * 14:10 &lt;kpw&gt; oh! right it forks
  * 14:10 &lt;kpw&gt; which is bad
  * 14:10 &lt;andrewbyrd&gt; novalis_dt: right, but we don't need to hurry out and buy drives to back it up on
  * 14:11 &lt;novalis_dt&gt; Yep.
  * 14:12 &lt;andrewbyrd&gt; well, wait... if one license allows incorporating changes from the other...
  * 14:12 &lt;novalis_dt&gt; The problem is a bit complex
  * 14:13 &lt;novalis_dt&gt; I don't think either really does grant all the rights the other does.
  * 14:13 &lt;kpw&gt; demory: sorry, re railvolution
  * 14:13 &lt;kpw&gt; let's submit in the innovation track
  * 14:13 &lt;kpw&gt; i think the analyst work is perfect and we should be able to re-use some of our existing text
  * 14:13 &lt;kpw&gt; do you want to work together on that in the am?
  * 14:14 &lt;andrewbyrd&gt; novalis_dt: re repeated stop times, I have a route in SF where instead of leaving stoptimes blank for non-timepoint stops, they repeated the last timepoint over and over
  * 14:14 &lt;andrewbyrd&gt; I thought it would be a reasonable default to treat repeated stop times as if they were blank in the GTFS and interpolate them
  * 14:14 &lt;demory&gt; kpw: sure. I may put together a draft abstract this afternoon
  * 14:15 &lt;kpw&gt; great!
  * 14:15 &lt;demory&gt; we can probably borrow from some of the other analyst narrative we've written for other purposes
  * 14:15 &lt;novalis_dt&gt; andrewbyrd, that is insane, but yes, that's a reasonable default
  * 14:16 &lt;andrewbyrd&gt; kpw: do you guys need any visuals for the analyst paper?
  * 14:16 &lt;demory&gt; andrewbyrd, i think they just want a text summary
  * 14:17 &lt;demory&gt; although, we could point them to something online. maybe this is a good time to update that demo..
  * 14:18 &lt;demory&gt; i may look into that today/tomorrow
  * 14:18 &lt;andrewbyrd&gt; novalis_dt, this is the cause of the infinite speed warnings you will now see when building some graphs
  * 14:18 &lt;novalis_dt&gt; andrewbyrd, I haven't really done anything in SF, so I haven't noticed.
  * 14:19 &lt;andrewbyrd&gt; unfortunately I see infinite speed warnings in many graph builds
  * 14:19 &lt;novalis_dt&gt; I see non-infinite-but-high speed warnings often
  * 14:21 &lt;andrewbyrd&gt; they are annotated HOP_ZERO_TIME if the arrive/depart times match exactly, otherwise HOP_SPEED of infinity if the depart time is the same as the arrive time.  13000 of them in New York for example.
  * 14:23 &lt;novalis_dt&gt; One problem with better interpolation is that it should probably rely on the street matching code
  * 14:23 &lt;andrewbyrd&gt; right, that's why I was asking. I don't want to spend time on doing this fast, then just replace it later.
  * 14:24 &lt;novalis_dt&gt; I'm really feeling like there's some kind of chicken/egg problem
  * 14:25 &lt;novalis_dt&gt; Because I think having OTP spend a bunch of time fixing up bad GTFS is unfortunate
  * 14:25 &lt;novalis_dt&gt; Since other tools might like better GTFS too
  * 14:25 &lt;novalis_dt&gt; I think it makes more sense to have a generic GTFS fixing tool
  * 14:25 &lt;novalis_dt&gt; Which I know KPW has been working on, but I'm not sure what the status is
  * 14:25 &lt;andrewbyrd&gt; I know what you mean
  * 14:25 &lt;novalis_dt&gt; That's one reason a I broke the OSM loading code out into a separate package
  * 14:25 &lt;novalis_dt&gt; So that other tools could use it
  * 14:26 &lt;novalis_dt&gt; My hope is eventually to remove the MapBuilder stuff from OTP and rebuild it outside with some tool that reads OSM and GTFS and lets you do things like snap stops to geometry and other such
  * 14:27 &lt;andrewbyrd&gt; how far along is the basic GTFS fixer? I need to do this very soon, like tomorrow and this weekend, but it would be nice if it fit into a more generic tool.
  * 14:28 &lt;novalis_dt&gt; You need better interpolation or just some interpolation?
  * 14:29 &lt;andrewbyrd&gt; it would be nice if we used proper distance, but any interpolation would be better than giving trips with 0-second transit legs
  * 14:31 &lt;novalis_dt&gt; Right, so I would say just hack in something that deletes duplicate times from StopTimes and then let the idiotic interpolator do the work
  * 14:31 &lt;novalis_dt&gt; And at some point we'll figure out a roadmap for our transit editing suite
  * 14:31 &lt;andrewbyrd&gt; sounds good
  * 14:34 &lt;novalis_dt&gt; Ok, back to transfers for me
  * 14:35 -!- andrewbyrd [~syncopate@AMontsouris-652-1-28-99.w83-202.abo.wanadoo.fr] has quit [Quit: Leaving]
  * 14:35 &lt;novalis_dt&gt; Unless anyone has anything else
  * 14:36 &lt;grant_h&gt; nothing here, talk to you guys next week
  * 14:36 -!- grant_h [18166085@gateway/web/freenode/ip.24.22.96.133] has quit [Quit: Page closed]
  * 14:36 &lt;demory&gt; nope, i think that's it
  * 14:37 &lt;demory&gt; have a good week!
  * 14:37 &lt;mele&gt; talk to you guys after osmpocalypse :)
