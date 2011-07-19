A lot of these ideas are big projects where a simple beginning would be a big help.  We highly recommend that you implement by feature.  Break down the task into very small features. Start with the first feature, adding only as much code as is necessary to accomplish it.  Complete the feature to a fully usable state before moving on to the next feature.  That's what we try to do.



==Geocoding==

We need a high-quality way to go from an address to a latitude/longitude (or, in the case of multiple entrances, multiple latitude/longitudes).  A good base for this is [Geocoder::US](http://github.com/geocommons/geocoder), a Ruby geocoder.  The initial project would be to get Geocoder::US running on JRuby.  There are a few directions to go from there.  One useful task would be generalizing the database from just SQLite to also support PostGIS.  



Another would be supporting plot-level data and points of interest.  Presently, Geocoder::US is designed to just interpolate address ranges.  But some cities, such as Portland, have address geographic data down to the individual plot, which would provide much more accurate geocoding.  Points of interest are non-address locations, such as landmarks ("The Empire State Building") or neighborhoods ("Fort Greene, Brooklyn").  



Finally, it would be useful to provide multiple matches for addresses, especially for cases where the correct match has low certainty.



==Integrating real-time AVL and system error/delay information==



We would like to be able to plan routes that take into account the most up-to-date data about vehicle locations -- and even perhaps send push notifications with revised trip plans if planned trips become infeasible.  This is a gigantic project, but smaller bits of it are feasible for a summer project.



First, for cities that have delay information on the web, a button could be displayed next to each trip segment linking to the agency's page for that trip or route.  For cities that have realtime APIs, when trips are planned for the near future, OTP could check each trip segment (caching the results) and display delay information.  The next step would be not only displaying the information, but integrating it into trip planning.   



==Integrating historical AVL or other historical on-time information==



Another way to use vehicle location information would be to use historical data to better predict arrival times.  This would first entail obtaining that data -- perhaps some agencies have it available already?  



One starting point would simply be to label generated routes with their likelihood of arriving on time, and a confidence interval if available.   Once routes are labeled, routing arrival times can be adjusted to reflect expected delays.



==Implementing highway networks==



Highway networks or other well-understood optimizations could make routing on large networks much faster.  [Schultes's Ph.D dissertation](http://algo2.iti.kit.edu/schultes/hwy/schultes_diss.pdf) provides an excellent review of the literature, before introducing a new optimization method for making routing faster.  OTP is presently only tested on small street networks, but we hope to eventually scale to plan trips across the US or Europe.  



==Accessibility for the blind==



How can we make it easier for blind and vision-impaired people to navigate transit?



This is a somewhat exploratory project



==Making slippy maps work on mobile browsers==





==A transit version of the FivePoints bike triangle with walk distance /  total trip time / wait time as the corners==



==Frequency-based routing==



using [hyperpaths](http://w3.uniroma1.it/guido.gentile/Pubblicazioni/53%20DynHypStopModel%20(MTITS2009).pdf).



==Analytics==



 What trips are being planned? What areas are underserved?



Interested in any of these?  Have other ideas?  Drop by our IRC channel during US EST daytime, or catch us on the mailing list.