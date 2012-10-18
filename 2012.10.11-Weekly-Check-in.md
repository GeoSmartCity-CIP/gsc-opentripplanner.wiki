  * 13:30 &lt;novalis_dt&gt; good afternoon
  * 13:31 &lt;grant_h&gt; hi!
  * 13:32 &lt;demory&gt; hello everyone
  * 13:32 -!- mele [d819d40a@gateway/web/freenode/ip.216.25.212.10] has joined #opentripplanner
  * 13:33 &lt;novalis_dt&gt; Let's get started?
  * 13:33 &lt;abyrd&gt; Hi
  * 13:33 &lt;demory&gt; sure
  * 13:33 &lt;demory&gt; My update: still focused mainly on the Analyst IDEA proposal and the transit data dashboard / deployer workflow
  * 13:34 &lt;novalis_dt&gt; I've been working on fixing various minor bugs and issues reported by everyone under the sun.
  * 13:36 &lt;novalis_dt&gt; Also looking forward to SOTM this weekend
  * 13:36 &lt;abyrd&gt; Also working on the IDEA proposal, Analyst/OSM initiatives in Paris, and experimenting with animated analyst visualizations with a time component
  * 13:38 &lt;grant_h&gt; novalis_dt: when does your flight get in?
  * 13:38 &lt;novalis_dt&gt; Friday evening
  * 13:38 &lt;novalis_dt&gt; 8:40pm
  * 13:39 &lt;grant_h&gt; nice, well there's a social friday evebning with the wherecamp folks
  * 13:39 &lt;mele&gt; i think it ends at 9 though...
  * 13:40 &lt;grant_h&gt; ah, yeah, the conference starts pretty early on Saturday
  * 13:40 &lt;novalis_dt&gt; Then I'll probably just catch dinner with my brother and see you in the morning.
  * 13:40 &lt;grant_h&gt; sounds good
  * 13:40 &lt;abyrd&gt; for a minute there I thought you guys were in Tokyo.
  * 13:41 &lt;novalis_dt&gt; Tokyo?!
  * 13:41 &lt;qlex&gt; Wojciech@goeuropa here, just wanted to throw in my 5 cents worth..we're working hard on a leaflet-based new iplaner webapp - that will be using osm and otp only (no flash, no google)
  * 13:41 &lt;qlex&gt; including geocoder
  * 13:42 &lt;novalis_dt&gt; Awesome.
  * 13:42 &lt;mele&gt; nice
  * 13:42 &lt;novalis_dt&gt; Are you starting with Nominatim, or from scratch?
  * 13:42 &lt;qlex&gt; dont know if you guys also are currently invovled in extending the bike leaflet frontend
  * 13:42 &lt;qlex&gt; novalis_dt: startgin with nominatim, but have all sorts of problem with it
  * 13:42 -!- githubbot [~githubbot@sh3.rs.github.com] has joined #opentripplanner
  * 13:42 -githubbot:#opentripplanner- [OpenTripPlanner] novalis pushed 1 new commit to master: https://github.com/openplans/OpenTripPlanner/commit/fe9fda29646fa74920cf3af484b86e43fdb444e7 
  * 13:42 -githubbot:#opentripplanner- [OpenTripPlanner/master] fix #857 - novalis
  * 13:42 -!- githubbot [~githubbot@sh3.rs.github.com] has left #opentripplanner
  * 13:42 &lt;qlex&gt; including lack of all addresses etc
  * 13:42 &lt;demory&gt; qlex, yeah, that's an ongoing project
  * 13:43 &lt;abyrd&gt; yeah, the worldwide SOTM was in Tokyo but I didn't know the dates. I had to look at the site to see that the US conference was in Portland.
  * 13:43 &lt;novalis_dt&gt; Oh, right.
  * 13:43 &lt;novalis_dt&gt; I wish I were going to Tokyo!
  * 13:43 &lt;qlex&gt; at some point david, we should get in touch and compare our efforts..we're making ours in a way that could become standard for all otp deploytments
  * 13:43 -!- FrankP [d819d43f@gateway/web/freenode/ip.216.25.212.63] has joined #opentripplanner
  * 13:43 &lt;demory&gt; qlex, the work kind of slowed down w/ the iphone stuff lately but i plan to pick it back up soon, hopefully in time for inclusion in the 1.0 release
  * 13:44 &lt;qlex&gt; well, i hope our effort could help you out and we could end up with a nice 1.0 release including webapp, iphone and android ?
  * 13:44 &lt;demory&gt; this is where the work is currently being done: https://github.com/openplans/cibi.me/tree/otp_newui 
  * 13:44 &lt;qlex&gt; that would sound good to me in terms of getting a 1.0 version
  * 13:45 &lt;demory&gt; qlex, yeah, we should coordinate on that. sounds like there's some overlap
  * 13:45 &lt;qlex&gt; yes
  * 13:46 &lt;qlex&gt; i will try to engage with my engineer so that we can show you something mid next week
  * 13:46 &lt;qlex&gt; should i contact you by email then ?
  * 13:46 &lt;demory&gt; ok, sounds good
  * 13:46 &lt;demory&gt; that branch i linked to is basically what is on bikeplanner.org now
  * 13:47 &lt;qlex&gt; ok
  * 13:47 &lt;demory&gt; the next big step is support for transit-based trips, which is pretty significant
  * 13:47 &lt;qlex&gt; we're trying to get osm data to power shape generation and this is what we really stucked at currently
  * 13:47 &lt;qlex&gt; with osm data being very up-to-date in poland but we're using car trip planning to create shapes between stops..
  * 13:48 &lt;qlex&gt; and this is problematic for all areas that are not accessible by cars
  * 13:48 &lt;qlex&gt; like bus stations etc
  * 13:48 &lt;qlex&gt; this is where w could have a brainstorming session on
  * 13:48 &lt;demory&gt; when you say shapes between stops, you mean the transit segment alignments?
  * 13:49 &lt;qlex&gt; yes, i mean how bus is going from one stop to another
  * 13:49 &lt;qlex&gt; to align its trip with streets
  * 13:49 &lt;demory&gt; isn't that included in the reponse from OTP, provided that shapes.txt was in the gtfs?
  * 13:49 &lt;novalis_dt&gt; Are you trying to automatically find these?
  * 13:49 -!- atogle [~textual@173-12-5-73-Philadelphia.hfc.comcastbusiness.net] has quit [Quit: Computer has gone to sleep.]
  * 13:50 &lt;qlex&gt; demory: we're approaching a situation where not a single agency provides shapes.txt
  * 13:50 &lt;qlex&gt; novalis_dt: yes
  * 13:50 &lt;qlex&gt; and then modify them if we spot errors
  * 13:51 &lt;demory&gt; ok
  * 13:51 &lt;qlex&gt; i dont want to overburden your weekly call with our efforts though !
  * 13:51 &lt;qlex&gt; :)
  * 13:51 &lt;demory&gt; yeah, that's a tricky problem
  * 13:51 &lt;demory&gt; no, it's good to hear what you're up to
  * 13:51 &lt;demory&gt; and I do want to coordinate once our work on the leaflet UI picks back up
  * 13:52 &lt;demory&gt; let's stay in touch via email
  * 13:52 &lt;qlex&gt; ok
  * 13:52 &lt;qlex&gt; we're also trying to evaluate using ec2 to host a bigger otp deployment
  * 13:52 &lt;qlex&gt; but i guess i could talk separately to andrew on that topic
  * 13:52 &lt;novalis_dt&gt; We use EC2 for all of our deployment
  * 13:53 &lt;qlex&gt; there's too many projects on my mind currently but i promise to keep in touch
  * 13:53 &lt;novalis_dt&gt; It works great.
  * 13:53 &lt;qlex&gt; yeah, were using free tier for the moment
  * 13:54 &lt;qlex&gt; want to host our own nominatim and modify the downloaded osm data with more data
  * 13:54 &lt;novalis_dt&gt; How well does that work?  I don't know of anyone who has used OTP on the EC2 free tier?
  * 13:55 &lt;qlex&gt; well, free tier is to "weak" to run graphbuilder, but we are using it for a smaller test city and it works ok
  * 13:55 &lt;novalis_dt&gt; Neat.
  * 13:55 &lt;qlex&gt; i know there was a problem that my enginner couldnt utilize localhost, but needed to send requests from webapp to api using the domain ?
  * 13:55 &lt;novalis_dt&gt; Hm, interesting
  * 13:55 &lt;qlex&gt; so this was slowing things down
  * 13:58 &lt;qlex&gt; ok, thats it from me, the floor is yours, guys :)
  * 13:58 &lt;demory&gt; ok, thanks for the update qlex
  * 13:58 &lt;demory&gt; anything else for the check-in?
  * 13:59 &lt;mele&gt; I don't think there's anything from us right now...
  * 13:59 &lt;grant_h&gt; nope, gettin ready for state of the mP