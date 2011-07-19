[[PageOutline]([PageOutline)]

# Setting up the system map (EXPERIMENTAL)

The system map is an experimental module. The api and implementation are in flux. Use at your own risk.



That being said, here are some instructions for getting up and running with the system map. There are a number of moving parts, and there may be different ways to set up particular steps. This page lists one way to get everything set up.

## Tripplanner install

First, you'll need to have the open trip planner itself up and running. You can find information on how to get up and running here:

 * GettingStartedEclipse

 * GettingStartedMaven

## Geoserver

The system map also requires geoserver to be set up. Well technically, it just requires a wms server that returns custom responses, but it has been tested with geoserver.



You can install geoserver however you'd like. You can download a .war file and stick it in tomcat, the latest release and run it manually, or you can install from source.



http://geoserver.org/

### Load gtfs data

Once geoserver is installed, the gtfs data must be made available to geoserver. One way is to use [gtfsdb](http://gtfsdb.com) to store the data in postgis.



When it's in the database, add a postgis store under a new workspace. Then add layers for the routes and stops. You'll need the names of the layers and the geoserver url at a later step, when the config.js in webapp is configured. If you want to take advantage of highlighting stops and routes the user interacted with, you should create 2 more layers which also point to the routes and stops data.

### Data dir modifications

Before getting into what these data modifications are, a little background as to the reason for them. Since the data will be served as wms, when the user interacts with the map, a wms getfeatureinfo request is sent to the server. In a straight geoserver environment, geoserver will respond back with some html if the user interacted with a feature. In our environment, the request will first go to the api extended. The api extended will then pass the request over to geoserver, which will respond back with the ids of the features, if any, that were requested. The extended api will then look up the appropriate gtfs information for the response, and pass that back to the client. There are other strategies for this as well. A custom geoserver extension could have geoserver look up this information, and return the appropriate response directly.



So what needs to be customized is geoserver's response back to the extended api. Geoserver uses [freemarker](http://geoserver.org/display/GEOSDOC/Freemarker+templates) templates to customize the response. Here are the steps required for these customizations:

 * In your data dir, find your workspace, and the layers in this workspace

 * For each layer, you'll need to add three freemarker template files:

 * header.ftl - empty file

 * footer.ftl - empty file

 * content.ftl - <#list features as feature> ${feature.fid} </#list>

## Configuring the opentripplanner-api-extended

Find the configuration file for the extended api: opentripplanner-api-extended/src/main/resources/org/opentripplanner/api/extended . Edit the path to the gtfs file, and specify the base wms url for geoserver. This is the url that the extended api will use when forwarding the wms requests to geoserver, so it should represent how the machine running the api-extended will access the machine running geoserver (it can be an internal ip address).

