OpenTripPlanner provides a range of passenger information and transportation network analysis features using our infrastructure for finding itineraries combining transit, pedestrian, bike, and car segments.

To launch the OTP planning service, we need to call a rest service with specific parameters. For example:

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.44633952498552%2C22.254438400268555&toPlace=60.44985313980648%2C22.264351844787594&time=5%3A50pm&date=12-17-2015&mode=TRANSIT%2CWALK&maxWalkDistance=750&wheel

There are different parameters needed:
* fromPlace: start point of trip
* toPlace: end point of trip
* time: start time of search. Is useful to configure specific search in different time of day
* date: date time of search
* mode: a core parameter of OTP planning service. Give to user different modal options, TRANSIT, WALK, TRAINISH, BICYCLE, BICYCLE_PARK, CAR, CAR_PARK
* maxWalkDistance: max walk distance, will be excluded plain with walk distance longer than this value
* wheel: true if we want only plain with wheel access
* bannedRoutes: use this option to remove a specific route from the search
* preferredRoutes: use this option to give a route preference
* otherThanPreferredRoutesPenalty: used with preferredRoutes, add a penalty to other route founded
* optimize: another core parameter. Give to use different optimize options, QUICK, SAFE, GREENWAYS, TRIANGLE
* triangleTimeFactor: used with TRIANGLE optimize option, values are decimal between 0 and 1, 
* triangleSlopeFactor: used with TRIANGLE optimize option, values are decimal between 0 and 1,
* triangleSafetyFactor: used with TRIANGLE optimize option, values are decimal between 0 and 1, 
* co2Produced: co2 produced value estimated for personal car
