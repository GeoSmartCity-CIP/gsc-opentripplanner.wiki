  * &lt;grant_h&gt; Should we get the check-in started?
  * &lt;novalis_dt&gt; Sure
  * &lt;novalis_dt&gt; Sorry for the delay; I got a bit distracted
  * &lt;novalis_dt&gt; I merged RAPTOR into master
  * &lt;novalis_dt&gt; Also been working a bit on the nginx plugin for OTP
dispatching
  * &lt;novalis_dt&gt; And I decided to try out a GPGPU technique, but then it
turned out that (a) the software was rather crappy and (b) it depended
on a proprietary compiler
  * &lt;novalis_dt&gt; Anyone else? mattwigway ? abyrd ?
  * &lt;mattwigway&gt; I've been working mostly on OTP North America deployment
management.
  * &lt;mattwigway&gt; And I've also had several discussions with novalis_dt about
speeding RAPTOR; I may try an approach I proposed this morning that
turned out to be similar to something novalis_dt tried a while ago.
  * &lt;abyrd&gt; I've been sick the last few days so moving a bit slow. Since
novalis_dt merged raptor I am reviewing a merge of my stoptime update
changes and it looks painless.
  * &lt;novalis_dt&gt; abyrd, will that merge also offer the easy ability to get
next/previous trips?
  * &lt;abyrd&gt; I would like to do a full speed comparison of several branches
on rackspace open stack servers in the next couple of days
  * &lt;mattwigway&gt; is that just routing speed comparison, or also itinerary
comparison?
  * &lt;abyrd&gt; novalis_dt, it's not in that branch right now but should be
working when I merge to master
  * &lt;novalis_dt&gt; Speaking of itinerary comparison, grant_h, when will FrankP
be back?
  * &lt;novalis_dt&gt; Or or is he back now but not in this meeting?
  * &lt;abyrd&gt; mattwigway, there is no automated itinerary comparison, but all
the results will be in  a database
  * &lt;grant_h&gt; he's back
  * &lt;grant_h&gt; I'll shoot him an email
  * &lt;abyrd&gt; so that will allow setting up some queries for results
comparison
  * &lt;novalis_dt&gt; OK, I'll email him about setting up a RAPTOR instance for
testing
  * &lt;mele&gt; yeah he had some things he wanted to talk about in the chat today
too
  * &lt;grant_h&gt; I think specifically he was wondering when the fixes for
issues 799 and 803 would be cherry picked into the stable branch as we'd
like to resolve those issues on theTriMet instance asap
  * &lt;novalis_dt&gt; At this point, we should stop cherry-picking and cut a new
stable
  * &lt;novalis_dt&gt; Any reason we can't do that now?
  * &lt;novalis_dt&gt; Note that a new stable does not require one to use RAPTOR;
it's still optional.
  * &lt;mattwigway&gt; I don't think we've really tested the edge unwrapping too
much.
  * &lt;mattwigway&gt; See ticket #807
  * &lt;novalis_dt&gt; Well, maybe I'll ask Frank to set up two test instances on
master as it is now (one with RAPTOR and one without)?
  * &lt;novalis_dt&gt; Don't know if he's willing to do that, but we can ask
  * &lt;mattwigway&gt; I'm fairly confident it's fine, but there may be little
things that are different.
  * &lt;mattwigway&gt; Although the code should be more manageable now;
board/alight are definitely symmetrical (since it's the same code paths)
  * &lt;abyrd&gt; novalis_dt, we can just merge master back to stable, right? I
can cut a release from there if we really want to tag it.
  * &lt;novalis_dt&gt; We can do that
  * &lt;novalis_dt&gt; Do we want to declare this under-tested thing stable?
  * &lt;abyrd&gt; maybe not
  * &lt;abyrd&gt; if frank wants to update right away why don't we just
cherry-pick the fixes he's interested in into master
  * &lt;abyrd&gt; then get rid of stable after thoroughly testing master
  * &lt;abyrd&gt; we can do that now with novalis_dt mattwigway and my changes all
in place
  * &lt;novalis_dt&gt; IIRC, one of those fixes relies on a lot of Matt's
refactoring
  * &lt;mattwigway&gt; I think all the fixes he's interested in are already in
master, abyrd
  * &lt;abyrd&gt; yes, I think they are all in master but he's running stable
  * &lt;abyrd&gt; if i understand correctly
  * &lt;mattwigway&gt; Oh, so you meant "cherry pick the fixes into _stable_"
  * &lt;abyrd&gt; yes, my mistake
  * &lt;mattwigway&gt; np
  * &lt;mattwigway&gt; yeah, the #803 fix relies on my changes a bit and would be
a bit of a messy merge.
  * &lt;mele&gt; maybe at least the other one then?
  * &lt;mele&gt; or just the other one?
* FrankP (1815504e@gateway/web/freenode/ip.24.21.80.78) has joined
#opentripplanner
  * &lt;mele&gt; we've got big service changes this weekend and trip planner
traffic will be high
  * &lt;mele&gt; speak of the devil :)
  * &lt;mattwigway&gt; But I think the only real problems would be replacing
state.getBackMode() with state.getBackEdgeNarrative().getMode() in
PlanGenerator.java
  * &lt;FrankP&gt; I prefer satan
  * &lt;mattwigway&gt; #799 should be easy.
  * &lt;novalis_dt&gt; Ah, Frank, I was just about to write
  * &lt;novalis_dt&gt; I just merged RAPTOR to master
  * &lt;novalis_dt&gt; It would be great if you could set up an instance using it
so that mele can let me know which routes are bad and I can improve the
code
  * &lt;FrankP&gt; I can do that.  Not in the stable version, but in head correct?
  * &lt;novalis_dt&gt; Right
  * &lt;novalis_dt&gt; Basically, all you need to do is replace your pathService
in application-context.xml with
  * &lt;novalis_dt&gt;    * &lt;bean id="pathService"
class="org.opentripplanner.routing.impl.raptor.Raptor"/&gt; and add
org.opentripplanner.graph_builder.impl.raptor.RaptorDataBuilder and
(optionally)
org.opentripplanner.graph_builder.impl.transit_local_streets.TransitLocalStreetComputer  to your graph-builder.xml at the end of your list of builders
  * &lt;FrankP&gt; Okay, I'll get something done at the latest next week (like
mele said, big service chane this week, and I'm trying to get a
tilecache seeded, which has been giving me some problesm
  * &lt;mattwigway&gt; actually, abyrd novalis_dt, pulling
55f0399b6cf96a7d3966c17c4dfe4f440aa6eb41 into stable and replacing
state.getBackMode() with state.getBackEdgeNarrative().getMode() should
be sufficient for 803.
* atogle (~textual@173.12.37.37) has joined #opentripplanner
  * &lt;novalis_dt&gt; mattwigway, OK, can you do that?
  * &lt;abyrd&gt; mattwigway, so does that cover both bugfixes that frank needed?
  * &lt;FrankP&gt; Sounds good...I'll get it done novalis_dt.
  * &lt;mattwigway&gt; no, for 799 you'll need
90590618fa511ff8cee9983995b8823db3bd3aec
  * &lt;mattwigway&gt; I can pull them both and see what happens, but I'm in the
middle of some deployment stuff now.
  * &lt;abyrd&gt; i mean, with the small modification you just mentioned we can
cleanly cherry-pick both into stable
  * &lt;novalis_dt&gt; FrankP, awesome!
  * &lt;mattwigway&gt; abyrd, I think so.
  * &lt;abyrd&gt; cool
  * &lt;mattwigway&gt; if someone else wants to pull that's fine too if you want
it done ASAP.
  * &lt;novalis_dt&gt; OK, I'll do it then
  * &lt;mattwigway&gt; let me know if anything isn't as I described.
  * &lt;abyrd&gt; mattwigway, it looks like you and I both have some dead branches
lying around the repo
  * &lt;mattwigway&gt; Incidentally, with 805 I had trouble reproducing that exact
plan (because of differing weights &c.); you'll see the OSM file I
attached to the issue which is a test case.
  * &lt;mattwigway&gt; abyrd, yep.
  * &lt;abyrd&gt; should we clean these out or leave them in for historical
reasons?
  * &lt;mattwigway&gt; I'm always afraid to use git branch -d for fear I'll break
something...
  * &lt;mattwigway&gt; I think I have old branches going back to Jan - or that
might be in my clone.
  * &lt;mattwigway&gt; *my fork
  * &lt;abyrd&gt; mine are generally merged back to master with no dangling
commits on top, so I'll just remove them as clutter
  * &lt;abyrd&gt; I believe to actually make anything disappear from the shared
repo, you have to use the bizarre colon syntax
  * &lt;mattwigway&gt; I'll let you - feel free to delete anything of mine with no
dangling commits.
  * &lt;abyrd&gt; so you don't risk too much by deleting branches. you're just
deleting names from your local repo and the commit blobs are still
floating around
  * &lt;mattwigway&gt; right, but figuring out what is what could be a pain.
  * &lt;mattwigway&gt; My last few branches have not been merged to master, but
rebased on master and then master has been fast-forwarded.
  * &lt;mattwigway&gt; Does that make things any different?
  * &lt;abyrd&gt; ok, you can even leave them around if you like. just thinking it
looks like time for a bit of cleanup.
  * &lt;abyrd&gt; mattwigway, it means that those branches still exist separately.
I'm kind of wary of touching them because it's not obvious if you've got
extra commits in there.
  * &lt;abyrd&gt; but if you tell me they're 100% rebased onto master, I can clear
them out
  * &lt;mattwigway&gt; I think they are but am not positive.
  * &lt;mattwigway&gt; I guess the thing to check is whether the last commit in
git log on each branch is in master.
  * &lt;novalis_dt&gt; mattwigway, actually, maybe you better do the merge on #803
-- that commit seems to add calls to setBackMode() but doesn't actually
add the method itself.
  * &lt;abyrd&gt; it would be nice if there was a way to rebase onto master and
have that show up in the history
  * &lt;novalis_dt&gt; I'll push my merge of #799
  * &lt;abyrd&gt; though I guess that would involve rewriting history about where
the branches diverged
  * &lt;mattwigway&gt; right, novalis_dt, setBackMode requires the whole edge
unwrap.
  * &lt;novalis_dt&gt; So I can't just cherry-pick that patch
  * &lt;mattwigway&gt; but replacing setBackMode with
getBackEdgeNarrative().getMode() should work.
  * &lt;novalis_dt&gt; wait, how does a getter replace a setter?
  * &lt;mattwigway&gt; *getBackMode
  * &lt;mattwigway&gt; should have said:
  * &lt;mattwigway&gt; but replacing getBackMode with
getBackEdgeNarrative().getMode() should work.
  * &lt;novalis_dt&gt; So, remove setBackMode()
  * &lt;mattwigway&gt; setBackMode shouldn't be in that commit, is it?
  * &lt;novalis_dt&gt; It is.
  * &lt;novalis_dt&gt;  Oh, hm
  * &lt;novalis_dt&gt; Actually, it looks like it was already there, it just gets
changed
  * &lt;novalis_dt&gt; I think it will be more efficient for you to do this merge,
since you wrote the original commits
  * &lt;mattwigway&gt; OK, I'll tackle it in a bit.
  * &lt;novalis_dt&gt; Thanks
  * &lt;mattwigway&gt; Oh, I see what I did.
  * &lt;mattwigway&gt; Should be an easy fix.
  * &lt;novalis_dt&gt; OK, I guess that's probably it for the meeting?
  * &lt;mele&gt; looks like it :)