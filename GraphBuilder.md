[[PageOutline]([PageOutline)]

# Graph Builder

The GraphBuilder is a command line tool for configuring and building the trip planner graph and any other artifacts necessary for trip planning.  The tool takes an XML configuration file that describes what features will be included in the graph and where the graph will be saved.



Make sure you have an up-to-date copy of the source tree, ideally checked out and built in Eclipse.  See GettingStartedEclipse for more details.

# Running the GraphBuilder

The GraphBuilder application is contained in the `opentripplanner-graph-builder` module. 

### Running GraphBuilder in Eclipse

To run the module in Eclipse, select the opentripplanner-graph-builder module in Eclipse and then choose *Run -> Run Configurations*. You'll get the run configuration window. Select Java Application from the left pane and then click the *New launch configuration button* (the little document icon with a +). This will create a new configuration, which should have project already filled in as "opentripplanner-graph-builder" (if it doesn't, you can click browse to set it manually). Click *Search* next to the field for the main class; this should automatically find the GraphBuilderMain class for you.



The last thing you'll want to do is click on the *Arguments* tab and put the full path to your XML config file under *Program arguments* and put `-Xmx1024m` under *VM arguments* (that sets the max RAM for the graph building process to 1GB; you can set this to be more or less depending on how much RAM you have and how big of a graph you're building).

### Running GraphBuilder from the command line

You can also run GraphBuilder from the command line. To do this, just run the following inside your OpenTripPlanner checkout:



mvn package -DskipTests

cd opentripplanner-graph-builder/target

java -Xmx1024M -jar graph-builder.jar /path/to/my/graph-config.xml



Where `/path/to/my/graph-config.xml` is the path to your config file (see below for details).

### Graph configuration files

GraphBuilder expects a path to an XML file that defines the recipes for building the graph.  Let's start with a simple example:



<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

       xmlns:context="http://www.springframework.org/schema/context"

       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd

                           http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-2.5.xsd">



    <!-- The path where the graph bundle will be written -->

    <bean id="graphBundle" class="org.opentripplanner.model.GraphBundle">

        <property name="path" value="/tmp/graph-bundle" />

    </bean>



    <!-- Configure the GraphBuilderTask -->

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

                                <bean class="org.opentripplanner.graph_builder.impl.FixedRegionSourceImpl">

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



                    <!-- NOTE: Default permissions change by country, see

                    http://wiki.openstreetmap.org/wiki/OSM_tags_for_routing/Access-Restrictions

                    for some guidance.

    

                    The following values are iterated over *in order*. and  the first matching

                    key/value combination is used.

    		-->

    		<property name="defaultAccessPermissions">

                    <map>

                        <entry key="highway=motorway"        value="CAR" />

                        <entry key="highway=motorway_link"   value="CAR" />

                        <entry key="highway=trunk"           value="CAR" />

                        <entry key="highway=trunk_link"      value="CAR" />

    

                        <entry key="highway=primary"         value="ALL" />

                        <entry key="highway=primary_link"    value="ALL" />

                        <entry key="highway=secondary"       value="ALL" />

                        <entry key="highway=secondary_link"  value="ALL" />

                        <entry key="highway=tertiary"        value="ALL" />

                        <entry key="highway=tertiary_link"   value="ALL" />

                        <entry key="highway=unclassified"    value="ALL" />

                        <entry key="highway=residential"     value="ALL" />

                        <entry key="highway=living_street"   value="ALL" />

                        <entry key="highway=road"            value="ALL" />

                        <entry key="highway=service"         value="ALL" />

                        <entry key="highway=byway"           value="ALL" />

                        <entry key="highway=track"           value="ALL" />

                        <entry key="highway=mini_roundabout" value="ALL" />



                        <!-- Theoretically, cycleways are for bikes only, but

    					 that isn't so in reality...

                        <entry key="highway=cycleway"        value="BICYCLE" />

    			-->



                        <entry key="highway=cycleway"       value="PEDESTRIAN_AND_BICYCLE" />

                        <entry key="cycleway=track"          value="PEDESTRIAN_AND_BICYCLE" />

                        <entry key="highway=pedestrian"      value="PEDESTRIAN_AND_BICYCLE" />

                        <entry key="highway=path"            value="PEDESTRIAN_AND_BICYCLE" />

                        <entry key="highway=bridleway"       value="PEDESTRIAN_AND_BICYCLE" />

    

                        <entry key="highway=footway"         value="PEDESTRIAN" />

                        <entry key="highway=steps"           value="PEDESTRIAN" />

    

                        <entry key="railway=platform"        value="PEDESTRIAN_AND_BICYCLE" />

                        <entry key="highway=platform"        value="PEDESTRIAN_AND_BICYCLE" />

    

                        <entry key="highway=construction"    value="NONE" />

                        <entry key="highway=raceway"         value="NONE" />

    

                        <entry key="__default__" value="ALL" />

    			</map>

    		    </property>

                </bean>

            </list>

        </property>

    </bean>

</beans>



If the configuration file looks a lot like a [Spring IoC Container configuration file](http://static.springsource.org/spring/docs/2.5.x/reference/), you're right.  We're using Spring to configure the build process, so you can do anything you'd normally do in Spring to manage your configuration.



So what's going on here?  We've configured two beans. The first is a GraphBundle object that determines the directory where the graph will be written.  The second bean is where the bulk of the configuration takes place as we configure the GraphBuildTask bean.  We first pass in a reference to the GraphBundle.  Next, we specify a list of graph builders, which can be any bean that implements `org.opentripplanner.graph_builder.services.GraphBuilder`.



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



An example for building the graph from an OSM file would include a provider with the following declaration:



<property name="provider">

<!-- Use an OSM provider that reads a file-->

    <bean class="org.opentripplanner.graph_builder.impl.osm.FileBasedOpenStreetMapProviderImpl">

        <property name="path" value="/path/to/osm/file.osm">

        </property>

    </bean>

</property>



The `RegionBasedOpenStreetMapProviderImpl` expects a `regionsSource` property that will include specification of regions where OSM data will automatically be downloaded using the public OSM REST API.



The `OpenStreetMapGraphBuilderImpl` has a `defaultAccessPermissions` map property, where default permissions may be set for OSM tags. (The special tag `__default__` is used when no tag is matched.) The tags are iterated over in the order they were defined, with the first matching tag's permission used.

## Street Data - Shapefile

Graph builder class: `org.opentripplanner.graph_builder.impl.shapefile.ShapefileStreetGraphBuilderImpl` 



This builder can construct a street network from shapfile data.  The plugin needs two pieces to function:



 * A shapefile datasource

 * A schema that tells us how to map shapefile-specific field values into street names and travel permissions



Let's jump right into an example to show you how to wire things up.  The following example is for a Portland, OR street shapefile:



<bean id="shapefileStreetBuilder" class="org.opentripplanner.graph_builder.impl.shapefile.ShapefileStreetGraphBuilderImpl">

    <!-- Shapefile data source -->

    <property name="featureSourceFactory">

        <bean class="org.opentripplanner.graph_builder.impl.shapefile.ShapefileFeatureSourceFactoryImpl">

            <property name="path" value="path/to/your/shapes/Streets_pdx.shp" />

        </bean>

    </property>

    <!-- Schema -->

    <property name="schema">

        <bean class="org.opentripplanner.graph_builder.impl.shapefile.ShapefileStreetSchema">

            <property name="idAttribute" value="LOCALID" />

            <property name="nameAttribute" value="FULL_NAME" />

        </bean>

    </property>

</bean>



In the above example, we read shapefile data from a local path.  The schema mapping is very simple.  We specify that we read the street id and name from the "LOCALID" and "FULL_NAME" columns of the shapefile.



By default, the ShapefileStreetSchema allows travel in both directions of a street for pedestrians, bicycles, and cars.  Let's look at an example with more complex rules.  The following example is for a NYC street shapefile:



    <bean id="shapefileStreetBuilder" class="org.opentripplanner.graph_builder.impl.shapefile.ShapefileStreetGraphBuilderImpl">

        <property name="featureSourceFactory">

            <bean class="org.opentripplanner.graph_builder.impl.shapefile.ShapefileFeatureSourceFactoryImpl">

                <property name="path" value="path/to/nyc/streets/streets.shp" />

            </bean>

        </property>

        <property name="schema">

            <bean class="org.opentripplanner.graph_builder.impl.shapefile.ShapefileStreetSchema">

                <property name="idAttribute" value="StreetCode" />

                <property name="nameAttribute" value="Street" />

                <property name="permissionConverter">

                    <bean class="org.opentripplanner.graph_builder.impl.shapefile.CaseBasedTraversalPermissionConverter">

                        <property name="attributeName" value="TrafDir" />

                        <property name="defaultPermission" value="PEDESTRIAN_AND_BICYCLE" />

                        <property name="permissions">

                            <map>

                                <entry key="W" value="ALL,PEDESTRIAN" />

                                <entry key="A" value="PEDESTRIAN,ALL" />

                                <entry key="T" value="ALL,ALL" />

                            </map>

                        </property>

                    </bean>

                </property>

            </bean>

        </property>

    </bean>



We specify the shapefile path as in the first example.  In the second example, we specify different column names for street id and name ("StreetCode" and "Street" respectively).  The new addition is the specification of a `permissionsConverter`.  Though you can plug-in your own implementation, we went with the `CaseBasedTraversalPermissionConverter`, which allows us to set traversal permissions using a simple case-based ruleset from an attribute value.  Specifically, we are using the value of the "TrafDir" column to tell us how traffic can proceed along both directions of a given street.  By default, we only allow transit by pedestrians and bicyclists.  However, based on the value of "TrafDir" we can specify both the forward and reverse permission.  Street traversal permissions are defined in `org.opentripplanner.routing.edgetype.StreetTraversalPermission` ([Javadoc](http://opentripplanner.org/javadoc/org/opentripplanner/routing/edgetype/StreetTraversalPermission.html)) and are:



 * NONE

 * ALL

 * PEDESTRIAN

 * BICYCLE

 * PEDESTRIAN_AND_BICYCLE

 * PEDESTRIAN_AND_CAR

 * BICYCLE_AND_CAR

 * CAR



Note the comma separating the travel permissions in the case map.



==== Options available for the ShapefileStreetSchema ====



**nameAttribute** (required): The attribute (e.g., "FULL_NAME") in the shapefile whose values should be used to name the streets (e.g., "Degraw St.").



**nameConverter** (optional): A converter to use to extract the street name attribute from the shapefile. Specifying a `nameConverter` is optional, however, if you do specify one, you should *not* specify a `nameAttribute`. The most common use of a `nameConverterer` is to handle data sets that have unnamed streets for which you want to provide a default value. For example, the following configuration would name streets using the values in the FULL_NAME attribute. If FULL_NAME is missing for a street segment, it will name the segment "Unnamed street."



<property name="nameConverter">

    <bean class="org.opentripplanner.graph_builder.impl.shapefile.StringAttributeFeatureConverter">

       <property name="attributeName" value="FULL_NAME" />

       <property name="defaultValue" value="Unnamed street" />

    </bean>

</property>



**idAttribute** (required): The attribute (e.g., "LOCALID") in the shapefile that uniquely identifies the feature. 



**idConverter** (optional): The converter to use to extract the ID attribute from the shapefile. See the description for `nameConverter` above. If you specify an `idConverter`, you should *not* specify a separate `idAttribute`.



**permissionConverter** (optional): The converter to use when setting the traversal permissions for street segments. For instance, a direction attribute can be used to make certain streets traversable by bikes only in one direction. Alternatively, a street type attribute could be used to make certain streets (e.g., highways) inaccessible to pedestrians. For cases like these, you can use a `CaseBasedTraversalPermissionConverter`. If you want to set the traversal permissions based on a combination of different attributes in the shapefile (e.g., street type and street direction), you can use a `CompositeConverter` along with multiple `CaseBasedTraversalPermissionConverter`s.



**bicycleSafetyConverter** (optional): The converter to use when setting the relative safety of street segments for bicycling. For example, you can specify that separated bike lanes are twice as safe as regular streets, and that streets marked in the shapefile as "DANGEROUS" are 10 less safe than a regular street. This information will be used by the trip planner when planning bike trips based on safety to prefer separated bike lanes and avoid dangerous streets. *Note:* The `bicycleSafetyConverter` only affects the relative weights given to street segments and does not affect the street segments' traversal permissions. That is, even if you say that all streets marked as "DANGEROUS" are 100 times less safe than a regular street, it is still possible that the trip planner will recommend a segment marked "DANGEROUS." If you want to guarantee that certain streets are never used by certain modes of transportation, you should do so using the `permissionConverter`.



**slopeOverrideConverter** (optional): Converter to use to override the slope associated with certain streets segments. This is useful in helping to correct erroneous elevation data. For instance, a `slopeOverrideConverter` can be used to set the slope of all bridges and underpasses to zero (i.e., flat) when the slope calculated from the elevation data is off.

### Joined shapefiles

Sometimes your bike lane data will be in a separate shapefile from your streets.  In this case, you want to *join* the files.  Each street segment will have some key, which will appear in both files (perhaps under different names).  



In this case, use the `JoinedFeatureConverter` ([Javadoc](http://opentripplanner.org/javadoc/org/opentripplanner/graph_builder/impl/shapefile/JoinedFeatureConverter.html)).  

           <property name="bicycleSafetyConverter">

                <bean class="org.opentripplanner.graph_builder.impl.shapefile.JoinedFeatureConverter">

                  <property name="mainKey" value="SEG_ID" />

                  <property name="joinedKey" value="SEG_ID" />

                  <property name="converter">

                    <bean class="org.opentripplanner.graph_builder.impl.shapefile.CaseBasedBicycleSafetyFeatureConverter">

                      ...

                    </bean>

                  </property>

                  <property name="joinedSourceFactory">

                    <bean class="org.opentripplanner.graph_builder.impl.shapefile.ShapefileFeatureSourceFactoryImpl">

                      <property name="path" value="/home/novalis/otp/opentripplanner/philly/Philadelphia_BikeNetwork2005.shp" />

                    </bean>

                  </property>

                </bean>

              </property> 

## Transit Data - GTFS

Graph builder class: `org.opentripplanner.graph_builder.impl.GtfsGraphBuilderImpl` ([Javadoc](http://opentripplanner.org/javadoc/org/opentripplanner/graph_builder/impl/GtfsGraphBuilderImpl.html)) 



This builder constructs a graph from a list of one or more GTFS bundles. Each bundle includes either a *path* or *url* property that specifies the location of the GTFS data. When using multiple GTFS bundles, you must also specify a *defaultAgencyId*, as shown in Example 2 below.

### Example 1. Using a remote GTFS file

The following configures a GTFS builder using a single remote GTFS file. 



<bean id="gtfsBuilder" class="org.opentripplanner.graph_builder.impl.GtfsGraphBuilderImpl">

    <property name="gtfsBundles">

        <bean id="gtfsBundles" class="org.opentripplanner.graph_builder.model.GtfsBundles">

            <property name="bundles">

                <list>

                    <bean class="org.opentripplanner.graph_builder.model.GtfsBundle">

                        <property name="url" value="http://developer.trimet.org/schedule/GTFS/20100117/google_transit.zip" />

                    </bean>

                </list>

            </property>

        </bean>

    </property>

</bean>

### Example 2. Using multiple local GTFS files

If you want to build a graph for a region that is served by multiple transit agencies, you will likely need to use multiple GTFS files. The snippet below demonstrates how to build a graph using multiple local GTFS files.



<bean id="gtfsBuilder" class="org.opentripplanner.graph_builder.impl.GtfsGraphBuilderImpl">

    <property name="gtfsBundles">

        <bean id="gtfsBundles" class="org.opentripplanner.graph_builder.model.GtfsBundles">

            <property name="bundles">

                <list>

                    <bean class="org.opentripplanner.graph_builder.model.GtfsBundle">

                        <property name="path" value="/Users/nicholasbs/dev/gtfs/MTA/nyct_subway_091213.zip" />

                        <property name="defaultAgencyId" value="MTA NYCT" />

                    </bean>

                    <bean class="org.opentripplanner.graph_builder.model.GtfsBundle">

                        <property name="path" value="/Users/nicholasbs/dev/gtfs/MTA/lirr_100113.zip" />

                        <property name="defaultAgencyId" value="LI" />

                    </bean>

                    <!-- add additional GtfsBundles here -->

                </list>

            </property>

        </bean>

    </property>

</bean>



Note that when using multiple bundles it is necessary to include the *defaultAgencyId* property.

## Street + Transit Data Linkage

Graph builder class: `org.opentripplanner.graph_builder.impl.TransitToStreetNetworkGraphBuilderImpl` ([Javadoc](http://opentripplanner.org/javadoc/org/opentripplanner/graph_builder/impl/TransitToStreetNetworkGraphBuilderImpl.html))

### Advanced Example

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

## Elevation data

Graph builder class: `org.opentripplanner.graph_builder.impl.ned.NEDGraphBuilderImpl` ([Javadoc](http://opentripplanner.org/javadoc/org/opentripplanner/graph_builder/impl/ned/NEDGraphBuilderImpl.html))



OTP can download data from the National Elevation Dataset, and use it to help create bike routes with fewer hills.

You could also manually download the data, or use some other source of elevation data.

### NED Example

<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

    xmlns:context="http://www.springframework.org/schema/context"

    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd

           http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-2.5.xsd">



    <bean id="graphBundle" class="org.opentripplanner.model.GraphBundle">

        <property name="path" value="/Users/bdferris/oba/data/otp/graph-bundle" />

    </bean>



    <bean id="nedBuilder" class="org.opentripplanner.graph_builder.impl.ned.NEDGraphBuilderImpl">

      <property name="gridCoverageFactory">

	<bean class="org.opentripplanner.graph_builder.impl.ned.NEDGridCoverageFactoryImpl">

	  <property name="cacheDirectory" value="/Users/bdferris/oba/data/otp/ned" />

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



    <bean id="graphBuilderTask" class="org.opentripplanner.graph_builder.GraphBuilderTask">

        <property name="graphBundle" ref="graphBundle" />

        <property name="graphBuilders">

            <list>

                <ref bean="osmBuilder" />

                <ref bean="nedBuilder" />

            </list>

        </property>

    </bean>



</beans>

## Performance

The configurations above are intended for testing your graph.  For production use, we have an option which makes trip planning faster, at the cost of making graph building much slower.  To use it, first decide which modes you wish to optimize for.  The tradeoff is between on one hand graph building speed and memory usage, and on the other hand trip number of modes.  More modes means slower and larger graphs.



The only modes that can be optimized for are non-transit modes: walking, biking, and car.  For multimodal trips including transit, the non-transit portions of the trip will be automatically optimized if the mode of that portion has been optimized.  For example, in a walking plus transit trip, with the configuration below, the walking portion of the trip will be optimized.



The contraction factor offers a tradeoff of memory used and graph building time against trip planning performance.  The range is 0 to 1, with 0 meaning no speed improvement at all, and 1 meaning the maximum possible speed improvement.  The scale is not linear: 0.5 means a tiny improvement in performance for a small cost in memory usage. 0.95 is the smallest value that is reasonable to consider.  0.992 took a few hours to build the graph for Portland, but provided excellent performance.



Ordinary graph building does not benefit from multiple cores, but the performance optimization phase will use as many cores as you have.  



    <bean id="graphBuilderTask" class="org.opentripplanner.graph_builder.GraphBuilderTask">

        <property name="modes">

          <list>

          <bean class="org.opentripplanner.routing.contraction.ModeAndOptimize">

            <constructor-arg><value>WALK</value></constructor-arg>

            <constructor-arg><value>QUICK</value></constructor-arg>

          </bean>

          <bean class="org.opentripplanner.routing.contraction.ModeAndOptimize">

            <constructor-arg><value>BICYCLE</value></constructor-arg>

            <constructor-arg><value>QUICK</value></constructor-arg>

          </bean>

          <bean class="org.opentripplanner.routing.contraction.ModeAndOptimize">

            <constructor-arg><value>BICYCLE</value></constructor-arg>

            <constructor-arg><value>SAFE</value></constructor-arg>

          </bean>

          </list>

        </property>

        <property name="contractionFactor" value="0.992" />