[[PageOutline]([PageOutline)]

# Setting up the system map (EXPERIMENTAL)

The system map is an experimental module. The api and implementation are in flux. Use at your own risk.



That being said, here are some instructions for getting up and running with the system map. There are a number of moving parts, and there may be different ways to set up particular steps. This page lists one particular way to get everything set up.

## Tripplanner install

First, you'll need to have the open trip planner itself up and running. You can find information on how to get up and running here:

 * GettingStartedEclipse

 * GettingStartedMaven

## Geoserver

The system map also requires geoserver to be set up. Well technically, it just requires a wms server that returns custom responses, but it has been tested with geoserver.



You can install geoserver however you'd like. You can download a .war file and stick it in tomcat, the latest release and run it manually, or you can install from source.



http://geoserver.org/

### Geoserver data

Once geoserver is installed, the gtfs data must be made available to geoserver. One way is to use [gtfsdb](http://gtfsdb.com)