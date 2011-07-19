## Project ideas

This page contains a list of ideas for OTP-related work that is not presently included in the roadmap. 

### Geocoding

We need a high-quality way to go from an address to a latitude/longitude (or, in the case of multiple entrances, multiple latitude/longitudes).  A good base for this is [Geocoder::US](http://github.com/geocommons/geocoder), a Ruby geocoder.  The initial project would be to get Geocoder::US running on JRuby.  There are a few directions to go from there.  One useful task would be generalizing the database from just SQLite to also support PostGIS.  



Another would be supporting plot-level data and points of interest.  Presently, Geocoder::US is designed to just interpolate address ranges.  But some cities, such as Portland, have address geographic data down to the individual plot, which would provide much more accurate geocoding.  Points of interest are non-address locations, such as landmarks ("The Empire State Building") or neighborhoods ("Fort Greene, Brooklyn").  



Finally, it would be useful to provide multiple matches for addresses, especially for cases where the correct match has low certainty.

### Integrating real-time AVL and system error/delay information

We would like to be able to plan routes that take into account the most up-to-date data about vehicle locations -- and even perhaps send push notifications with revised trip plans if planned trips become infeasible.  This is a gigantic project, but smaller bits of it are feasible for a summer project.



Its probably a good idea to pick one or two cities as sources of realtime information, since there are few standards in this area.

### Integrating historical AVL or other historical on-time information

Is the number 5 bus always late?  Or maybe it's only late when it rains?  Let's just work that into our planning.

### Further

 * Implementing highway networks or other high-end optimizations

 * Accessibility for the blind.  How can we make it easier for blind and vision-impaired people to navigate transit?

 * Making slippy maps work on mobile browsers

 * A transit version of the FivePoints bike triangle with walk distance /  total trip time / wait time as the corners

 * Frequency-based routing, using [hyperpaths](http://w3.uniroma1.it/guido.gentile/Pubblicazioni/53%20DynHypStopModel%20(MTITS2009).pdf).

 * Analytics.  What trips are being planned? What areas are underserved?



Interested in any of these?  Have other ideas?  Drop by our IRC channel during US EST daytime, or catch us on the mailing list.