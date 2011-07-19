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

# Available Graph Builder Plugins

## Street Data - Open Street Map## Transit Data - GTFS