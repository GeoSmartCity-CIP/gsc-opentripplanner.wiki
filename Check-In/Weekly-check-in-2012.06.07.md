  * &lt;demory&gt; hello everyone
  * &lt;demory&gt; looks like we're mostly here, let's get started
  * &lt;demory&gt; my check-in: getting ready to finally launch new OTP site; should be live tomorrow. You can still see it in launch-ready form at http://otp.dev.openplans.org/
  * &lt;demory&gt; Also, upgraded Deployer to 0.7.6 and making some workflow enhancements to help automate the graph-rebuilding process when upgrading existing deployments
  * &lt;mele&gt; looks great
  * * grant_h (d819d2ca@gateway/web/freenode/ip.216.25.210.202) has joined #opentripplanner
  * &lt;demory&gt; thanks!
  * &lt;FrankP&gt; Working on map tiles here using OSM.  OTP-wise, I'm curious about the snapping issue for bike routing (talked briefly yesterday, but not sure if there's a path forward ... for my part, I can file a ticket if needed).
  * &lt;novalis_&gt; FrankP, a ticket wouldn't hurt
  * &lt;FrankP&gt; sounds good...will do.
  * &lt;novalis_&gt; I do intend to look into it, but I have been pulled off onto another project for a bit
  * &lt;novalis_&gt; I've also fixed a few other bugs over the past week
  * &lt;FrankP&gt; np.  this is medium priority for us (both are Bibi's favorite demo trips for elevation, so she pointed it out)
  * &lt;novalis_&gt; demory, do we want a link to some of the blog posts we have written about OTP?  There's James's post, and mine: http://openplans.org/2012/06/04/b-roll-david-solves-the-plaza-problem-with-help-from-de-berg-and-matt-conway/
  * &lt;kpw&gt; demory, novalis_dt: i think we should cross post those
  * &lt;kpw&gt; they're great posts
  * &lt;kpw&gt; and will be of interest to folks coming to the site
  * &lt;demory&gt; yeah, i like that idea
  * &lt;FrankP&gt; novalis_, is that the back of Nick B-S's head in the graphics for the b-roll blog?
  * &lt;novalis_&gt; Looks like it might be, but I don't recognize that desk
  * &lt;FrankP&gt; (sorry to focus on such trivialities...my OCD kicking in...but agree good to have a link to the blog roll--didn't see that writeup till just now)
  * &lt;novalis_&gt; BTW, Nick B-S is now running this thing called Hacker School -- a 3-month program for people to improve their programming . My wife quit her job as a lawyer, went to hacker school, and is now working as a programmer.
  * &lt;demory&gt; cool!
  * &lt;demory&gt; about the blog - once the new site's live let's talk about timing of some posts, both new and cross-posts -- I have some others I want to write too
  * &lt;novalis_&gt; OK, excellent.
  * &lt;abyrd&gt; I had a protracted fight with Jenkins yesterday and we should now have post-commit build trigger and emails when tests break.
  * &lt;novalis_&gt; Yay!
  * &lt;abyrd&gt; Also evaluating some optimizations for the length-constrained path search for the inference engine.
  * &lt;abyrd&gt; While discussing with him yesterday, on a hunch I asked about the isometric embedding approach I have experimented with in the past. It turns out that it may be equivalent to some of his previous work in finance (!).
  * &lt;novalis_&gt; Whoa.
  * &lt;abyrd&gt; Will be looking into that as well, need to reassure myself sure it's not a horribly complicated way to express the ALT algorithm.
  * &lt;abyrd&gt; Also building and plotting kernel density estimations of OTP response time distributions for the automated profiling framework.
  * &lt;kpw&gt; nice!
  * &lt;abyrd&gt; if you haven't seen a violin plot, check it out: http://1.bp.blogspot.com/_lq_qzMa71Ns/SrJSildeV9I/AAAAAAAAAlw/1z16wN46WZc/s400/violin.png
  * &lt;novalis_&gt; These are what?
  * &lt;abyrd&gt; I want to display a big row of these with commit ids under them
  * &lt;novalis_&gt; (other than cool-looking)
  * &lt;abyrd&gt; estimated probability density of trip planning response time (that's the violin envelope) with quartiles, median, and outliers overlayed.
  * &lt;kpw&gt; that's really cool-do you have otp data for this yet?
  * &lt;novalis_&gt; Neat.
  * &lt;abyrd&gt; yeah I was using it to make sure that transposing the stop time tables did not affect response time
  * &lt;kpw&gt; that's awesome
  * &lt;kpw&gt; somethign we can move into jenkins eventually, right?
  * &lt;kpw&gt; i'd love to see this as part of the build process
  * &lt;demory&gt; abyrd, how are you capturing the OTP response times?
  * &lt;demory&gt; that actually gets into something else I wanted to discuss, which is performance monitoring
  * &lt;abyrd&gt; it would be in the maven build, integration test section, so anytime anyone runs a build it could post a result to the database
  * &lt;abyrd&gt; or it could be standalone
  * &lt;novalis_&gt; I would prefer to have tests done on a consistent platform
  * &lt;novalis_&gt; But it might be nice to be able to run samples across my own machine
  * &lt;abyrd&gt; and to get a reliable distribution we need to run a ton of trips. we don't want to wait an hour for every maven build or tempt people to -DskipTests
  * &lt;novalis_&gt; Maybe an overnight build that runs a dozen or so known-good  commits so that one could have a baseline for one's own dev work
  * &lt;abyrd&gt; we could run all the release tags
  * &lt;novalis_&gt; Yeah, that would be neat
  * &lt;abyrd&gt; I need to get a repeatable set of endpoints in a database though. Have just been using pseudorandom coordinates with gaussian distribution around the center of the city, and too many are in useless places
  * &lt;abyrd&gt; I think it maes more sense to just use vertex density as a proxy for population density
  * &lt;abyrd&gt; I should just make a graphbuilder to spit out a set of coordinates near random streets and save those
  * &lt;novalis_&gt; abyrd, I actually wrote a k-means clustering algorithm
  * &lt;novalis_&gt; Which is based on transit density
  * &lt;novalis_&gt; But we could break it out and generalize it
  * &lt;novalis_&gt; to handle clusters of street density
  * &lt;novalis_&gt; Which might be nice.
  * &lt;abyrd&gt; demory, just sending a request and counting how long until the response comes back. That way it's exercising the API as well.
  * &lt;novalis_&gt; That also automatically gives us a center/periphery metric
  * &lt;demory&gt; abyrd, ok
  * &lt;abyrd&gt; novalis_ saw that for the metadata center response. cool, especially the center-periphery possibility. 
  * &lt;abyrd&gt; but I think to choose the endpoints we can just take the first N street vertices out of a shuffled list.
  * &lt;novalis_&gt; Yeah, that might work too.
  * &lt;abyrd&gt; that way we'll get some non-served areas, but much less than in dense transit-servable areas
  * &lt;abyrd&gt; we want some trips to fail for testing purposes
  * &lt;novalis_&gt; Yep
  * &lt;abyrd&gt; demory, what were your other concerns about performance monitoring
  * &lt;demory&gt; yeah, this gets back to the conversation yesterday about calculating memory requirements -- it would be helpful to have a better idea of the load on the server at any given time
  * &lt;demory&gt; basically, this old ticket I just dug up (assigned to me actually) -- https://github.com/openplans/OpenTripPlanner/issues/164
  * &lt;demory&gt; though in addition to capturing the actual request info, I'd also like to have info like processing time & memory usage
  * &lt;demory&gt; is there a way to calculate how much heap space a single request uses? can we just compare the free memory before and after?
  * &lt;abyrd&gt; not really because part of that is SPT (which is non-compressible) and part of it is trash states in the eden space that will be tossed out
  * &lt;demory&gt; ok
  * &lt;abyrd&gt; I'm not saying no way to measure, just that we can't simply subtract the two values
  * &lt;abyrd&gt; before/after
  * &lt;abyrd&gt; this could be another job for a profiling run, varying heap space
  * &lt;abyrd&gt; in fact I suppose we could do that systematically to each commit we profile
  * &lt;demory&gt; ok. well with or w/o memory tracking, it would still be helpful to be able to track how many requests are coming in
  * &lt;abyrd&gt; that seems like something the servlet container might provide
  * &lt;demory&gt; true
  * &lt;demory&gt; though logging trip plan requests in general is something we've been talking about for a while
  * &lt;demory&gt; so i may try to make some progress on #164 over the next week or so, this seems like a good time for it
  * &lt;demory&gt; and i might be able to re-use some of what kpw did for cibi.me
  * &lt;abyrd&gt; something as simple as a separate log file with query params (especially origin, destination, mode) request time and response time would be very useful to have
  * &lt;abyrd&gt; in fact I want to store the same kind of stuff in the profiling database. maybe these are the same problem.
  * &lt;demory&gt; so you think a log file rather than writing to a database?
  * &lt;abyrd&gt; what if we have a 'profile' parameter in the trip planning API that will return additional information in the reponse, including computation time. that way network latency does not affect our stats if the profiler happens to be running on a different machine than OTP being profiled.
  * &lt;abyrd&gt; the component that captures the computation time figure (within the OTP api webapp presumably) could either glue that additional data into the server response, save it to local log file/db or both
  * &lt;abyrd&gt; so we can get identcal info on "real life" requests and synthetic profiling requests
  * &lt;novalis_&gt; We just have to make sure the profiled server is not running anything else at the time
  * &lt;demory&gt; ok so the data would only be captured to a local file/db if the call to the api has profiling enabled?
  * &lt;abyrd&gt; novalis_, I was planning to run it on the CI server. if we actually triggered it from inside Jenkins with only one build executor, it would prevent any other builds from happening while it was running
  * &lt;novalis_&gt; OK
  * &lt;abyrd&gt; demory, I was thinking it would be an application-context switch
  * &lt;abyrd&gt; to log all incoming requests
  * &lt;demory&gt; ok
  * &lt;demory&gt; that makes sense
  * &lt;novalis_&gt; brb
  * &lt;abyrd&gt; the api query param would be for a remote user who was intentionally fabricating profiling trips
  * &lt;abyrd&gt; and wants the info whether or not the server has it enabled
  * &lt;abyrd&gt; I can't see any harm in reporting the computation time in the api response
  * &lt;demory&gt; got it
  * &lt;abyrd&gt; does this seem like a good way to do it to all of you? what other info would we want to log for later analysis?
  * &lt;abyrd&gt; for profiling and quality control it would be nice to have some kind of high-level summary of the response, to fuzzily observe how many of them change from one version to another
  * &lt;demory&gt; you mentioned the key ones earlier, though if memory usage is doable that could be helpful too
  * &lt;demory&gt; though I don't see why we shouldn't log all the trip query params, in addition to start/end/mode
  * &lt;abyrd&gt; i guess we already have duration, number of tranfers, walk distance, etc. that gives a pretty good indication
  * &lt;abyrd&gt; of the kind of response
  * &lt;demory&gt; oh do you envision logging the response as well as the request?
  * &lt;abyrd&gt; definitely
  * &lt;abyrd&gt; I want them in a database so i can see when commits cause responses to change
  * &lt;demory&gt; right
  * &lt;abyrd&gt; Hmm, i'd really like these two things to merge into one... they seem so related. 
  * &lt;abyrd&gt; I suppose if we assume the OTP being profiled is on the same machine as the profiling request generator that makes it easier.
  * &lt;abyrd&gt; I wonder if the java database API has a CSV / flat file connector
  * &lt;demory&gt; you mean to log the request/response info to a flat file?
  * &lt;abyrd&gt; yeah, in the profiling case we tell it to connect to an existing DBMS and store all the request/result info there
  * &lt;abyrd&gt; in the everyday use case we switch off result fields and connect it to a text file
  * &lt;abyrd&gt; how does that sound?
  * &lt;demory&gt; would we ever want to write directly to a db even in the "everyday use" case?
  * &lt;abyrd&gt; sure, why not
  * &lt;demory&gt; i'm thinking of a high-volume production deployment..
  * &lt;abyrd&gt; then you can just ask the db for some stats on, say, all trips for a particular graph over the last day
  * &lt;demory&gt; but yeah, having the option of just writing to a log file in that case makes sense
  * &lt;abyrd&gt; or to single out all trips that took over 2 sec to respond
  * &lt;abyrd&gt; but if you don't want to mess with a db you just connect the thing to a text file
  * &lt;abyrd&gt; though it's just about as easy to connect it to an sqlite file
  * &lt;demory&gt; right
  * &lt;demory&gt; so all of that would be specified in application-context?
  * &lt;abyrd&gt; then you can use a standard web database frontend to examine the data
  * &lt;abyrd&gt; I think you'd just add a logger module and wire it up 
  * &lt;abyrd&gt; turn on/off profiling mode
  * &lt;abyrd&gt; that's about it I think
  * &lt;abyrd&gt; yes, in app-context
  * &lt;demory&gt; ok, sounds good
  * &lt;demory&gt; so how should we move forward on this? i can take a stab at the logging component, tho prob won't get to it until the weekend or early next week
  * &lt;demory&gt; i need to wrap up some deployer stuff first
  * &lt;abyrd&gt; Yes, if you're interested in working on it do take a stab. I see no rush to get it done this week.
  * &lt;abyrd&gt; Another component would be a result browser
  * &lt;abyrd&gt; web interface that will let you issue queries and draw you violin plots :)
  * &lt;demory&gt; right
  * &lt;abyrd&gt; i think that part can be in Python because there we have scipy to do the kernel estimations and all that
  * &lt;abyrd&gt; and matplotlib
  * &lt;abyrd&gt; third component is endpoint generator and categorizer
  * &lt;abyrd&gt; that would just be run once to get a stable set of trips, but still needs to exist
  * &lt;demory&gt; OK
  * &lt;abyrd&gt; and should be in java (graphbuilder module, why not) to have easy access to internals
  * &lt;demory&gt; well I'll start w/ the basic logging component. have we ever written a db schema for requests/results that could be re-used?
  * &lt;demory&gt; anything from the nelson-nygaard project?
  * &lt;abyrd&gt; NN was just CSV output
  * &lt;demory&gt; ok
  * &lt;abyrd&gt; I made a simple one a while back but it was just a working draft
  * &lt;demory&gt; well if you have that handy it could be a good starting point
  * &lt;demory&gt; not a big deal though.. again, i won't get to this for a couple days anyway
  * &lt;abyrd&gt; https://github.com/abyrd/OTPProfiler/blob/master/resultsdb.py
  * &lt;demory&gt; great, thanks
  * &lt;abyrd&gt; although looking at it now it's near useless,
  * &lt;abyrd&gt; was more of a brainstorm than anything
  * &lt;demory&gt; yeah
  * &lt;demory&gt; i guess i'd want to rewrite this in java anyway
  * &lt;demory&gt; if we'd being doing this from within OTP
  * &lt;abyrd&gt; There is the issue of where the database would be initialized
  * &lt;abyrd&gt; can just be an SQL script right?
  * &lt;demory&gt; yeah, would it be up to the user to init the db before starting OTP?
  * &lt;abyrd&gt; the alternative is setting up otp with rights to create/drop tables on your dbms which is probably not better
  * &lt;abyrd&gt; in the case that it's a flat file output we would only be writing so I assume there is no setup
  * &lt;abyrd&gt; only people doing serious deployments would have to mess with initializing a database
  * &lt;demory&gt; that makes sense
  * &lt;abyrd&gt; though it would be pretty cool if it would set up an sqlite db for you
  * &lt;abyrd&gt; meaning OTP would create the tables if the file did not exist
  * &lt;demory&gt; well could we have an sql script that could either be used by an admin to set up the db themselves, or by OTP for sqlite?
  * &lt;abyrd&gt; i think so. we could shoot for really generic SQL that doesn't use any vendor-specific extensions
  * &lt;abyrd&gt; just a table schema
  * &lt;demory&gt; right
  * &lt;abyrd&gt; though we would want to index some columns
  * &lt;abyrd&gt; the browser could do that
  * &lt;abyrd&gt; no, i guess the browser should only have read perms
  * * bdiu has quit (Remote host closed the connection)
  * &lt;abyrd&gt; OK I need to run. Will save the chat for reference. I guess the result browser and pseudorandom endpoint generator are my parts of this.
  * &lt;demory&gt; yeah me too
  * &lt;demory&gt; i'll post this as an extended part of the check in
