* 13:32 &lt;demory&gt; hello all
* 13:32 &lt;novalis_&gt; hi demory
* 13:33 &lt;demory&gt; shall we get started?
* 13:33 &lt;FrankP&gt; hi David
* 13:33 &lt;novalis_&gt; Sure!
* 13:33 &lt;demory&gt; ok
* 13:33 &lt;demory&gt; anyone else there?
* 13:34 &lt;demory&gt; i guess it's just us for now
* 13:34 &lt;demory&gt; maybe we can start with quick check-ins
* 13:34 &lt;demory&gt; i'll start
* 13:34 &lt;demory&gt; i've mostly been working on admin / non-technical stuff
* 13:34 &lt;demory&gt; the website, roadmap, etc.
* 13:35 &lt;demory&gt; but i'm beginning to work on the Euro Challenge demo
* 13:35 &lt;demory&gt; pulling the base data out of OSM as we speak
* 13:36 &lt;demory&gt; so hopefully we'll know if that's going to be feasible within a couple days
* 13:36 &lt;novalis_&gt; demory, you might want to talk to FrankP about that, since I think he has a better process for that
* 13:36 &lt;novalis_&gt; (the base layer)
* 13:36 &lt;novalis_&gt; I've been working on miscellaneous routing bugs and suboptimalities.
* 13:37 &lt;demory&gt; ok let's come back to that later
* 13:37 &lt;novalis_&gt; In particular, I've been working with the TriMet interns on issues around narratives and bike routing
* 13:37 &lt;novalis_&gt; I've also been chatting with Andrew about the dread #409
* 13:37 &lt;novalis_&gt; He has been having some git/maven/eclipse issues
* 13:37 &lt;novalis_&gt; Has anyone else had issues with eclipse and/or maven since the move to git?
* 13:38 &lt;FrankP&gt; only 1 day back from vacation since the workshop -- this week is moving current map & otp over to new production servers.  Need to get git repo of OTP in place of existing .svn stuff (e.g., cron to pull latest code, and rebuild code and graph).
* 13:38 &lt;demory&gt; honestly I haven't really been working with the code much
* 13:38 &lt;demory&gt; but i'll let you know if i run into anything
* 13:40 &lt;demory&gt; ok thanks for the updates
* 13:40 &lt;demory&gt; can we talk about the base layer for the Pacific NW demo?
* 13:40 &lt;FrankP&gt; as to building a map base layer from OSM, I'm not doing that...I still use the Portland Metro data.
* 13:40 &lt;demory&gt; my plan was to define a polygon that is a buffer of all the routes we're looking
* 13:41 &lt;demory&gt; and then use osmosis to extract from planet.osm
* 13:41 &lt;novalis_&gt; FrankP, But you're using OSM for routing, right?
* 13:42 &lt;FrankP&gt; yup.  big bounding box pull directly from their server nightly (bbox includes Clark County in WA, and down south past Salem ... way beyond our bus routes).
* 13:42 &lt;FrankP&gt; not planet.osm...directly from a rest server...I'll get the URL.
* 13:43 &lt;demory&gt; ok
* 13:43 &lt;demory&gt; yeah if I can avoid working with planet.osm that would be nice
* 13:43 &lt;FrankP&gt; http://jxapi.openstreetmap.org/xapi/api/0.6/map?bbox=-123.4,44.8,-121.5,45.8 
* 13:43 &lt;demory&gt; it's a 17GB download
* 13:43 &lt;demory&gt; ok thanks
* 13:44 &lt;novalis_&gt; Wait, I thought there were limits on the API servers?
* 13:44 &lt;FrankP&gt; yeah, that stuff is kind of a mess.  jxapi allows pretty big bboxes to be pulled down.
* 13:44 &lt;demory&gt; is there?
* 13:44 &lt;novalis_&gt; I guess jxapi is better
* 13:44 &lt;demory&gt; well, i'll try it for the OR/WA/BC area, and see what happens
* 13:45 &lt;FrankP&gt; I don't think so, as long as you're not doing this all that often.  I have the contact for the owner...
* 13:45 &lt;FrankP&gt; nightly is ok for that bbox (could probably be more often)
* 13:46 &lt;kpw&gt; one other route to explore:
* 13:46 &lt;kpw&gt; i've been downlloading the state pbm files and merging them together
* 13:46 &lt;kpw&gt; e.g. for DC metro i pulled in VA, MD and Dc
* 13:46 &lt;kpw&gt; combined and then extracted the metro area
* 13:46 &lt;demory&gt; ok. what tool do you use to merge?
* 13:46 &lt;kpw&gt; osmosis
* 13:47 &lt;kpw&gt; it will combine the pbm files and do the extraction
* 13:47 &lt;kpw&gt; (at least using bbox, not sure about buffers)
* 13:47 &lt;FrankP&gt; jxapi technical contact: Ian Dees [ian.dees@gmail.com]
* 13:48 &lt;demory&gt; i believe it does polygon based extracts too
* 13:48 &lt;demory&gt; (of course i haven't actually tried it until now)
* 13:48 &lt;FrankP&gt; jxapi upper limit of bbox size is 10 square degrees
* 13:49 &lt;demory&gt; kpw where do you download the state PBMs? does it have BC too?
* 13:49 &lt;kpw&gt; http://www.geofabrik.de/data/download.html 
* 13:49 &lt;kpw&gt; they do weekly dumps as pbm and xml
* 13:50 &lt;kpw&gt; might be other similar sources too but this has worked for my purposes
* 13:50 &lt;novalis_&gt; We really ought to have something on the wiki about this
* 13:50 &lt;demory&gt; 10 sq deg may be too small, i'll have to look into that. but it sounds like merging the state files could work too
* 13:51 &lt;demory&gt; in any case i still want to extract the buffered area at the end. i want to keep this graph as small as possible
* 13:51 &lt;novalis_&gt; Speaking of which, I think there is some other wiki cleanup that could be done -- in particular, adjusting the checkout instructions to no longer mention subversion.  Does someone want to take the lead on that?
* 13:51 &lt;demory&gt; i can do that
* 13:52 &lt;demory&gt; i've been doing some cleanup on the wiki but there is much more to do
* 13:52 &lt;demory&gt; a lot of the formatting -- spacing, etc. -- needs to be tweaked
* 13:52 &lt;FrankP&gt; and the front-page image is too big :-0
* 13:52 &lt;novalis_&gt; I actually thought of a way to make the graph a tiny bit smaller, if you end up just a bit too tight: simply replace every instance of CAR in the DefaultWayPropertySet with NONE.
* 13:53 &lt;novalis_&gt; Yeah, the spacing got a little wacky during the import
* 13:53 &lt;demory&gt; and some of the stuff is out of date (old roadmaps, etc)
* 13:54 &lt;demory&gt; i will fix the image too :)
* 13:54 &lt;kpw&gt;  i think the pdm merge/extract step could also be built into the graph builder (maybe).
* 13:54 &lt;novalis_&gt; Yeah, Trac was shrinking that image down to 400px wide, but github didn't have that feature.
* 13:55 &lt;novalis_&gt; kpw, there was a ticket on that, but we ran into some trouble getting the protocol buffers stuff mavenized.  Since then, the situation seems to have improved, so maybe it's worth reexamining that ticket
* 13:55 &lt;kpw&gt; at the very least, i'll document my steps for the dc demo to explain how to do it manually
* 13:55 &lt;kpw&gt; cool
* 13:55 &lt;novalis_&gt; I would feel very good about having that old ticket finally killed.
* 13:56 &lt;FrankP&gt; did someone say, "protocol buffers"?
* 13:56 &lt;kpw&gt; yes re OSM
* 13:56 &lt;demory&gt; i agree but i still want to do this manually w/ the PNW demo. i need practice w/ this stuff
* 13:56 &lt;kpw&gt; the PBM files are proto buffs
* 13:56 &lt;kpw&gt; yeah, it's not too tricky (at least with the bbox extract) and is worth trying out
* 13:58 &lt;demory&gt; ok well i have some things to try with that. anything else on the Euro Challege?
* 13:58 &lt;demory&gt; did people see the latest edits to the letter by Wojciech?
* 13:58 &lt;demory&gt; i think it looks good so far
* 13:59  * novalis_ looks
* 14:00 &lt;demory&gt; well we have some time on that. i'm more concerned about the demo right now
* 14:00 &lt;demory&gt; i'll keep you all posted on how that goes
* 14:00 &lt;novalis_&gt; Sure.  We should also think about figuring out how we are going to manage configurations and builds on demos.
* 14:00 -!- vdeparday [~quassel@CPE002608e5b6d1-CM001bd7ada2d2.cpe.net.cable.rogers.com] has joined #opentripplanner
* 14:01 &lt;demory&gt; yeah
* 14:01 &lt;demory&gt; i haven't really thought about how deployment would work, just trying to get something on my local machine first
* 14:02 &lt;demory&gt; what do we do for the nyc one that's online now?
* 14:02 &lt;novalis_&gt; We don't.
* 14:02 &lt;demory&gt; ah
* 14:02 &lt;novalis_&gt; At some point, Nick BS or Rob built it, and it's been untouched ever since
* 14:02 &lt;demory&gt; so it's running pretty old code then
* 14:03 &lt;novalis_&gt; Yep.
* 14:04 &lt;FrankP&gt; BTW, are we going to continue to use Trac for tickets?
* 14:04 &lt;novalis_&gt; FrankP, I was talking with Andrew about this, and I think we should probably switch to Git
* 14:05 &lt;novalis_&gt; the downside is that our ticket history is munged -- it looks like everything is by me
* 14:05 &lt;novalis_&gt; It does have, on the end of each comment a little tag: --fpurcell, or --bdferris or whatever
* 14:05 &lt;novalis_&gt; But that's hard to notice
* 14:05 &lt;FrankP&gt; you the man.
* 14:05 &lt;novalis_&gt; But the advantages are: (a) we keep our ticket numbers, and (b) we can turn off trac.
* 14:06 &lt;FrankP&gt; fair trade-off
* 14:06 &lt;novalis_&gt; OK, then I'm going to turn tickets back on in git.
* 14:06 &lt;demory&gt; so are all the tickets still on Trac? or have we started creating new ones on Github?
* 14:07 &lt;novalis_&gt; I imported the tickets -- take a look.
* 14:07 &lt;novalis_&gt; https://github.com/openplans/OpenTripPlanner/issues 
* 14:07 &lt;novalis_&gt; Actually, I created one on trac after the import, so I have to migrate that one
* 14:08 &lt;demory&gt; ok
* 14:08 &lt;demory&gt; so going forward new ones should be created on git?
* 14:09 &lt;novalis_&gt; Sure.
* 14:09 -!- andrewbyrd [~syncopate@175.246.71.86.rev.sfr.net] has joined #opentripplanner
* 14:09 &lt;FrankP&gt; git issues looks good...not a problem that you're attached to each (and thankfully git sorts in reverse...saves me 3 clicks)
* 14:10 &lt;andrewbyrd&gt; Hi everyone, sorry I'm late.
* 14:10 &lt;novalis_&gt; hi andrewbyrd
* 14:10 &lt;FrankP&gt; hey andrew
* 14:11 &lt;demory&gt; hey
* 14:11 &lt;novalis_&gt; scrollback = http://pastie.org/2285754 
* 14:11 &lt;demory&gt; we were just talking about tickets. they're now visible on GitHub if you havent seen them yet
* 14:12 &lt;andrewbyrd&gt; novalis_: thanks, I was about to ask for that
* 14:12 &lt;novalis_&gt; yeah, Andrew and I had spoken about the issue situation
* 14:12 &lt;novalis_&gt; So, now how do we turn off issues in trac?
* 14:12 &lt;novalis_&gt; Also we should remove some of the really old ones that aren't relevant to the modern world.
* 14:13 &lt;novalis_&gt; ie #8
* 14:13 &lt;demory&gt; so we're completely done with them in trac? all of the discussions, etc. have been imported?
* 14:13 &lt;novalis_&gt; Looks like it!
* 14:14 &lt;andrewbyrd&gt; I moved some of the longer tickets over to wiki pages
* 14:14 &lt;demory&gt; ok great
* 14:14 &lt;andrewbyrd&gt; there are a probably a few more that could potentially be in that format, but most of the current debates that didn't belong in tickets are in wiki pages
* 14:16 &lt;demory&gt; yeah i see a few that have 10+ comments. novalis_ now i see what you mean about you owning all of them
* 14:17 -!- kpw [46157fcc@gateway/web/freenode/ip.70.21.127.204] has quit [Ping timeout: 252 seconds]
* 14:17 &lt;andrewbyrd&gt; I was thinking the import would be more tolerable if it was not david but some generic user who created all the tickets, so it didn't give the impression of one user posting everything
* 14:18 &lt;andrewbyrd&gt; but once the issues are created, there is no means to remove them through the API
* 14:19 &lt;novalis_&gt; I can live with being a bit too loquacious
* 14:21 &lt;demory&gt; yeah i think we can work around that. going forward others will start creating their own and it will look more like a multi-person effort
* 14:21 &lt;novalis_&gt; And hopefully, we'll close some of those old tickets!
* 14:21 &lt;demory&gt; also the tickets can still be assigned to anyone regardless of who owns them right?
* 14:22 &lt;novalis_&gt; Right.
* 14:22 &lt;demory&gt; yeah i will start going through them looking for candidates for closure. (yes #8 definitely qualifies)
* 14:22 &lt;andrewbyrd&gt; yes, I think the only disadvantage is that you have to check the bottom of the comments to see who wrote them
* 14:22 &lt;novalis_&gt; Actually, FrankP, I don't see you on the OTP team on github -- can you make an account?
* 14:23 &lt;novalis_&gt; Also, there seems to be a bit of a problem with the import where some closed tickets didn't really get closed.
* 14:23 &lt;demory&gt; hmm
* 14:23 &lt;novalis_&gt; but that's fixable
* 14:23 &lt;demory&gt; i guess we should keep trac online a little bit longer
* 14:24 &lt;demory&gt; so I can cross-reference between it and github
* 14:24 &lt;novalis_&gt; Sure.
* 14:26 &lt;demory&gt; that reminds me, i've been talking to Evan about the new website. i think he's going to create a dev instance of wordpress for me to work with
* 14:26 &lt;novalis_&gt; ok, cool.
* 14:26 &lt;demory&gt; so nothing will change at otp.org right away
* 14:27 &lt;demory&gt; and even when we do launch the new site, we might be able to keep trac running in the background if needed
* 14:27 &lt;demory&gt; but it sounds like we may not have to
* 14:27 &lt;FrankP&gt; novalis_, I'm on github and 'watching' OTP...don't see a OTP team list nor how to join
* 14:28 &lt;novalis_&gt; Ok, maybe I need to add you or something
* 14:28 &lt;FrankP&gt; account is fpurcell
* 14:28 &lt;novalis_&gt; demory, yeah, the tickets are the last thing we care about trac for
* 14:28 &lt;novalis_&gt; Oh, I just hadn't added you.  Sorry about that!
* 14:29 -!- vdeparday [~quassel@CPE002608e5b6d1-CM001bd7ada2d2.cpe.net.cable.rogers.com] has quit [Remote host closed the connection]
* 14:29 &lt;novalis_&gt; I just assigned you an issue -- does that show up for you somewhere?
* 14:30 &lt;novalis_&gt; Also, what else is on the agenda for today's meeting?
* 14:31 &lt;demory&gt; i really don't have anything else
* 14:31 &lt;andrewbyrd&gt; Going back to the maven/git issues you mentioned earlier
* 14:32 &lt;novalis_&gt; Yeah...
* 14:32 &lt;andrewbyrd&gt; I have run into quite a bit of flakiness in different forms
* 14:32 &lt;novalis_&gt; In my email, I actually forgot to mention that I always run mvn test from the command line, although I run individual tests from Eclipse's JUnit runner
* 14:32 &lt;andrewbyrd&gt; I get the impression they overhauled a few things in the new Elcipse release, possibly to fix some of this, but adapting to that version is going to involve redoing some details of the POM
* 14:33 &lt;novalis_&gt; That doesn't bother me in principle -- only in practice, I am not great at Maven
* 14:33 &lt;novalis_&gt; Do you think bdferris would be able to do it?
* 14:34 &lt;andrewbyrd&gt; I've got it mostly working, the remaining problem is that when I do a build from the command line everything is fine, but nothing happens from inside eclipse
* 14:34 &lt;andrewbyrd&gt; not nothing, there is acivity on the maven console, but it is not a full build
* 14:34 &lt;novalis_&gt; When you look at that activity, does it tell you what's wrong?
* 14:35 &lt;andrewbyrd&gt; No errors.
* 14:35 &lt;andrewbyrd&gt; I believe it's simply not building the submodules
* 14:36 &lt;novalis_&gt; I had so many problems with Helios that I'm reluctant to try Indigo
* 14:37 &lt;andrewbyrd&gt; Anyway, apparently there's not much to compare with, and I suppose I need to figure this out on my own
* 14:37 &lt;novalis_&gt; But I guess it won't hurt to download it just for testing...
* 14:37 &lt;andrewbyrd&gt; The problem is it's getting in the way of me testing my changes
* 14:37 &lt;novalis_&gt; Can you test manually on Tomcat?
* 14:38 &lt;andrewbyrd&gt; But I'm not even on Indigo. I tried that once, and switched back immediately once I realized I was going to need to rewrite the poms
* 14:38 &lt;andrewbyrd&gt; So I'm on Galileo
* 14:38 &lt;novalis_&gt; Oh!
* 14:38 &lt;novalis_&gt; So the only change is the change to git?
* 14:38 &lt;andrewbyrd&gt; Using the ubuntu package that used to work find
* 14:38 &lt;andrewbyrd&gt; Using the ubuntu package that used to work findfine
* 14:38 &lt;novalis_&gt; But that doesn't make any sense -- it's the same source code...
* 14:39 &lt;novalis_&gt; Did you try creating a new workspace and importing the projects (as maven projects) into that workspace?
* 14:40 &lt;andrewbyrd&gt; I think I tried every possible combination of importing maven, git and basic projects, adding git control or maven dep management after the fact, with and without the submodules as top-level projects... usually doing the git clone on the command line but also from the git repo view...
* 14:40 &lt;novalis_&gt; Hm!
* 14:41 &lt;novalis_&gt; Ok, did you try all that with the second-to-latest SVN version to prove that it's the switch to git that's the problem?
* 14:41 &lt;andrewbyrd&gt; Anyway, I don't expect you guys to come up with a solution at this second, since you haven't been running into this. I wonder if there are remnants of my Indigo install.
* 14:41 &lt;novalis_&gt; Oh, that could be.
* 14:42 &lt;andrewbyrd&gt; Except that it was a download from the eclipse site, in its own little directory (not a package), but that doesn't mean it didn't decide to leave who knows what elsewhere...
* 14:42 &lt;andrewbyrd&gt; Still, it's doing this to me on two different machines
* 14:43 &lt;andrewbyrd&gt; You're right, clearlythe thing to do is to try again on svn and see if it works correctly
* 14:44 &lt;andrewbyrd&gt; And yes, I will just do the maven and deployment stuff on the command line for the time being
* 14:44 &lt;andrewbyrd&gt; I don't really think this is a problem directly related to git, it's a quirk somewhere that just needs to be identified and avoided.
* 14:45 &lt;novalis_&gt; Right.
* 14:45 &lt;andrewbyrd&gt; One other thing: the docs on defaultWayPropertySetSource
* 14:46 &lt;novalis_&gt; Are they not correct?
* 14:48 &lt;andrewbyrd&gt; I think they are fine, but there are xml samples on the wiki page that still include defaultAccessPermissionsSource
* 14:49 &lt;novalis_&gt; Oops!
* 14:49 &lt;novalis_&gt; Will fix
* 14:49 &lt;andrewbyrd&gt; Now that I do a search, it's a small change, I should have just fixed it instead of complaining
* 14:50 &lt;novalis_&gt; I already have the wiki checked out.
* 14:50 &lt;andrewbyrd&gt; but I just remembered noticing that
* 14:50 &lt;novalis_&gt; Looks like just one, right?
* 14:51 &lt;novalis_&gt; (and I just fixed that one)
* 14:52 &lt;novalis_&gt; I love that github wikis are in git so I can just go in with Emacs and fix stuff
* 14:52 &lt;andrewbyrd&gt; the "Permissions and bicycle safety" mentions defaultAccessPermission
* 14:52 &lt;novalis_&gt; Oh, one more thing that didn't get imported to github issues from trac: milestones
* 14:53 &lt;novalis_&gt; andrewbyrd, I don't see that.
* 14:54 &lt;andrewbyrd&gt; Would it make more sense to redo the milestones, rethinking them in our current context rather than importing them?
* 14:55 &lt;andrewbyrd&gt; novalis_: yeah, it's no longer there. looks good.
* 14:56 &lt;FrankP&gt; novalis_, issues view lists the one issue assigned to me....that said, I'm unable to fix this particular issue re right-click, so can you assign it to someone else and/or close it.
* 14:56 &lt;novalis_&gt; Unable because you don't have time, or because it's too technically difficult, or because it's a bad idea?
* 14:57 &lt;FrankP&gt; all three
* 14:58 &lt;novalis_&gt; Can you make a comment to that effect and then close it?
* 14:58 &lt;FrankP&gt; sure.
* 14:58 &lt;novalis_&gt; Thanks.
* 14:59 &lt;demory&gt; re milestones, I can take a look at that. per Andrew's suggestion, this could be a good chance to reassess that
* 14:59 &lt;andrewbyrd&gt; I should mention that the conversations copied over from tickets are at https://github.com/openplans/OpenTripPlanner/wiki/ComplexIssues 
* 14:59 &lt;novalis_&gt; Cool.
* 15:00 &lt;demory&gt; so anything else while we're all here?
* 15:00 &lt;andrewbyrd&gt; There are no links into this page yet because I wanted to clean it up a bit, but if we are now using github issues I'll link it in.
* 15:01 &lt;demory&gt; sounds good, thanks
* 15:01 &lt;novalis_&gt; I have created two milestones: TriMet demo, and Future.  Do we need more milestones than that?
* 15:02 &lt;demory&gt; that's fine for now. Trimet demo is obviously the immediate focus
* 15:02 &lt;andrewbyrd&gt; demory: I guess our plan from last week about copying tickets manually is no longer relevant, so you no longer need me to give you a list of the tickets that were wikified
* 15:02 &lt;demory&gt; right
* 15:03 &lt;novalis_&gt; We should make sure they are closed in the github tracker
* 15:03 &lt;andrewbyrd&gt; Agreed, I think that's enough milestones for now
* 15:03 &lt;andrewbyrd&gt; right, I closed them as I was going along in trac but you imported to github before that
* 15:03 &lt;demory&gt; once we have a clearer picture of future plans re analytical tools, system mapping, etc. we may want to break the future one up into mutiple
* 15:03 &lt;andrewbyrd&gt; I'll take care of closing them, I have a list
* 15:04 &lt;novalis_&gt; demory, that's reasonable.
* 15:04 &lt;demory&gt; but that will come later
* 15:05 &lt;novalis_&gt; Maybe we need one more milestone for "on fire"
* 15:05 &lt;novalis_&gt; i.e. #409
* 15:06 &lt;andrewbyrd&gt; That also sounds reasonable
* 15:06 &lt;demory&gt; do github issues have a priority/urgency field like on svn?
* 15:06 &lt;andrewbyrd&gt; for 409 itself, the code changes are very simple, but I got mired in this maven build mess
* 15:06 &lt;novalis_&gt; I don't see that...
* 15:08 &lt;demory&gt; there does seem to be a concept of issue "labels" -- so we could track especially urgent ones that way too
* 15:08 &lt;demory&gt; i.e. perhaps "on fire" should be a label not a milestone?
* 15:09 &lt;novalis_&gt; I actually think the key questions an issue tracker answers are, "what should I work on next?", and "when will this bug be addressed?"
* 15:09 &lt;andrewbyrd&gt; I see that there is now an on fire milestone :)
* 15:09 &lt;novalis_&gt; So having the order of work be "on fire", "trimet demo", "future" makes a lot of sense to me
* 15:10 &lt;novalis_&gt; For labels, we should probably restore the old "which component is this in" labels
* 15:10 &lt;andrewbyrd&gt; to me labels are more for specifying which components are concerned, so people can spot things they understand best
* 15:10 &lt;demory&gt; ok that sounds reasonable
* 15:10 &lt;FrankP&gt; trimet beta (instead of demo
* 15:10 &lt;novalis_&gt; Fixed
* 15:13 &lt;andrewbyrd&gt; So, just to confirm: we are doing everything on github now. trac is purely for reference?
* 15:13 &lt;demory&gt; that is my understanding, yes
* 15:13 &lt;novalis_&gt; Yep.
* 15:13 &lt;demory&gt; also i can work on assigning labels to components as i go though the tickets looking for ones to close
* 15:15 &lt;novalis_&gt; Cool!
* 15:15 &lt;FrankP&gt; One last one, demory.  Anyone hear from Google about GTRTFS?  (Bibi said a few weeks back we're waiting on Google to make their spec public)  My #1 ticket is https://github.com/openplans/OpenTripPlanner/issues/412, and I hope we can get that into the TriMet beta. 
* 15:17 &lt;novalis_&gt; demory, I can't remember if you are familiar with the issue -- if not, I can fill you in.
* 15:17 &lt;demory&gt; I have not heard anything from Google. But I'll look into to it
* 15:18 &lt;demory&gt; i remember it being discussed at the conference but haven't heard anything since
* 15:18 &lt;novalis_&gt; Thanks.
* 15:18 &lt;demory&gt; let me check  w/ Kevin, perhaps he has more recent info
* 15:19 &lt;demory&gt; but i have assigned the ticket to the Trimet beta
* 15:21 &lt;demory&gt; ok, i say we call the official check-in over. i will post transcript to wiki
* 15:21 &lt;novalis_&gt; Cool.
* 15:22 &lt;andrewbyrd&gt; ok thanks
* 15:22 &lt;demory&gt; i should be on irc for a while longer though
* 15:22 &lt;demory&gt; thanks everyone!