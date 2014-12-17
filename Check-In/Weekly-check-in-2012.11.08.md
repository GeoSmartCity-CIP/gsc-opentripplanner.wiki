  * 13:33 &lt;demory&gt; hey everyone, shall we get started?
  * 13:34 &lt;demory&gt; David T is out this week, looks like we have everyone else though
  * 13:35 &lt;demory&gt; my update -- Joyride app has launched for beta testers, so keeping a close eye on the national API. Otherwise, shifting focus to UI stuff -- have started leaflet_ui branch where we'll be doing initial work 
  * 13:35 &lt;demory&gt; Will be getting into the call-taker enhancements over the next couple weeks
  * 13:36 &lt;mele&gt; Cool, so that's what it's going to be called then?
  * 13:37 &lt;demory&gt; mele, you mean what will the branch be called?
  * 13:38 &lt;mele&gt; no, just the OTP iphone app :)
  * 13:39 &lt;demory&gt; oh, sorry. Joyride is the name of the branded app we've been working on
  * 13:39 &lt;mele&gt; great, I like it
  * 13:40 &lt;demory&gt; mele, here's the website we're working on: http://joyrideit.com/ 
  * 13:41 &lt;demory&gt; note it's not actually launched to the public yet, so the "download from the app store" etc isn't actually working yet 
  * 13:41 &lt;mele&gt; Awesome, thanks. I'm really impatient for it if you can't tell\
  * 13:41 &lt;mele&gt; :)
  * 13:41 &lt;FrankP&gt; I'm starting to work on a text version tripplanner replacement for TriMet.  Been looking into translations in Pyramid (python webapp framework), an again, gettext/po files are the way to go.  BTW, trimet is interested in Spanish & English initially.
  * 13:42 &lt;FrankP&gt; Two other things: 1) we have an otp install in Australia (see the demo page).  2) anyone know if the code for http://9292.nl/en  is oss? 
  * 13:42 &lt;skywave&gt; frankp let me answer that second one:
  * 13:42 &lt;skywave&gt; good joke
  * 13:43 &lt;skywave&gt; They're probably the main movement against open transit  data in the Netherlands :)
  * 13:44 &lt;FrankP&gt; skywave, so that's not your site?
  * 13:44 &lt;skywave&gt; No
  * 13:44 -!- atogle [textual@nat/openplans.org/x-vqpdkthfjlvmkjra] has joined #opentripplanner
  * 13:44 &lt;skywave&gt; 9292.nl is set up by Dutch transit agencies, founded in 1992. The website only recently got upgraded
  * 13:45 &lt;abyrd&gt; After some long run times on the Sandy service analyst run, I parallelized the analyst batch processor.
  * 13:45 &lt;abyrd&gt; Now I'm tring out different search strategies that do not use the street network for transfers.
  * 13:46 &lt;FrankP&gt; skywave...thanks for the info (I must have mis-read some of your project updates ... was thinking that was the new site powered by OTP)
  * 13:47 &lt;skywave&gt; btw 9292.nl isn't running on opentripplanner.nl, it uses propietary software made by HP. You're probably referring to filewissel.nl
  * 13:47 &lt;skywave&gt; not HP, but T2
  * 13:48 &lt;FrankP&gt; So filewissel.nl is using OTP?
  * 13:48 &lt;skywave&gt; yes
  * 13:49 &lt;FrankP&gt; Any plans to open source that code (if not already)?
  * 13:51 &lt;skywave&gt; The frontend website is not my code. Not sure if there are immediate plans to release it, it might also be bit to specific for Dutch situation as the OTP itineraries are updated with information from the real-time planner of the railway agency (platforms at least).
  * 13:54 -!- mattyohe is now known as trangtrun
  * 13:54 &lt;demory&gt; FrankP thanks for the heads-up about Australia -- I'll update the map at otp.com
  * 13:54 -!- trangtrun is now known as mattyohe
  * 13:55 &lt;demory&gt; ok, anything else for today's check-in?
  * 13:55 &lt;FrankP&gt; demory, pretty exciting ... every continent except Antarctic
  * 13:55 &lt;FrankP&gt; (and South America ?)
  * 13:56 &lt;demory&gt; yeah, i don't know of any there. wonder if any SA cities even have GTFS..
  * 13:57 &lt;mele&gt; wasn't there someone on the list thinking about setting one up in Santiago?
  * 13:57 &lt;FrankP&gt; A year or so back, there were some folks from Brazil (San Paulo maybe) talking on the forums.
  * 13:59 &lt;demory&gt; well, still, 5 continents isn't bad!
  * 13:59 &lt;demory&gt; and surely we'll have one in S America eventually
  * 14:01 &lt;FrankP&gt; https://groups.google.com/forum/?fromgroups=#!topic/opentripplanner-dev/GleFMP3oOos 
  * 14:03 &lt;demory&gt; alright, anything else?
  * 14:04 &lt;FrankP&gt; I'm on vacation for the next two weeks (so see you after Thanksgiving)
  * 14:05 &lt;FrankP&gt; (On vacation as of next Wednesday)
  * 14:05 &lt;demory&gt; ok, have a good time!
  * 14:06 &lt;FrankP&gt; thanks...have a good Thanksgiving
  * 14:06 &lt;mele&gt; I'll be gone for about that time too, will return with crazy stories about Japanese transit systems
  * 14:07 -!- mele [d819d1f1@gateway/web/freenode/ip.216.25.209.241] has quit [Quit: Page closed]
  * 14:08 &lt;demory&gt; sounds fun. ok, I guess the rest of us will still do a chat next Thurs (the 15th), but we won't have one T-giving itself obviously
  * 14:08 &lt;demory&gt; so, have a good week / vacation everyone