  * 13:32 &lt;demory&gt; hey FrankP, grant_h
  * 13:33 &lt;mattwigway&gt; hi
  * 13:33 &lt;FrankP&gt; hey
  * 13:33 &lt;demory&gt; and mattwigway, sorry!
  * 13:33 &lt;mattwigway&gt; np
  * 13:34 &lt;demory&gt; ok, let's do a quick check-in
  * 13:34 &lt;demory&gt; abyrd had something else tonight (it's evening there) so i don't think he's actually on
  * 13:34 &lt;demory&gt; but i do have a quick update from him
  * 13:35 &lt;demory&gt; he and i have been looking into #945 and the other TriMet-reported bugs
  * 13:36 &lt;demory&gt; we have been able to reproduce the #945 examples in the last error report you sent us grant_h
  * 13:36 &lt;grant_h&gt; great!
  * 13:37 &lt;demory&gt; abyrd thinks it has something to do with walk limit handling
  * 13:37 &lt;demory&gt; note that in those cases if you raise the walk limit, the "right" result is returned
  * 13:38 &lt;grant_h&gt; I wouldn't be surprised, I think most of the issues we've been having relate back walk limits
  * 13:38 &lt;mattwigway&gt; I'm just starting some new research using Analyst for accessibility analysis.
  * 13:38 &lt;demory&gt; so he's going to keep looking into that. but I think we at least have an idea of what's causing the problem
  * 13:39 &lt;demory&gt; mattwigway, great
  * 13:39 &lt;demory&gt; there's a lot of interest in Analyst right now
  * 13:39 &lt;demory&gt; we had a good talk w/ Jarrett Walker (of Human Transit fame) this week about some partnership opportunities there
  * 13:40 &lt;demory&gt; i'll keep you posted if anything comes of that
  * 13:40 &lt;mattwigway&gt; WRT that, I'd mention #990 as something to be aware of
  * 13:40 &lt;FrankP&gt; The graph and code is being built every night from head ... there's an interesting trip from Sunset TC to Zoo, which with 1/2 mile walk, the trip is strange ... but increase the walk to 3/4, and things do look better -- but would still need that 1/2 mile walk to do something much better than what's happening now -- customers will get very confused over that type of result.
  * 13:40 &lt;mattwigway&gt; It appears that something broke analyst transfer compression at some point.
  * 13:41 &lt;mattwigway&gt; I haven't had a chance to look into it (and it may be a while before I do)
  * 13:41 &lt;demory&gt; ok, thanks, we'll take a look when we get the chance
  * 13:42 &lt;demory&gt; resolving the TriMet-reported routing issues are first priority right now
  * 13:42 &lt;mattwigway&gt; if you get to it before I do, demory, feel free to contact me with questions. the code is somewhat complicated.
  * 13:42 &lt;FrankP&gt; BTW, that Sunset to Zoo trip works fine with a 1/10 mile max walk -- just 1/4 & 1/2 show a problem.
  * 13:42 &lt;demory&gt; otherwise, i've also bringing myself up to speed on the TransitIndex code, will be expanding that API some to support UI enhancements
  * 13:43 &lt;demory&gt; hmm, interesting
  * 13:43 &lt;demory&gt; so, clearly the walk limit has something to do with it
  * 13:44 &lt;mattwigway&gt; It could be a doubling thing: 1/10 * 2^n can never be 1/2 (or 1/4)
  * 13:44 &lt;mattwigway&gt; i.e. it goes 1/5, 2/5, 4/5, 8/5 and so on.
  * 13:44 &lt;mattwigway&gt; whereas 1/4 -&gt; 1/2
  * 13:45 &lt;mattwigway&gt; I wonder if 1/8 shows the problem
  * 13:45 &lt;mattwigway&gt; because it could be something happening with almost exactly 1/2 mile walk
  * 13:47 &lt;FrankP&gt; yeah matt--a value of 120 gives a strange trip -- http://maps5.trimet.org/otp.html?submit&purl=/osm&fromPlace=45.509950,-122.715223&toPlace=45.509713,-122.782928&maxWalkDistance=120 
  * 13:50 &lt;demory&gt; alright, i'll pass these observations along to abyrd
  * 13:50 &lt;demory&gt; anything else for today?
  * 13:50 &lt;demory&gt; i assume you saw Andrew's email to the list w/ the draft agreement
  * 13:51 &lt;demory&gt; signatures are beginning to come back in
  * 13:52 &lt;FrankP&gt; yup ... will get a sig to him by end of week
  * 13:52 &lt;demory&gt; great
  * 13:52 &lt;demory&gt; thanks
  * 13:53 &lt;demory&gt; well, that's all i have for right now
  * 13:53 &lt;demory&gt; we'll keep you posted on the routing work
  * 13:54 &lt;FrankP&gt; sounds good
