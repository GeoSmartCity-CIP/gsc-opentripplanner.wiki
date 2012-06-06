To add support for GTFS-Realtime, add the following to your application-context.xml in onebusaway-api-webapp:

    <bean id="periodicGraphUpdater" class="org.opentripplanner.api.servlet.PeriodicGraphUpdater">
        <property name="updaters">
            <list>
                <bean class="org.opentripplanner.updater.GtfsRealtimeUpdater">
                    <property name="url" value="YOUR URL" />
                    <property name="defaultAgencyId" value="YOUR AGENCY ID" />
                </bean>
           </list>
       </property>
    </bean>
