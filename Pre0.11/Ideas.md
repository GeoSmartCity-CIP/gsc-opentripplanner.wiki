
## Geocoding

We need a high-quality way to go from an address to a latitude/longitude (or, in the case of multiple entrances, multiple latitude/longitudes).  A good base for this is [Geocoder::US](http://github.com/geocommons/geocoder), a Ruby geocoder.  The initial project would be to get Geocoder::US running on JRuby.  There are a few directions to go from there.  One useful task would be generalizing the database from just SQLite to also support PostGIS.  

Another would be supporting plot-level data and points of interest.  Presently, Geocoder::US is designed to just interpolate address ranges.  But some cities, such as Portland, have address geographic data down to the individual plot, which would provide much more accurate geocoding.  Points of interest are non-address locations, such as landmarks ("The Empire State Building") or neighborhoods ("Fort Greene, Brooklyn").  

Finally, it would be useful to provide multiple matches for addresses, especially for cases where the correct match has low certainty.


## Integrating historical AVL or other historical on-time information

Another way to use vehicle location information would be to use historical data to better predict arrival times.  Trimet, at least, has this data available on request.
One starting point would simply be to label generated routes with their likelihood of arriving on time, and a confidence interval if available.   Once routes are labeled, routing arrival times can be adjusted to reflect expected delays.


## Accessibility for the blind

How can we make it easier for blind and vision-impaired people to navigate transit?

This is a somewhat exploratory project.  The first steps are straightforward: test out OpenTripPlanner using standard screenreaders, and fix what doesn't work.  It would also be useful to develop a testing procedure that ensures that we don't reintroduce accessibility bugs of this kind in the future.  Finally, if you have innovative ideas about accessibility, please let us know.


## Better wheelchair and movement-impaired accessibility

Right now, all we do is check accessibility of stops, trips, and streets by slope.  We would like to do a lot more.  Tickets #200, #201, and #202 describe the work that needs to be done.


## Frequency-based routing

This is another implement-the-research project.  Imagine that you have two trains that run along the same trunk line, alternating.  Each has a frequency of four minutes, but users traveling on that trunk are insensitive to which train they take.  So the effective frequency of the line is every two minutes.  The trick to implementing this is using [hyperpaths](http://w3.uniroma1.it/guido.gentile/Pubblicazioni/53%20DynHypStopModel%20(MTITS2009).pdf).  The passenger's position should be modeled as a superposition of positions along the various lines.  Some work must be done here to present reasonable trips -- David Turner used to use an extremely [complex hyperpath](http://maps.google.com/maps?f=d&source=s_d&saddr=garfield+pl+at+5th+ave&daddr=349+w+12th+st&hl=en&geocode=FSqlbAIdsSCX-ylbq4kVAFvCiTGKQ0CpBz5SYw%3BFcqbbQIdwLyW-ymx1rC56lnCiTGvU0pyxxoZtA&mra=ls&dirflg=r&ttype=dep&date=03%2F16%2F10&time=3:37pm&noexp=0&noal=0&sort=&sll=40.70337,-73.99869&sspn=0.091485,0.142136&ie=UTF8&ll=40.707189,-73.993092&spn=0.09148,0.142136&z=13&start=2) ("M/R to the D/N if there or B/Q at DeKalb otherwise; if Q/N, L; if B/D, A/C/E") to get to work, but I'm not sure we would want to show that to unsuspecting users.  Maybe you've got a UI that makes that trip easy?
