
* &lt;abyrd&gt; Hey everyone,  should we get started with the weekly check-in?
* &lt;novalis_dt&gt; Sure!
* &lt;kpw&gt; let's do a quick go-round:
* &lt;kpw&gt; demory is on vacation
* &lt;kpw&gt; mattwigway (matt conway)
* &lt;mattwigway&gt; hi
* &lt;kpw&gt; joined us this week as an intern
* &lt;kpw&gt; demory and mattwigway have been working together this week to map out gtfs coverage for north america
* &lt;novalis_dt&gt; I've checked in some new APIs for first/last trip of the day, as well as some tests for most or all of our APIs.  This uncovered some bugs, which I fixed.  I've also made default routing parameters configurable via XML, so that things like a default maxTransfers can be set without messing with the front-end.
* &lt;mele&gt; about time :)
* &lt;kpw&gt; novalis_dt, responding to your email on about this now
* &lt;novalis_dt&gt; kpw, awesome
* &lt;kpw&gt; can you and abyrd sync up about the transfer time question?
* &lt;novalis_dt&gt; kpw, sure, but really it's a question for TriMet
* &lt;kpw&gt; ah, yes, but you had a question about symetry in arrvial departure slack times
* &lt;kpw&gt; anyway, email inbond
* &lt;novalis_dt&gt; Cool.
* &lt;kpw&gt; what else?
* &lt;abyrd&gt; I just patched up MOA*, and am building a NYC graph so I can generate some random trips and take a look at where we're getting poor performance.
* &lt;abyrd&gt; Then I'm going to take a look at the distribution of route/hop speeds and spacing to see if we can see some kind of natural hierarchy. 
* &lt;mele&gt; FYI I heard a NYC OSM group is starting to get together to get the data in better shape there
* &lt;mele&gt; http://www.meetup.com/osm-nyc
* &lt;novalis_dt&gt; The issue, for the record, is that TriMet wants people to arrive 5 minutes early for their transit; this implies that the transfer time should be ten minutes (since if one bus can be five minutes early then another can be five minutes late).  That seems extremely long.  If we treat initial boarding and transfer differently, we're going to run into weird problems when reverse-optimizing paths.
* * FrankP_ (1815504e@gateway/web/freenode/ip.24.21.80.78) has joined #opentripplanner
* &lt;mele&gt; If I remember correctly from our discussion about that here, I think we just wanted 5 minutes for all cases, right FrankP_ ?
* &lt;abyrd&gt; there are work-arounds if we want initial and final slack time to be equal to transfer slack
* &lt;novalis_dt&gt; Well, actually, I wanted to offer another option
* &lt;abyrd&gt; it was one of the options we considered at the time that decision was originally made
* &lt;novalis_dt&gt; Which was to have min_transfer_time in transfers.txt override the default
* &lt;novalis_dt&gt; That is, act as a ceiling rather than a floor
* &lt;novalis_dt&gt; Or, not a ceiling, but an alternate floor
* &lt;novalis_dt&gt; abyrd, but remind me how initial/final=transfer would work?
* &lt;abyrd&gt; we'd have to add a dummy edge to the end of the path before reversing
* * kpw is now known as kpw_brb
* &lt;FrankP_&gt; mele, yes, 5 minutes at beginning of the leg.   novalis_dt, only concern with mucking with transfers.txt is how google would handle that.
* &lt;novalis_dt&gt; Well, that's unpleasant, but I guess possible
* &lt;abyrd&gt; since we know when we're at the first boarding, but not when we're at the last alighting
* &lt;novalis_dt&gt; FrankP, ok, fair enough
* &lt;abyrd&gt; yeah, it's just kind of ugly, but I believe we rejected that option on those grounds only, and the reasoning that it made more sense for transfer slack to equal 2x initial boarding slack
* &lt;novalis_dt&gt; FrankP, so is 5 minutes also OK for transfer slack?
* &lt;FrankP_&gt; I think it's a good value...I'll double check with Jeff as to what we currently do.  Would be best to have two parameters to control board and transfer, I think...
* &lt;FrankP_&gt; (Controlled via graph-builder.xml and/or context.xml
* &lt;novalis_dt&gt; FrankP, all planning parameters are now controllable via application-context.xml
* &lt;mattwigway&gt; abyrd, if you're doing an arrive-by search, do you still know the first boarding?
* &lt;novalis_dt&gt; That's the problem with having two parameters
* &lt;novalis_dt&gt; That is, during the search, we don't know whether something is a final alighting or an intermediate alighting
* &lt;abyrd&gt; mattwigway, no, you don't
* &lt;abyrd&gt; but I suppose we could just postprocess the itineraries to add in slack according to some rules
* &lt;novalis_dt&gt; abyrd, yes, that would be possible.  Let me just do that.
* * novalis_dt tickets
* &lt;novalis_dt&gt; FrankP, do you also want the 5 minutes on alight?
* &lt;novalis_dt&gt; There are two scenarios for this
* &lt;novalis_dt&gt; First: Someone plans a trip to depart at 5:00.  We make a plan, telling them to get to the bus stop at 5:30 for a 5:35 bus.  Their bus arrives at 6:30, but (and here's the parameter question) we tell them it arrives at 6:35 (or whatever that parameter says).
* &lt;novalis_dt&gt; Second: someone wants to arrive at their destination at 6:30.  We have to tell them a bus earlier than the 5:35 bus (which arrives at 6:30 exactly), to give them the 5 minutes of slack on the back end
* &lt;FrankP_&gt; In both cases, I'm not sure why you'd buffer the arrival with slack time.
* &lt;novalis_dt&gt; Because we want to give people plans that are safe.
* &lt;FrankP_&gt; The slack time is only used to get the customer to a bus early before it departs.  Not sure why ever apply it to an arrival that's not a transfer
* &lt;abyrd&gt; because to the user, the final vehicle arrival time serves the same purpose (on an arrive-by search) as the first vehicle departure time (for a depart-after search)
* &lt;abyrd&gt; it most directly influences the reliability of the itinerary for their stated goal
* &lt;abyrd&gt; but if you seriously don't want slack in both directions, this becomes less difficult
* &lt;FrankP_&gt; I'm just not sure why there'd ever be slack at the end of a trip...the two scenarios Dave painted...you want to tell the customer to get to the stop at 5:30 for the 5:35 departure.
* &lt;novalis_dt&gt; I would want slack because TriMet buses are allowed to be N minutes late.
* &lt;FrankP_&gt; I don't know about that.  The bus is late, then it's late at the arrival.  The 5 minute slack is more to get the customer on the bus...the times we show are often interpolated, and the bus operator is only measured at getting to a timepoint at a certain point.  The  driver can floor it between interpolated stops, blowing by those times, and still be ''on time"
* &lt;novalis_dt&gt; That is, I want to give people a route that is "guaranteed" (according to TriMet's allowable lateness) to get to their destination by time T, rather than one which is merely scheduled to arrive then
* &lt;novalis_dt&gt; Wait, you're saying that TriMet doesn't have allowable lateness?
* &lt;mele&gt; things are often later than that around here, novalis_dt --- i think i'd rather have OTP tell me when the bus is scheduled and not exclude it from a possible plan-- letting me decide whether that's early enough for me
* &lt;FrankP_&gt; No...when you arrive at a timepoint late, your late (as an operator).
* &lt;FrankP_&gt; The 5 minute rule is a marketing thing, so people don't get passed up.
* &lt;FrankP_&gt; The stops in between timepoints are not guarenteed times from a TriMet operational standpoint.
* &lt;novalis_dt&gt; And are non-timepoints ever used for transfers?
* &lt;novalis_dt&gt; Incidentally, we could hteoretically support a timepoint/non-timepoint distinction if the GTFS did not contain interpolated times
* &lt;novalis_dt&gt; We don't know, tho
* &lt;novalis_dt&gt; er, we don't now
* &lt;novalis_dt&gt; But anyway, if we're going to postprocess itineraries, then I think we can just apply transfer slack at transfers (that is, on 2nd and subsequent boardings), and then postprocess to apply configurable arrival/departure slack.
* &lt;FrankP_&gt; Good question...I'm sure there are some preferred transfers that are not timepoints.  (I'll double check).  That said, the 5 minute slack at transfers serves the same intended purpose.
* * grant_h (43a8cde1@gateway/web/freenode/ip.67.168.205.225) has joined #opentripplanner
* &lt;FrankP_&gt; BTW, there are some timepoints that are not stops, and in one case, the bus didn't stop at that timepoint.
* &lt;abyrd&gt; so this is all less about accounting for actual variability in schedules, and more about influencing customers to leave a little early, so it is asymmetric? it applies specifically to the forward direction.
* &lt;FrankP_&gt; Timepoints are spread out at (a desirable) 10 minute interval to control the pace of the vehicle.
* &lt;novalis_dt&gt; abyrd, well, it applies to both search directions -- just it only applies to first (temporal) boardings
* &lt;FrankP_&gt; abyrd, yes...
* &lt;abyrd&gt; right... meaning the forward direction from the user's perception, where time runs forward
* &lt;novalis_dt&gt; Right.
* &lt;abyrd&gt; novalis_dt, while postprocessing is a decent option, it will mean rewriting a bunch of time fields etc. does it solve a problem that can't be solved by inserting slack as we do now?
* &lt;abyrd&gt; it seems that with the requirement that transfer slack &gt;= board slack + alight slack all works fine
* &lt;novalis_dt&gt; Right, I guess transfer slack can be larger just not smaler
* &lt;novalis_dt&gt; Except
* &lt;abyrd&gt; it couldn't be smaller, but I can't think of any reason it should be
* &lt;novalis_dt&gt; OK, right, that should work
* &lt;abyrd&gt; and of course the alight slack would have to be the same amount of time, no matter which direction the alight edge was being traversed
* * gboudreau (~gboudreau@mail2.danslereseau.com) has left #opentripplanner ("Textual IRC Client: http://www.textualapp.com/")
* &lt;novalis_dt&gt; Yes.  And then transfers would make up the distance
* &lt;novalis_dt&gt; er difference
* &lt;abyrd&gt; of course usually alight=board and transfer = alight+board, and there's a range check if someone specifies a transfer time
* &lt;FrankP_&gt; so to sum up, what parameters do I have?  an alight_slack and board_slack?   And I could set alight_slack=0 minutes, and board_slack=5 minutes...then I'd see the 5 minute rule on the first board, and at each transfer...yeah?
* &lt;novalis_dt&gt; Actually, three parameters; there will also be a transfer_slack which you will set to 5 minutes.
* &lt;novalis_dt&gt; Hopefully, this will be the last refactor of this :)
* &lt;FrankP_&gt; okay, so transfer_slack is independent of alight &amp; board...that works, and seems really flexible (esp. if I'm missing something here at TriMet, and we care about the alight slack time).
* &lt;novalis_dt&gt; Well, not truly independent
* &lt;novalis_dt&gt; But independent so long as it is &gt;= board slack + alight slack
* &lt;FrankP_&gt; okay, that sounds  good...so if someone sets board+alight=5 and transfer=3, what happens?  transfer gets set to 5?
* &lt;novalis_dt&gt; We'll give an error message, I think
* &lt;novalis_dt&gt; That seems better than giving people unexpected results and having them try to piece together what has gone wrong
* &lt;FrankP_&gt; One last clarifying question:  I set board=3, alight=0 and transfer=5 ... everything works, and I'll only see a 5 minute slack time on a transfer?
* &lt;novalis_dt&gt; Yes.
* &lt;FrankP_&gt; yeah, that should work fine.
* &lt;abyrd&gt; and FrankP_, if you set alight_slack=0 minutes, and board_slack=5 minutes, but do not set transfer slack, it should naturally be 5+0=5 minutes
* &lt;FrankP_&gt; abyrd...yes, that would make sense to me...mele?
* &lt;mele&gt; yeah, sounds good. just try to make it clear in the config doc instructions cause it does seem like it might be a little confusing for a new user
* &lt;novalis_dt&gt; Yeah, the default config will be sensible anyway
* &lt;FrankP_&gt; we'll just point them at this conversation :-)
* &lt;novalis_dt&gt; Now, having bored everyone to death with our slacking, does anyone have anything else?
* &lt;FrankP_&gt; Have there been any fixes in OTP in the last month that should be put into our production OTP instance?
* &lt;FrankP_&gt; Things seem to be running fine with June 6th code, and I'm going to keep that running for awhile.
* * novalis_dt reads some logs
* &lt;novalis_dt&gt; We do have first/last trip APIs now, if you wanted to add that functionality to the front-end.
* &lt;novalis_dt&gt; Oh, zag removal
* &lt;novalis_dt&gt; That's a big one
* &lt;FrankP_&gt; Really...hmm
* &lt;mele&gt; yeah i'd really like to see that
* &lt;FrankP_&gt; (first/last)
* &lt;novalis_dt&gt; Just do /ws/plan/first instead of /ws/plan
* &lt;FrankP_&gt; BTW, zag?  is that islands?
* &lt;mele&gt; to make the itinerarly less annoying at street crossings where there are crosswalks &amp; sidewalks in OSM
* &lt;novalis_dt&gt; https://github.com/openplans/OpenTripPlanner/issues/767 &lt;-- description of issue
* &lt;FrankP_&gt; abryd, you recommened to nirmal this mornign to use PruneFloatingIslands  is that something we all should be doing?
* &lt;abyrd&gt; not necessarily, it depends on data quality
* &lt;FrankP_&gt; okay, won't add it to our stuff then..thanks
* &lt;abyrd&gt; since you have an OSM maintenance process,   it would be a good idea to keep an eye out for disconnected areas. then you won't need to remove them.
* &lt;abyrd&gt; I just happen to know that in san francisco OSM there are a lot of disconnected station platforms
* &lt;abyrd&gt; and so on
* &lt;FrankP_&gt; yeah, we have ~5 disconnected stops ... most due to street construction
* &lt;novalis_dt&gt; Meaning that they should be disconnected?
* &lt;mele&gt; yeah, they're not actually open
* &lt;mele&gt; unless there are some I need to fix Frank?
* &lt;abyrd&gt; I'm referring to disconnected as in the OSM ways don't share nodes, so you can't route from one way to another
