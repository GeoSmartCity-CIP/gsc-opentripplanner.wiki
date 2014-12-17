  * &lt;novalis_dt&gt; I guess there's no demory -- he must be traveling.
  * &lt;mattwigway&gt; morning (or afternoon, I suppose)
  * &lt;novalis_dt&gt; Andrew and I have been working on various improvements to
  * &lt;novalis_dt&gt; I've also been handling some bugs reported via the mailing
  * &lt;mattwigway&gt; novalis, if you could give me an overview of that at some
  * &lt;novalis_dt&gt; Be glad to
  * &lt;novalis_dt&gt; There are three or four angles of attack that we have been
  * &lt;novalis_dt&gt; Andrew has been looking into time-dependent SHARC
  * &lt;novalis_dt&gt; This is hard because our schedules are way more complicated
  * &lt;novalis_dt&gt; (which is why I did not implement it when I first read the
  * &lt;novalis_dt&gt; Andrew also added in an improvement to how state dominance
  * &lt;novalis_dt&gt; I have tried three things:
  * &lt;novalis_dt&gt; (not in order)
  * &lt;novalis_dt&gt; Cancel final transit trips if there are no stops on this
  * &lt;novalis_dt&gt; This has failed so far, but I'm not 100% sure my code is
  * &lt;FrankX&gt; I upgraded OpenLayers to latest 2.12...this broke two things:
  * &lt;novalis_dt&gt; Precompute which street edges could be on transit-stop to
  * &lt;novalis_dt&gt; This is worth about 10%.
  * &lt;novalis_dt&gt; And I got about 40% by importing  a bit from the default
  * &lt;mattwigway&gt; 40% - wow!
  * &lt;novalis_dt&gt; (Andrew's change was the big one -- it brought the
  * &lt;mattwigway&gt; Do we know how it performs with large graphs yet?
  * &lt;novalis_dt&gt; We don't.
  * &lt;novalis_dt&gt; One problem with large-area graphs is that maxtransfers
  * &lt;novalis_dt&gt; It might be up to 6 instead of the current 3.
  * &lt;mattwigway&gt; oh, yep
  * &lt;novalis_dt&gt; (that's 7 / 4 boardings)
  * &lt;novalis_dt&gt; But we could do a "local" notion of maxtransfers
  * &lt;novalis_dt&gt; Meaning that within an urban area we would only allow 3
  * &lt;novalis_dt&gt; And then when you get on to the long-distance transit, your
  * &lt;mattwigway&gt; Out of curiosity, how did you arrive at the three transfer
  * &lt;novalis_dt&gt; mattwigway, via the anus
  * &lt;novalis_dt&gt; It looks about right for Portland
  * &lt;FrankX&gt; We were at two...found a trip around Portland that needed 3
  * &lt;mattwigway&gt; I can definitely think of three and four transfer
  * &lt;novalis_dt&gt; mattwigway, meaning five-vehicle trips?
  * &lt;mattwigway&gt; yep.
  * &lt;novalis_dt&gt; Yeah, that's not surprising.
  * &lt;FrankX&gt; But is &gt;3 transfers something that a customer would really do?
  * &lt;mattwigway&gt; Over multiple agencies, perhaps
  * &lt;novalis_dt&gt; Keep in mind that the *only* time that the transfer limit
  * &lt;FrankX&gt; Regardless, it's good to see the software provide an answer
  * &lt;mattwigway&gt; For instance, SFO to Gilroy in the morning - BART to BART
  * &lt;mattwigway&gt; (I don't think you can go straight from Caltrain to the
  * &lt;novalis_dt&gt; I can get a 5-transfer from Philly to Staten Island
  * &lt;novalis_dt&gt; (on Google)
  * &lt;novalis_dt&gt; Ooh, there's a 6.
  * &lt;mattwigway&gt; never mind, the 168 comes to Caltrain, so that's only a
  * &lt;novalis_dt&gt; But it's well-divided -- 3 in philly +amtrak+3 in NYC
  * &lt;novalis_dt&gt; And Google does come up with some 3-transfer routes for the
  * &lt;novalis_dt&gt; I'm still not 100% sure how to segment urban areas
  * &lt;FrankX&gt; Again, I think our SW should provide an answer...so increasing
  * &lt;mattwigway&gt; If we're building based on the list I'm working on, we
  * &lt;novalis_dt&gt; mattwigway, what's an UZA, and do we have a shapefile or
  * &lt;mattwigway&gt; novalis_dt, sorry, it's a census urbanized area
  * &lt;novalis_dt&gt; FrankP, our favorite test trip is Wilsonville to Sandy,
  * &lt;mattwigway&gt; Which is linked to an agency by the National Transportation
  * &lt;mattwigway&gt; which I'm currently working on linking to GTFS
  * &lt;mattwigway&gt; That's where I came up with these enormous metro areas for
  * &lt;mattwigway&gt; And they do have associated geometries
  * &lt;FrankX&gt; Dave, I'll add Sandy to Willsonville that to our OTP tests
  * &lt;novalis_dt&gt; FrankP, the timing depends heavily on time-of-day
  * &lt;novalis_dt&gt; Assuming your settings are the same as mine, 2:35 is fast
  * &lt;novalis_dt&gt; If we added SAM to the dataset, everything would be fast
  * &lt;novalis_dt&gt; Because it increases the frequency of transit, which is the
  * &lt;novalis_dt&gt; Looking at the profiler, there are some microoptimizations
  * &lt;novalis_dt&gt; Anyway, I'm still contemplating whether some form of
  * &lt;FrankX&gt; About Sandy-&gt;Wil...would like to add SAM and other agencies to
  * &lt;novalis_dt&gt; FrankX, that's pretty nuts that you can't just do it.  But
  * &lt;novalis_dt&gt; (Oh, and the other reason I didn't try SHARC is that it's
  * &lt;novalis_dt&gt; FrankP, it's actually wilsonville-to-sandy that's the
  * &lt;FrankX&gt; Yeah, not sure who's limiting that (TriMet lawyers, management,
  * &lt;mele&gt; yeah, it's the sandy bus that's very infrequent
  * &lt;novalis_dt&gt; The asymmetry is because infrequent transit on the back end
  * &lt;novalis_dt&gt; Since at the front end, (a) wait time is less expensive and
  * &lt;mele&gt; an independent dev could do it but when a govt organization uses
  * &lt;mattwigway&gt; novalis_dt, I guess one strategy with a trip like that
  * &lt;novalis_dt&gt; mattwigway, I tried a variant on that, actually
  * &lt;novalis_dt&gt; That is, I tried to do an earliest-arrival search to the
  * &lt;novalis_dt&gt; That earliest-arrival search is much faster than the normal
  * &lt;novalis_dt&gt; Because it only has to contain one state per vertex
  * &lt;novalis_dt&gt; Because time == weight
  * &lt;novalis_dt&gt; (there's no tradeoff)
  * &lt;mattwigway&gt; is that a reverse search then?
  * &lt;novalis_dt&gt; No
  * &lt;novalis_dt&gt; Because while this gives us the earliest arrival, it's not
  * &lt;novalis_dt&gt; It could well be that it's a (say) 3-transfer path
  * &lt;novalis_dt&gt; While the true best is a 0-transfer path five minutes later
  * &lt;novalis_dt&gt; Also, for technical reasons, it must ignore max walk
  * &lt;novalis_dt&gt; (because otherwise, there could be a faster-but-more-walk
  * &lt;novalis_dt&gt; So, that "earliest" arrival could be unachievable
  * &lt;novalis_dt&gt; Anyway, moving the arrival time up to the departure time
  * &lt;novalis_dt&gt; I mean, it planned trips, but it only brought the departure
  * &lt;novalis_dt&gt; Hm
  * &lt;novalis_dt&gt; Right, because I had to set waitAtBeginningFactor=1, so
  * &lt;novalis_dt&gt; (that was the 3-transfer trip)
  * &lt;novalis_dt&gt; Maybe if I had an epsilon transfer penalty.
  * &lt;novalis_dt&gt; Anyway, the other problem with this is that it only makes
  * &lt;novalis_dt&gt; OK, I think I'm done nerding out unless anyone else has
  * &lt;mele&gt; so, the redaction bot is finally live. only in Europe so far
  * &lt;novalis_dt&gt; Ah, I hadn't realized that it wasn't live yet
  * &lt;novalis_dt&gt; Looks like it's kind of slow, actually
  * &lt;mele&gt; they've been tweaking the code since april
  * &lt;mele&gt; oh it's very slow
  * &lt;mele&gt; i think the idea is they want to make sure it's working properly
  * &lt;mele&gt; not sure when that will be
  * &lt;novalis_dt&gt; Yeah, that's fair
  * &lt;mele&gt; otherwise, not much going on with us. grant, did you want to talk
  * &lt;FrankX&gt; Mele...What does this mean for future edits of OSM?  How does
  * &lt;grant_h&gt; sure
  * &lt;grant_h&gt; We're going to go ahead with the plan of tagging major streets
  * &lt;mele&gt; still not quite sure. we've thoroughly cleaned up our areas, so
  * &lt;mele&gt; any future edits will be left alone because only agreers can edit
  * &lt;grant_h&gt; then we'll apply at deterrant weight to those streets during
  * &lt;grant_h&gt; If anyone's interested in the details I've written up a report
  * &lt;grant_h&gt; novalis_dt: our plan for further interaction with the disabled
  * &lt;novalis_dt&gt; grant_h, that's once you have one area done, or the whole
  * &lt;mele&gt; if anyone's really curious about the redaction bot code, here it
  * &lt;grant_h&gt; to gather information such as how much further they're willing
  * &lt;grant_h&gt; probably a test area
  * &lt;novalis_dt&gt; OK, sounds good.
  * &lt;FrankX&gt; grant_h, is this work is being done primarily  for use in OTP
  * &lt;grant_h&gt; We're thinking SW Portland would be a good place to start as
  * &lt;grant_h&gt; yep
  * &lt;grant_h&gt; FrankX: I'll send you the write-up
  * &lt;novalis_dt&gt; mattwigway, did you want to talk about what you're working
  * &lt;mattwigway&gt; sure.
  * &lt;mattwigway&gt; I'm working on looking at GTFS coverage in North America,
  * &lt;mattwigway&gt; so that we can see what areas are and aren't covered
  * &lt;mattwigway&gt; along with ridership data and metropolitan area data
  * &lt;novalis_dt&gt; Sounds good.
  * &lt;novalis_dt&gt; OK, anyone have anything else?
  * &lt;FrankX&gt; I'm going to add config stuff to app-config.xml today.  Thanks
  * &lt;novalis_dt&gt; FrankP, no problem -- glad it's useful
  * &lt;FrankX&gt; Will have a transfer of 4 minutes, and a depart of 2 minutes
  * &lt;FrankX&gt; (no arrive)
  * &lt;novalis_dt&gt; OK, that should be valid
  * &lt;novalis_dt&gt; Let me know of any failures
  * &lt;FrankX&gt; Will do...and I can also specify maxtransfers now too?
  * &lt;FrankX&gt; (or are maxtransfers still via url param)?
  * &lt;novalis_dt&gt; You can specify any parameter via XML
  * &lt;novalis_dt&gt; One or two of them have different names than the URL
  * &lt;FrankX&gt; One last thing...are there any default values for things like
  * &lt;novalis_dt&gt; Yes, you should override all three
  * * grant_h_ (d819d311@gateway/web/freenode/ip.216.25.211.17) has joined
  * &lt;novalis_dt&gt; OK, so let's talk next week!
  * * FrankP_ (1815504e@gateway/web/freenode/ip.24.21.80.78) has joined
  * * grant_h has quit (Ping timeout: 245 seconds)
  * &lt;FrankP_&gt; novallis_dt, @DefaultValue("-1")
  * * FrankX has quit (Ping timeout: 245 seconds)
  * &lt;novalis_dt&gt; So, -1 means "get the default value from XML (or, if no
  * &lt;novalis_dt&gt; It's kind of a hack, sorry
  * * atogle has quit (Quit: Computer has gone to sleep.)
  * &lt;novalis_dt&gt; I'm going to go chat with jcwong86 now; I'll be back in a
  * &lt;FrankP_&gt; no problem...thanks
  * * mele has quit (Quit: Page closed)
  * * mele has quit (Quit: Page closed)