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
* triangleTimeFactor: used with TRIANGLE optimize option, values are decimal between 0 and 1
* triangleSlopeFactor: used with TRIANGLE optimize option, values are decimal between 0 and 1
* triangleSafetyFactor: used with TRIANGLE optimize option, values are decimal between 0 and 1
* co2Produced: co2 produced value estimated for personal car

Specific examples are:

1) Transit request

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.44716504695963%2C22.248644828796383&toPlace=60.448837193855205%2C22.261347770690918&time=12%3A29pm&date=11-01-2015&mode=TRANSIT%2CWALK&maxWalkDistance=750&wheelchair=false&locale=it

2) Only bus

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.460095486094474%2C22.26602554321289&toPlace=60.45738708058902%2C22.293319702148438&time=12%3A39pm&date=11-01-2015&mode=BUSISH%2CWALK&maxWalkDistance=804.672&wheelchair=false&locale=en

3) Only train

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.460095486094474%2C22.26602554321289&toPlace=60.45738708058902%2C22.293319702148438&time=12%3A39pm&date=11-01-2015&mode=TRAINISH%2CWALK&maxWalkDistance=804.672&wheelchair=false&locale=en

4) Only bicicle with triangle type optimization

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.460095486094474%2C22.26602554321289&toPlace=60.45738708058902%2C22.293319702148438&time=12%3A39pm&date=11-01-2015&mode=BICYCLE&maxWalkDistance=804.672&wheelchair=false&optimize=TRIANGLE&triangleTimeFactor=0.5185185185185185&triangleSlopeFactor=0.27281575569572&triangleSafetyFactor=0.20866572578576154&locale=en

5) Bicicle and transit

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.460095486094474%2C22.26602554321289&toPlace=60.45738708058902%2C22.293319702148438&time=12%3A39pm&date=11-01-2015&mode=TRANSIT%2CBICYCLE&maxWalkDistance=804.672&wheelchair=false&optimize=TRIANGLE&triangleTimeFactor=0.5185185185185185&triangleSlopeFactor=0.27281575569572&triangleSafetyFactor=0.20866572578576154&locale=en

6) Walk only

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.44655119928639%2C22.252120971679688&toPlace=60.455017040451025%2C22.276153564453125&time=12%3A43pm&date=11-01-2015&mode=WALK&maxWalkDistance=804.672&wheelchair=false&locale=en

7) Car only 

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.44655119928639%2C22.252120971679688&toPlace=60.455017040451025%2C22.276153564453125&time=12%3A43pm&date=11-01-2015&mode=CAR&maxWalkDistance=804.672&co2Produced=56&locale=en

8) Park and ride

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.44655119928639%2C22.252120971679688&toPlace=60.455017040451025%2C22.276153564453125&time=12%3A43pm&date=11-01-2015&mode=CAR_PARK%2CWALK%2CTRANSIT&maxWalkDistance=804.672&co2Produced=56&locale=en

9) Kiss and ride

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.44655119928639%2C22.252120971679688&toPlace=60.455017040451025%2C22.276153564453125&time=12%3A43pm&date=11-01-2015&mode=CAR%2CWALK%2CTRANSIT&maxWalkDistance=804.672&co2Produced=56&locale=en

10) Bike and ride

http://hub.geosmartcity.eu/otp/routers/default/plan?fromPlace=60.45268915408915%2C22.263708114624023&toPlace=60.44949332924935%2C22.260103225708008&time=12%3A47pm&date=11-01-2015&mode=BICYCLE_PARK%2CWALK%2CTRANSIT&maxWalkDistance=804.672&wheelchair=true&optimize=TRIANGLE&triangleTimeFactor=0.4444444444444444&triangleSlopeFactor=0.2777777777777778&triangleSafetyFactor=0.2777777777777778&locale=en

