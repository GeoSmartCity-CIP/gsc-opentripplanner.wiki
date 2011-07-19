[[PageOutline]([PageOutline)]

# Graph Builder

The GraphBuidler is a command line tool for configuring and building the trip planner graph and any other artifacts necessary for trip planning.  The tool takes an XML configuration file that describes what features will be included in the graph and where the graph will be saved.



**NOTE: The GraphBuilder is currently only available in the following svn branch:**



https://svn.opentripplanner.org/branches/bdferris/graph-builder



Make sure you have an up-to-date copy of the source tree, ideally checked out and built in Eclipse.  See GettingStartedEclipse for more details.

# Running the GraphBuilder

The GraphBuilder application is contained in the `onebusaway-graph-builder` module and is run using the following Main Class:



org.opentripplanner.graph_builder.GraphBuilderMain



The main class expects the path to an XML file that defines the recipes for building the graph.  Let's start with a simple example:



<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

       xmlns:context="http://www.springframework.org/schema/context"

       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd

                           http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-2.5.xsd">



    <!-- The path where the graph bundle will be written -->

    <bean id="graphBundle" class="org.opentripplanner.model.GraphBundle">

        <property name="path" value="/tmp/graph-bundle" />

    </bean>



    <!-- Configure the GraphBuilderTask --->

    <bean id="graphBuilderTask" class="org.opentripplanner.graph_builder.GraphBuilderTask">

        <property name="graphBundle" ref="graphBundle" />

        <property name="graphBuilders">

            <list>

                <!-- Include an OpenStreetMap graph builder plugin -->

                <bean class="org.opentripplanner.graph_builder.impl.osm.OpenStreetMapGraphBuilderImpl">

                    <property name="provider">

                        <!-- Use an OSM provider that will automatically download OSM data in a specified region -->

                        <bean class="org.opentripplanner.graph_builder.impl.osm.RegionBasedOpenStreetMapProviderImpl">

                            <property name="regionsSource">

                                <!-- The region to collect OSM data -->

                                <bean class="org.opentripplanner.graph_builder.impl.osm.FixedRegionSourceImpl">

                                    <property name="latFrom" value="47.64231867751335" />

                                    <property name="lonFrom" value="-122.32950210571289" />

                                    <property name="latTo" value="47.66839305008159" />

                                    <property name="lonTo" value="-122.29001998901367" />

                                </bean>

                            </property>

                            <!-- Specify where downloaded OSM data will be cached -->

                            <property name="cacheDirectory" value="/tmp/osm-cache" />

                        </bean>

                    </property>

                </bean>

            </list>

        </property>

    </bean>

</beans>



If the configuration file looks a lot like a [Spring IoC Container configuration file](http://static.springsource.org/spring/docs/2.5.x/reference/), you're right.  We're using Spring to configure the build process, so you can do anything you'd normally do in Spring to manage your configuration.



So what's going on here?  We've configured two beans. The first is a GraphBundle object that determines the directory where the graph will be written.  The second bean is where the bulk of the configuration takes place as we configure the GraphBuildTask bean.  We first pass in a reference to the GraphBundle.  Next, we specify a list of graph builders, which can be any bean that implements:



org.opentripplanner.graph_builder.services.GraphBuilder



OpenTripPlanner includes a number of useful builders by default.  In the example above, we've configured an OpenStreetMap graph builder.  This builder will automatically download OSM data for a configurable region and construct a street network from the resulting data.  The OSM builder has more configurable options, which are described below in the documentation for key graph builder plugins.



When you execute the GraphBuilderMain application, it should pick up your configuration and run each of the graph builder plugins in-turn and then write the resulting graph to the graph bundle output directory you specified.

# Available Graph Builder Plugins

A graph builder plugin is any class that implements `org.opentripplanner.graph_builder.services.GraphBuilder`.  Find documentation for some useful builders below:

## Street Data - Open Street Map

Graph builder class: `org.opentripplanner.graph_builder.impl.osm.OpenStreetMapGraphBuilderImpl` 



This builder can construct a street network from OpenStreetMap data.  The plugin needs an OSM data provider.  The current source tree includes two by default:



org.opentripplanner.graph_builder.impl.osm.FileBasedOpenStreetMapProviderImpl

org.opentripplanner.graph_builder.impl.osm.RegionBasedOpenStreetMapProviderImpl



The `FileBasedOpenStreetMapProviderImpl` has a `path` property that can be used to specify a previously downloaded `*.osm` file to provide OSM data.



The `RegionBasedOpenStreetMapProviderImpl` expects a `regionsSource` property that will include specification of regions where OSM data will automatically be downloaded using the public OSM REST API.

## Transit Data - GTFS

Graph builder class: `org.opentripplanner.graph_builder.impl.GtfsGraphBuilderImpl`

## Street + Transit Data Linkage

Graph builder class: `org.opentripplanner.graph_builder.impl.TransitToStreetNetworkGraphBuilderImpl`

# Advanced Example

The following shows an advanced example that builds a graph from a transit GTFS feed and uses the set of transit stops in that feed to automatically download OSM data to provide street coverage for ~ 1 mile around each transit stop.



<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

    xmlns:context="http://www.springframework.org/schema/context"

    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd

           http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-2.5.xsd">



    <bean id="graphBundle" class="org.opentripplanner.model.GraphBundle">

        <property name="path" value="/Users/bdferris/oba/data/otp/graph-bundle" />

    </bean>



    <bean id="gtfsBuilder" class="org.opentripplanner.graph_builder.impl.GtfsGraphBuilderImpl">

        <property name="gtfsBundles">

            <bean id="gtfsBundles" class="org.opentripplanner.graph_builder.model.GtfsBundles">

                <property name="bundles">

                    <list>

                        <bean class="org.opentripplanner.graph_builder.model.GtfsBundle">

                            <property name="path" value="/Users/bdferris/oba/data/gtfs/sound_transit/20090917" />

                        </bean>

                    </list>

                </property>

            </bean>

        </property>

    </bean>



    <bean id="osmBuilder" class="org.opentripplanner.graph_builder.impl.osm.OpenStreetMapGraphBuilderImpl">

        <property name="provider">

            <bean class="org.opentripplanner.graph_builder.impl.osm.RegionBasedOpenStreetMapProviderImpl">

                <property name="regionsSource">

                    <bean class="org.opentripplanner.graph_builder.impl.TransitStopsRegionsSourceImpl" />

                </property>

                <property name="cacheDirectory" value="/tmp/osm" />

            </bean>

        </property>

    </bean>



    <bean id="transitStreetLink" class="org.opentripplanner.graph_builder.impl.TransitToStreetNetworkGraphBuilderImpl" />



    <bean id="graphBuilderTask" class="org.opentripplanner.graph_builder.GraphBuilderTask">

        <property name="graphBundle" ref="graphBundle" />

        <property name="graphBuilders">

            <list>

                <!-- GTFS comes before OSM, because we use the loaded set of stops to determine our OSM coverage -->

                <ref bean="gtfsBuilder" />

                <ref bean="osmBuilder" />

                <ref bean="transitStreetLink" />

            </list>

        </property>

    </bean>



</beans>