  * &lt;demory&gt; ok, why don't we get started
  * &lt;demory&gt; i think this is everyone
  * &lt;novalis_dt&gt; Status: I got the preliminary version of reach checked in, then checked myself out and started doing some of the other (non-OTP or non-TriMet) work I had been neglecting.  I'm still trying to prove that my approach to reach will generalize to triangle routing, but I have a path forward on that when I get some free time.
  * &lt;demory&gt; Great, thanks.
  * &lt;demory&gt; I really don't have anything to report myself since Fri -- i've been in DC at Railvolution.
  * &lt;demory&gt; Trimet folks, how have things gone since the launch?
  * &lt;mele&gt; lots of positive feedback
  * &lt;mele&gt; some specific things they're looking for, mostly ui
  * &lt;demory&gt; ok
  * &lt;mele&gt; we were talking to frank and dt about maybe a bike speed slider under custom
  * &lt;mele&gt; or some other way users can change the time estimates for biking
  * &lt;demory&gt; good idea. so are the requests like this being ticketed?
  * &lt;demory&gt; i can do that if you forward me the info
  * &lt;Grant__&gt; Also the two most common request from users so far have been printable directions (which I know Frank is working on) and the ability to modify routes by dragging and dropping
  * &lt;mele&gt; we're keeping track but haven't ticketed any yet
  * &lt;andrewbyrd&gt; my update: 1) checked in a proof-of-concept multi-objective routing service that correctly handles walk/transfer limits; 2) basic implementation of mode-specific turn restrictions based on OSM relations 3) caught the graphvertex refactor up to the main branch and did some more refactoring 4) trying out different ways to use a secondary search back from the target as a remaining weight heuristic
  * * kpw has quit (Ping timeout: 265 seconds)
  * &lt;novalis_dt&gt; Well, drag-and-drop is not happening any time soon, unfortunately.
  * &lt;demory&gt; novalis_dt, what is the issue w/ drag and drop?
  * &lt;novalis_dt&gt; demory, It's too compute-intensive
  * &lt;novalis_dt&gt; On the back-end.
  * &lt;novalis_dt&gt; andrewbyrd, is the multi-objective search slower?  faster?
  * &lt;andrewbyrd&gt; novalis_dt: about the same (half-second ish), but the results are different
  * &lt;novalis_dt&gt; Given that it is actually correct, unlike our current approach, should we make it the default?
  * &lt;andrewbyrd&gt; the really slow thrash trips, like biking from wilsonville to sand, are noticeably better
  * &lt;andrewbyrd&gt; I'm pretty happy with it but as I'm still hacking on it, maybe we make it the default once I get this faster heuristic in place?
  * &lt;novalis_dt&gt; The faster heuristic being the lower bound graph?
  * &lt;novalis_dt&gt; er,
  * &lt;novalis_dt&gt; the bidirectional
  * &lt;andrewbyrd&gt; It allows for soft walk limits too, which will improve results
  * &lt;andrewbyrd&gt; yes, the bidirectional, but using a decimated graph with less edges
  * &lt;novalis_dt&gt; I'm actually a bit confused by that -- maybe after we hear from everyone else, you can explain it to me?
  * &lt;andrewbyrd&gt; novalis_dt: sure. i did send you a short response to your email just a few minutes ago
  * &lt;demory&gt; back to drag-and-drop for a sec: i see the issue when recalculating the route continuously as the marker is being dragged. But wouldn't it still be helpful to have draggable endpoints where the trip is only recalculated after the drag is completed?
  * &lt;novalis_dt&gt; andrewbyrd, I read that, but I'm still confused; the reason there are multiple vretices at a given location is because of turn restrictions and penalties.
  * &lt;novalis_dt&gt; Grant__, does demory's suggestion sound like what people are looking for?
  * &lt;Grant__&gt; Not really
  * &lt;mele&gt; it might help but i think what they really want is to drag the middle
  * &lt;mele&gt; to get off one path and onto another that they know they like
  * * kpw (d1b7fcfa@gateway/web/freenode/ip.209.183.252.250) has joined #opentripplanner
  * &lt;novalis_dt&gt; Yeah, that is deeply not happening right now.  Maybe, for bike-only trips, we would eventually do it
  * &lt;Grant__&gt; They want to be able to grab points in the middle of a route so they can avoid particular areas
  * &lt;andrewbyrd&gt; novalis_dt: yes, not sure how effective it's going to be yet. just as the heuristic works pretty well now even without accounting for transit schedules and waits, I think leaving out the turn penalties (which always increase weight) will not change much.
  * &lt;andrewbyrd&gt; we can discuss later, I'm always interested in feedback too
  * &lt;novalis_dt&gt; Oh, yeah, for a heuristic, you're right, of course.
  * &lt;mele&gt; what about multi-destination routing for bike trips? we've had a request for that as well and it might get the dragging moving in the right direction
  * &lt;novalis_dt&gt; That is supported in the API, actually.
  * &lt;novalis_dt&gt; But it's supported in a funny way -- it does TSP rather than always doing A-B-C-D
  * &lt;mele&gt; oh, interesting
  * &lt;novalis_dt&gt; So if your locations are hillsboro, downtown, beaverton, gresham, it will do beaverton before downtown.
  * &lt;andrewbyrd&gt; I think the drag-and-drop might be doable in realtime if we have a super-high-quality remaining weight heuristic that is retained for the duration of the user's session.
  * * demory has quit (Ping timeout: 265 seconds)
  * &lt;mele&gt; people generally know what order they want to visit places, though. maybe they need to go to downtown before heading back to beaverton
  * &lt;novalis_dt&gt; Yes, that's true.
  * &lt;novalis_dt&gt; And that would actually be an easier thing to support than what we currently have
  * &lt;andrewbyrd&gt; I notice as the quality of the heuristic improves (more up-front calculation time) the time devoted to the actual forward searches tends toward zero. as it should.
  * &lt;novalis_dt&gt; So if you ticket that, I'll go ahead and add it on the back end.  Does that sound fair?
  * &lt;novalis_dt&gt; andrewbyrd, sure, that makes sense.
  * &lt;mele&gt; yep
  * &lt;novalis_dt&gt; Demory, can you tell us about railvolution and any discussions there about OTP for analytics?  
  * * deomry (d1b7fcfa@gateway/web/freenode/ip.209.183.252.250) has joined #opentripplanner
  * &lt;mele&gt; anyway we just wanted to make sure you guys were still thinking hard about dragging, since lots of people really want it
  * &lt;deomry&gt; sorry, my connection was dropped
  * &lt;deomry&gt; i would like to ticket these requests, even if they're still a ways off
  * &lt;novalis_dt&gt; deomry, yeah, we have some of them ticketed
  * &lt;mele&gt; can do
  * &lt;novalis_dt&gt; Demory, can you tell us about railvolution and any discussions there about OTP for analytics?  
  * &lt;deomry&gt; sure
  * &lt;novalis_dt&gt; I don't know if this an area TriMet is interested in, but it might be cool to demo on the Orange Line.
  * * Grant___ (d819d3e9@gateway/web/freenode/ip.216.25.211.233) has joined #opentripplanner
  * * mele_ (d819d2ea@gateway/web/freenode/ip.216.25.210.234) has joined #opentripplanner
  * * kpw_ (d1b7fcfa@gateway/web/freenode/ip.209.183.252.250) has joined #opentripplanner
  * &lt;kpw_&gt; sorry-david e and i are having network issues and keep getting disconnected
  * * FrankX (1815504e@gateway/web/freenode/ip.24.21.80.78) has joined #opentripplanner
  * &lt;mele_&gt; yeah i just got dropped as well
  * &lt;novalis_dt&gt; Looks like all of the web users are having an issue.
  * &lt;kpw_&gt; ah ok so it's an irc problem..boo
  * &lt;novalis_dt&gt; I guess that means you guys are still out of the office.
  * &lt;kpw_&gt; david e and are both in dc
  * * FrankP has quit (Ping timeout: 265 seconds)
  * * kpw has quit (Ping timeout: 265 seconds)
  * * Grant__ has quit (Ping timeout: 265 seconds)
  * &lt;novalis_dt&gt; kpw, cool.  I hope you're showing off TriMet's new planner :)
  * * demory (d03657e8@gateway/web/freenode/ip.208.54.87.232) has joined #opentripplanner
  * &lt;demory&gt; sorry folks
  * &lt;demory&gt; we're having some connection issues
  * &lt;kpw_&gt; we have been--david's been demoing it, and talking about future possibilities with analytics
  * &lt;novalis_dt&gt; np.  We didn't actually hear anything you said, if anything.
  * * mele has quit (Ping timeout: 265 seconds)
  * &lt;novalis_dt&gt; Cool.
  * &lt;kpw_&gt; meeting with the National League of Cities this afternoon
  * * deomry has quit (Ping timeout: 265 seconds)
  * &lt;mele_&gt; orange line stuff sounds fun to me, not sure whether planning will actually use it though
  * &lt;novalis_dt&gt; mele_, yeah, I think they're already pretty far into the construction on that one
  * &lt;FrankX&gt; Can't really do orange line...no schedule yet
  * &lt;novalis_dt&gt; FrankX, well, if you know headways, you could fake something up.
  * &lt;demory&gt; yeah, we've gotten some interesting feedback from these meetings. A clear interest in the safety aspect from NARC, we'll need to think about how that fits into analytics.
  * &lt;demory&gt; what is the orange line?
  * &lt;novalis_dt&gt; demory, TriMet's new light rail line
  * &lt;demory&gt; is this a proposed expansion?
  * &lt;demory&gt; ok
  * &lt;novalis_dt&gt; It's under construction now -- not just proposed
  * &lt;mele_&gt; i guess the idea is it could be used to help figure out schedules
  * &lt;mele_&gt; ? or is it more just for where to put it
  * &lt;novalis_dt&gt; Should be finished before the 2nd Avenue Line here in NYC.
  * &lt;novalis_dt&gt; mele_, well, we hope to build tools to answer all sorts of questions like that
  * &lt;novalis_dt&gt; And we think OTP could make a pretty good base for that.
  * &lt;demory&gt; yeah whenever we talk about using OTP to help evaluate proposed system expansions it gets a positive response
  * &lt;demory&gt; we're in discussions about doing that kind of analysis here in DC for the purple line, a new LRT line proposed in Md
  * &lt;demory&gt; test
  * &lt;novalis_dt&gt; That's maybe more practical, since it seems a bit earlier in the planning stage.  Still, TriMet has such awesome people and technology that it's always worth trying to find new ways to collaborate.
  * * PJ__ (d819d1da@gateway/web/freenode/ip.216.25.209.218) has joined #opentripplanner
  * &lt;mele_&gt; there's always new stuff TM is working on planning
  * &lt;novalis_dt&gt; Yeah.
  * &lt;demory&gt; what kind of analysis would you want to do w/ the orange line?
  * &lt;novalis_dt&gt; I just think it would be cool to do a couple of charts of reduced travel times from some of the areas that are served
  * &lt;demory&gt; ok
  * &lt;demory&gt; if we could put together a hypothetical schedule that should be doable
  * &lt;novalis_dt&gt; Using frequencies.txt I think makes that a lot easier.
  * &lt;mele_&gt; we could probably just approximate to mimic the other schedules
  * &lt;novalis_dt&gt; Yeah.
  * &lt;mele_&gt; all of the max lines here are pretty similar, i think
  * &lt;demory&gt; are the alignment + station locations all set?
  * &lt;mele_&gt; yep
  * &lt;novalis_dt&gt; Oh, someone should update Wikipedia!
  * &lt;PJ__&gt; ha
  * &lt;mele_&gt; well they're not absolutely positively set but yeah they're set
  * * mele_ has quit (Quit: Page closed)
  * &lt;novalis_dt&gt; That makes things easier, yeah.
  * &lt;demory&gt; good enough for our purposes
  * * mele (d819d2ea@gateway/web/freenode/ip.216.25.210.234) has joined #opentripplanner
  * &lt;FrankX&gt; Being the debbie downer one more time, it might be a fun project, but not a lot of reality.  with the new max, existing bus routes will go away.  what all that is, is anyone's guess
  * &lt;novalis_dt&gt; Oh, that's true.
  * &lt;mele&gt; it's true, bus routes will definitely change
  * &lt;mele&gt; anyway http://trimet.org/pm/ has lots of alignment/station info
  * &lt;andrewbyrd&gt; metro has some pretty sophisticated land use / transport models that are certainly taken into account when planning transit lines. in the long term we would need to get OTP serving as the route assignment phase in that kind of model.
  * &lt;mele&gt; we were talking to one of the metro modelers at the preview actually and he sounded excited about making some comparisons between them
  * &lt;novalis_dt&gt; Cool!
  * &lt;demory&gt; yeah, the role for OTP as a supplement to traditional transport models has come up in several of our meetings here. there's definitely an opportunity there
  * &lt;novalis_dt&gt; OK, so is there anything else we need to chat about?  Or are we good to go, with the action items that mele will ticket the feature requests and I will write code to do multiple ordered destinations.  Andrew will continue with optimization, and demory will work on the bike speed slider (the parameter is called walkSpeed, fyi).
  * &lt;mele&gt; i think we're good. turn restriction mode exceptions are working great and we'll write up tickets for the new stuff
  * &lt;andrewbyrd&gt; and if the new heuristic works nicely, i'll try to get it to cache its results to facilitate drag-and-drop rerouting
  * &lt;novalis_dt&gt; andrewbyrd, that would be fantastic.
  * * demory_ (d1b7fcfa@gateway/web/freenode/ip.209.183.252.250) has joined #opentripplanner
  * * demory has quit (Ping timeout: 265 seconds)
  * &lt;novalis_dt&gt; Cool.  Talk to you all later, then (although you are of course free to hang out here if you like).
