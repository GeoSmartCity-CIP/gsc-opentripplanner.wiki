**NOTE:** this is a recent change and the information applies to the master branch (i.e. the version of OTP whose modules are named otp-* rather than opentripplanner-*) not the stable branch.

OTP is moving away from using Spring to wire together and configure its components. In multi-graph operation, rather than one big XML file for the entire server with nested elements configuring each individual graph, we have moved some of the graph- or router-specific information to simple properties files that are stored alongside the graph in the same directory.

Currently this method is used to configure long-running "graph updater" threads, which pull in information of various kinds (rental bicycle counts, real-time vehicle position updates) in various ways (HTTP polling, streaming over websockets).

## Bicycle rental updaters
Create a file Graph.properties in the same directory as the Graph.obj to which the updates apply. The contents of Graph.properties would look like:

```
# bike connector City Bikes
bike1.type = bike-rental
bike1.frequencySec = 300
bike1.sourceType = city-bikes
bike1.url = { City Bikes API URL here }
```

To add a second bike rental organization associated to the same graph, follow the same pattern, but use a different prefix in place of 'bike1'.

## GTFS-RT incremental over a websocket
This type of endpoint is provided by One Bus Away. It provides streaming, incremental GTFS-RT rather than a single large file.

```
mywebsocket.type = websocket-stop-time-updater
mywebsocket.defaultAgencyId = <your agency>
mywebsocket.url = ws://localhost:8088/tripUpdates
```

## Polling for GTFS-RT trip (stop time) updates

```
rt.type = stop-time-updater 
rt.frequencySec = 60 
rt.source.type = gtfs-http 
rt.source.url = http://domain.tld/stop-times 
rt.source.defaultAgencyId = TA1 
```

## Polling for GTFS-RT alerts
[is this still valid?]

```
alerts.type = real-time-alerts 
alerts.frequencySec = 120 
alerts.source.url = http://domain.tld/alerts 
alerts.source.earlyStartSec = 3600 
alerts.source.defaultAgencyId = TA1 
```
