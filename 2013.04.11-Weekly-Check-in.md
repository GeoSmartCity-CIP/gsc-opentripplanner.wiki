  * 13:33 &lt;demory&gt; hi abyrd, grant_h, mattwigway
  * 13:33 &lt;mattwigway&gt; hi!
  * 13:33 &lt;demory&gt; grant_h should we wait for Frank?
  * 13:35 &lt;grant_h_&gt; probably not, he's not at the office today
  * 13:36 &lt;demory&gt; ah, ok
  * 13:36 &lt;demory&gt; well, let's check in quickly
  * 13:36 &lt;demory&gt; my update: working on various enhancements/bug fixes w/ the new UI
  * 13:36 &lt;mattwigway&gt; I'm working on implementing origin and destination modes and mode switching mid-itinerary.
  * 13:36 &lt;demory&gt; also getting ready for APA this weekend, where I'll be presenting on OTP
  * 13:37 &lt;demory&gt; APA = American Planning Assoc national conference in Chicago
  * 13:37 &lt;mattwigway&gt; oh, sorry to interrupt.
  * 13:37 &lt;demory&gt; no, np
  * 13:37 &lt;mattwigway&gt; I have the framework working and now I have to set up graph building with it, and write automated tests
  * 13:38 &lt;mattwigway&gt; Right now I'm using it for bike parking but it can theoretically be used for any type of parking or renting
  * 13:38 &lt;mattwigway&gt; The issue I'm running into is that (here at least) representing a large bike parking area as a node is not necessarily sufficient.
  * 13:39 &lt;mattwigway&gt; If anyone has ideas please let me know.
  * 13:40 &lt;abyrd&gt; I noticed the other day that otp.zip had reached 230MB in size. Turns out there are several JARs and WARs inside containing the full set of dependencies.
  * 13:41 &lt;abyrd&gt; by putting all the dependencies into a shared directory and then pointing the servlet container at it (or putting it on the classpath when running graph builds etc.) it's possible to get the size down to about 60MB.
  * 13:42 &lt;abyrd&gt; So overall I think we should avoid shaded jars and need to review our dependencies -- constant risk of bloat.
  * 13:43 &lt;abyrd&gt; I have received all signatures for the SFC agreement (except one) and we have  a call lined up tomorrow to finalize the agreement.
  * 13:44 &lt;mattwigway&gt; one procedural question: are we moving the main repository somewhere other than openplans/opentripplanner?
  * 13:44 &lt;mattwigway&gt; It's fine by me either way, just curious.
  * 13:46 &lt;abyrd&gt; mattwigway, once the committee is formed we'll vote on moving it
  * 13:47 &lt;abyrd&gt; but yes, we expect to transfer it to another github organization account
  * 13:48 &lt;demory&gt; i see https://github.com/opentripplanner exists -- does that belong to one of us? 
  * 13:49 &lt;mattwigway&gt; it appears to be a user, not an organization, but github allows users to be converted to organizations
  * 13:49 &lt;mattwigway&gt; (but it's not mine)
  * 13:49 &lt;demory&gt; ok. maybe David T set that up
  * 13:50 &lt;demory&gt; we can ask during the call tomorrow
  * 13:51 &lt;demory&gt; oh, FrankP / grant_h_ -- the dates for my Portland trip are set; I'll be there Mon 5/5 - Wed 5/8
  * 13:52 &lt;demory&gt; also, I should have another iteration of the TriMet demo ready to see by the weekend
  * 13:52 &lt;grant_h_&gt; Sounds good, I know there's a lot of interest from other folks at TriMet about Analyst
  * 13:53 &lt;grant_h_&gt; and I can tell you its a big improvement from the decision making tools that are being used now
  * 13:53 &lt;mattwigway&gt; incidentally, abyrd, for the shaded jar issue, perhaps we should set up shell scripts/batch files that allow users to run the tools without needing to understand classpaths, &c.
  * 13:53 &lt;demory&gt; grant_h_, yeah, I've actually been doing some work on a simple Analyst module for the new leaflet UI framework
  * 13:54 &lt;demory&gt; it allows for better integration between the trip planning and analyst functions
  * 13:54 &lt;mattwigway&gt; incidentally, TriMet folk, you might be interested in Busby, Jeffrey R. 2004. �Accessibility-Based Transit Planning�. Massachusetts Institute of Technology. http://hdl.handle.net/1721.1/32414. 
  * 13:54 &lt;demory&gt; i.e. you can swith to "analyst" view for any point in your itinerary and see the accessibility rasters, etc.
  * 13:54 &lt;abyrd&gt; mattwigway, yes the otp.zip already contains some batch files. it would make a decent self-contained distribution except that it uses absolute paths
  * 13:55 &lt;mattwigway&gt; It's about planning using computed accessibility measures.
  * 13:55 &lt;abyrd&gt; between the large size and the requirement to unzip it into the root of the filesystem (which defies convention) I never used it
  * 13:55 &lt;mattwigway&gt; Yeah, I haven't in a long time.
  * 13:55 &lt;abyrd&gt; but it will be useful when it can be relocated elsewhere in the filesystem
  * 13:55 &lt;mattwigway&gt; I'm going to have to jump off now, but I'll talk to y'all later.
  * 13:56 &lt;abyrd&gt; I also made a pass through the wiki updating some documentation. I'm going to try to make a habit of doing that once a day.
  * 13:56 &lt;mattwigway&gt; We might also think about translating the more core documentation (e.g. GettingStartedEclipse) into other languages since it's an international project.
  * 13:57 &lt;abyrd&gt; mattwigway, that's a noble goal but those tutorials need to be completely rewritten first
  * 13:57 &lt;grant_h_&gt; mattwigway: thanks for the link
  * 13:58 &lt;abyrd&gt; the number one comment I get when I ask people about OTP is "the documentation is misleading"
  * 13:58 &lt;abyrd&gt; (and "I had to buy more memory" :)
  * 13:58 &lt;FrankP&gt; demory -- great ... looking forward to your visit.  things on my side to address: setting up call agents tools and how to backup the fieldtrip database
  * 14:01 &lt;tuukkah&gt; hey guys, any more info somewhere on the leaflet ui framework that was mentioned above?
  * 14:02 &lt;demory&gt; FrankP, thanks, let me know if you want to discuss those further sometime
  * 14:03 &lt;demory&gt; tuukah, the leaflet UI is still pretty experimental, and not yet well documented. I'll be working on docs in advance of that Portland trip next month
  * 14:03 &lt;demory&gt; for now, all the work is in the leaflet-ui branch
  * 14:04 &lt;tuukkah&gt; interesting, i should have a look
  * 14:05 &lt;tuukkah&gt; we've built a prototype leaflet ui here in helsinki (in collaboration with manchester and tampere)
  * 14:05 &lt;FrankP&gt; demory, feel free to send info any additional steps to get the fieldtrip module working...assuming its transactional to some extent, and that the data being captured needs to be backed up, etc...  and if that's the case, I have a server that I'll dedicate to the call agents.
  * 14:06 &lt;abyrd&gt; tuukkah, regarding your earlier question OTP is aware of parent stations, but does not make extensive use of them. they can be used to automatically define pathways between stations.
  * 14:08 &lt;tuukkah&gt; abyrd, i see. parent stations are a gtfs concept i've never thought about before
  * 14:09 &lt;abyrd&gt; they can be useful in structuring large systems, but OTP doesn't do anything too sophisticated with them yet
  * 14:13 &lt;tuukkah&gt; if you want to check out our leaflet prototype, here's the helsinki version (you shouldn't let the browser geolocate though!):
  * 14:15 &lt;demory&gt; tuukkah, thanks for the link! i'll take a look at it
  * 14:16 &lt;tuukkah&gt; if any of you are with openplans in nyc, you may have gotten a message from my colleague who's visiting the city in a week
  * 14:18 &lt;tuukkah&gt; demory, the otp part isn't in good shape yet but just the basic functionality hacked together
  * 14:22 &lt;demory&gt; tuukkah, looks good! basic trip planning seems to be working for me
  * 14:23 &lt;demory&gt; also, about OpenPlans, a couple of us used to work there, but not anymore
  * 14:24 &lt;tuukkah&gt; i see. is that why you're going with SFC?
  * 14:24 &lt;demory&gt; but there still is a good team of people there doing exciting stuff, hopefully your colleague can connect while he's there
  * 14:25 &lt;tuukkah&gt; is any of you in nyc or washington dc?
  * 14:26 &lt;demory&gt; yeah, re the move to SFC -- OP is beginning to focus more on open gov't advocacy and related topics so we figured SFC would be a more appropriate long term home for OTP
  * 14:27 &lt;demory&gt; i don't think anyone on the chat now is in NYC or DC
  * 14:28 &lt;demory&gt; though our colleage Kevin, who also works on OTP and some related projects, is in DC
  * 14:30 &lt;tuukkah&gt; i see. are you guys setting up a new company for otp business or doing it via SFC?
  * 14:33 &lt;tuukkah&gt; we're code for europe fellows here in helsinki this year. i'm with helsinki regional transport authority and my colleague is with city ict department
  * 14:36 &lt;tuukkah&gt; demory, can you give me kevin's email addr so we can get in touch regarding them perhaps having a chance to meet in DC?
  * 14:36 &lt;demory&gt; tuukkah -- three of us former OpenPlans people (myself, abyrd, and Kevin) have started a company called Conveyal which will continue to support OTP, among other work. SFC will be facilitating the community side of OTP, including managing the IP, the project steeting committee, etc.
  * 14:37 &lt;tuukkah&gt; demory, sounds great!
