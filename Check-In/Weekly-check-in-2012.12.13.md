  * 13:31 &lt;novalis_dt&gt; Good afternoon.  Is everyone here?
  * 13:31 &lt;demory&gt; hey
  * 13:32 &lt;mele&gt; looks like everybody except maybe andrew?
  * 13:32 &lt;demory&gt; look like most of us are.. not sure if abyrd is joining
  * 13:32 &lt;novalis_dt&gt; I've been taking a few days off to put the finishing touches on the Museum of Math's puzzle hunt, so not much to report.  I did want to ask FrankP about the issue with JSMin
  * 13:33 &lt;novalis_dt&gt; I did a git bisect, and it's been happening for a while (unless I'm confused)
  * 13:34 &lt;novalis_dt&gt; And it doesn't seem to affect things inside Eclipse.
  * 13:36 &lt;novalis_dt&gt; FrankP, any ideas?  The error message is, of course, completely useless.
  * 13:36 &lt;FrankP&gt; That issue has been there since we upgraded to OL 2.12 ... no answer but the brute force answer of not minimizing things into a lib.js (not sure who ever used that ... think I just added it once to mvn, but never used the resulting .js).  As long as we have an otp-min.js for the core OTP javascript code, we're good.
  * 13:37 &lt;novalis_dt&gt; So we should remove that from maven?
  * 13:37 &lt;novalis_dt&gt; Because it seems to be totally breaking the build.
  * 13:38 &lt;FrankP&gt; Yes, remove the lib that minimized OpenLayers and Ext into a single .js --  That's different than otp-min.js, which is needed used by the print.html ... last I saw, that worked and minimized fine (that was a few months back)
  * 13:39 -!- abyrd [~abyrd@AMontsouris-652-1-89-116.w92-163.abo.wanadoo.fr] has joined #opentripplanner
  * 13:39  * novalis_dt tests it
  * 13:39 &lt;abyrd&gt; hi everyone
  * 13:40 &lt;abyrd&gt; sorry to miss the beginning of the check-in
  * 13:40 &lt;novalis_dt&gt; We were juts discussing the js-min issue
  * 13:42 -!- shaunmcdonald [~shaunmcdo@5e0c28b6.bb.sky.com] has quit [Quit: shaunmcdonald]
  * 13:42 &lt;novalis_dt&gt; Well, that seems to work
  * 13:42 &lt;novalis_dt&gt; I'll apply it ...
  * 13:42 &lt;demory&gt; cool
  * 13:42 &lt;demory&gt; my update -- still focused on the new UI and the calltaker module in particular. will be pushing another round of updates to the TriMet demo later today
  * 13:43 -!- githubbot [~githubbot@sh3.rs.github.com] has joined #opentripplanner
  * 13:43 -githubbot:#opentripplanner- [OpenTripPlanner] novalis pushed 2 new commits to master: https://github.com/openplans/OpenTripPlanner/compare/edb40ca69082...5baa9eb51d15 
  * 13:43 -githubbot:#opentripplanner- OpenTripPlanner/master 26530b8 novalis: do not recompute walk distance
  * 13:43 -githubbot:#opentripplanner- OpenTripPlanner/master 5baa9eb novalis: do not minify libs (reported by Tan Nguyen)
  * 13:43 -!- githubbot [~githubbot@sh3.rs.github.com] has left #opentripplanner
  * 13:44 &lt;demory&gt; FrankP et al, I assume you saw the update I sent late last week. let me know if you have any feedback
  * 13:45 &lt;grant_h&gt; demory: I met with the call-takers yesterday and shared the demo gathered feedback from them so I'll have that for you in the next day or two
  * 13:45 &lt;demory&gt; grant_h, great, thanks
  * 13:45 -!- shaunmcdonald [~shaunmcdo@5e0c28b6.bb.sky.com] has joined #opentripplanner
  * 13:47 &lt;novalis_dt&gt; abyrd, anything new with you?
  * 13:49 &lt;novalis_dt&gt; Or, does anyone have anything else?
  * 13:50 &lt;demory&gt; nothing here
  * 13:52 &lt;novalis_dt&gt; OK, then let's talk next week!
  * 13:52 &lt;FrankP&gt; Sounds good...