Raptor is an alternative transit routing algorithm that is faster on large networks. 

[Here is a paper describing the algorithm](http://research.microsoft.com/apps/pubs/default.aspx?id=156567)

OTP's implementation of Raptor is designed to be compatible with the rest of OTP's routing flexibility.  So it continues to use Dijkstra's algorithm for the non-transit portions of the trip.

To use Raptor, you must ensure that the following two sections are in your graph-builder.xml:

    <bean id="gtfsBuilder" class="org.opentripplanner.graph_builder.impl.GtfsGraphBuilderImpl">
      ...
      <property name="gtfsGraphBuilders">
          <list>
            <bean class="org.opentripplanner.graph_builder.impl.transit_index.TransitIndexBuilder"/>
          </list>
        </property>
    </bean>

And


     <bean id="graphBuilderTask" class="org.opentripplanner.graph_builder.GraphBuilderTask">
        ...
        <property name="graphBuilders">
            <list>
               <ref bean="gtfsBuilder" />
                <ref bean="osmBuilder" />
                <ref bean="pruneFloatingIslands" />
                <ref bean="transitStreetLink" />
                <!-- optional but good for speed -->
                <bean id="transitLocalStreets" class="org.opentripplanner.graph_builder.impl.transit_local_streets.TransitLocalStreetComputer" />
                <!-- required -->
                <bean id="raptorDataBuilder" class="org.opentripplanner.graph_builder.impl.raptor.RaptorDataBuilder" />
            </list>
        </property>