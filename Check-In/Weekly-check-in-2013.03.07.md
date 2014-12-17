  * 13:29 &lt;mattwigway&gt; abyrd, is there a copy of the TRB poster online somewhere I could direct folks to?
  * 13:31 &lt;demory&gt; mattwigway, not sure if abyrd is actually on right now. but the poster is available here: https://dl.dropbox.com/u/47653029/analyst_poster_hires.pdf 
  * 13:31 &lt;abyrd&gt; thanks for posting the link demory , I was just looking for it
  * 13:31 &lt;demory&gt; oh, you are on. hi!
  * 13:32 &lt;mattwigway&gt; thanks!
  * 13:32 &lt;abyrd&gt; yep, I am around, I just might not be able to stay for the whole duration
  * 13:32 &lt;demory&gt; sure
  * 13:33 &lt;demory&gt; so, hi everyone. long time no chat!
  * 13:33 &lt;demory&gt; should we do a quick check in?
  * 13:33 &lt;demory&gt; FrankP grant_h, as I mentioned over email I'm doing work on the TriMet modules again
  * 13:34 &lt;abyrd&gt; and I'm setting aside the time to work on the routing problems
  * 13:34 &lt;demory&gt; one thing I'm working on now is enabling geocoding in the new UI modules
  * 13:34 &lt;FrankP&gt; hey David...hi guys...working on a text version of the planner.  Mele got another job.   Grant and I were testing latest version of the code, and have a few bugs we think, including the 985 one that's still pending.
  * 13:35 &lt;mattwigway&gt; I pushed a bunch of fixes for car routing.
  * 13:36 &lt;demory&gt; FrankP, you mean 945?
  * 13:36 &lt;FrankP&gt; right...945
  * 13:36 &lt;demory&gt; yeah, that's one abyrd is looking at
  * 13:36 &lt;mattwigway&gt; also, have there been any academic papers written about OTP?
  * 13:36 &lt;FrankP&gt; Grant's going to file some more soon...
  * 13:36 &lt;abyrd&gt; mattwigway, yes there have
  * 13:37 &lt;abyrd&gt; but the references I have are getting a bit old, there might be more recent ones
  * 13:39 &lt;demory&gt; FrankP grant_h, Bibiana sent me a couple emails w/ several other weird routing issues, which I forwarded to Andrew. I'll also fwd to you two so you know what we're looking at
  * 13:39 &lt;demory&gt; we should get all those in the issue tracker for ease of reference
  * 13:40 &lt;abyrd&gt; mattwigway,  try McGurrin and Greczner - Performance Metrics: Calculating Accessibility Using Open Source Software and Open Data
  * 13:41 &lt;FrankP&gt; agreed...easier to use an issue number (even if I add 40 to that number)
  * 13:41 &lt;abyrd&gt; yes, I've got the full list of strange routes
  * 13:41 &lt;abyrd&gt; who is going to add the issues, should I just do it as I reproduce them?
  * 13:42 &lt;mattwigway&gt; thanks,
  * 13:43 &lt;demory&gt; abyrd, sure (re you adding issues as you reproduce them)
  * 13:44 &lt;abyrd&gt; ok noted
  * 13:45 &lt;demory&gt; On the UI side, one thing I'm working on now is geocoder integration w/ the new modules. FrankP, I assume http://maps.trimet.org/geocoder/geocode is the correct service to use? 
  * 13:45 &lt;FrankP&gt; demory...yes, that's production.
  * 13:46 &lt;FrankP&gt; and if you need to use a test system for stress testing -- http://maps5.trimet.org/geocoder/geocode 
  * 13:46 &lt;demory&gt; Ok. I'm running into cross-domain request issues given that I'm not developing/testing within trimet.org. I gather it is not set up for jsonp requests?
  * 13:47 &lt;FrankP&gt; No probably not.
  * 13:49 &lt;demory&gt; Well, that won't be an issue one you deploy this on your end. But it makes dev/testing a little tricky. I may just use a public service like geocoder.us for testing the UI, and you can switch that out once you deploy it internally
  * 13:50 &lt;demory&gt; It's just one property in a config file you'd need to change
  * 13:50 &lt;FrankP&gt; I'll look to adding a callback method.  You have a certain name you'd like for the method?  Or should I take in a parameter for the name of the callback (anyone know if that causes a XSS vulnerability?
  * 13:51 -!- mattwigway [~mattwigwa@169-231-127-42.wireless.ucsb.edu] has quit [Ping timeout: 250 seconds]
  * 13:54 -!- mattwigway [~mattwigwa@169-231-127-42.wireless.ucsb.edu] has joined #opentripplanner
  * 13:54 &lt;demory&gt; FrankP, I'm using JQuery for the ajax calls, which defaults to a callback paramater
  * 13:55 &lt;FrankP&gt; okay...I'll do the param (jQuery can't be wrong :0), and let you know...searching for the geocoder code as we speak...
  * 13:56 &lt;demory&gt; great, thanks
  * 13:57 &lt;demory&gt; ok, anything else we should discuss today?
  * 13:58 &lt;mattwigway&gt; FrankP, you could also add Access-Control-Allow-Origin: * to allow cross-domain access (we did this on the classic trip planner)
  * 13:59 &lt;FrankP&gt; and with that Matt, you don't need to wrap the response?
  * 13:59 &lt;demory&gt; that's true. maybe just do that for the test instance if you don't want to expose the public one
  * 13:59 &lt;FrankP&gt; Yeah, I'll change maps5 later today, and send you an email David.
  * 14:00 &lt;demory&gt; ok, great
  * 14:03 &lt;grant_h&gt; hey guys, sorry, had a phone call I had to take, abyrd I can ticket the issues if you'd rather not, but may not have chance to till early next week if that's alright
  * 14:05 -!- mattwigway [~mattwigwa@169-231-127-42.wireless.ucsb.edu] has quit [Ping timeout: 250 seconds]
  * 14:06 &lt;demory&gt; grant_h, thanks. abyrd may have stepped off already but i'll pass that along next time i talk to him
  * 14:06 &lt;demory&gt; alright, anything else?
  * 14:07 &lt;grant_h&gt; glad things are back up and running with OTP!
  * 14:08 &lt;demory&gt; yep! us too
  * 14:08 &lt;FrankP&gt; nope...expect an email/chat in an hour or so re Access-Control-Allow-Origin: *
  * 14:08 &lt;demory&gt; ok, let's stay in touch by email, etc.