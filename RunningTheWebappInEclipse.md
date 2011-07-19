Instructions for setting up and running the `opentripplanner-webapp` in Eclipse.

# Introduction

Before getting started, we've assume that you've already done the following:



 * Successfully downloaded and compiled the OTP source code within Eclipse.  See GettingStartedEclipse for more details.

 * Successfully setup an instance of Tomcat within Eclipse.  See [[SettingUpATomcatServerInEclipse]] for more details.

 * Both the `opentripplanner-api-webapp` and `opentripplanner-webapp` modules have been added to your Tomcat server instance.  Again, see [[SettingUpATomcatServerInEclipse]] for more details.

# Configuring the opentripplanner-api-webapp

The `opentripplanner-api-webapp` needs one additional configuration file before you can run it.  Add the following in your source tree:



opentripplanner-api-webapp/src/main/resources/data-sources.xml



The contents of the file should look like:



<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

    xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd">



    <bean id="graphBundle" class="org.opentripplanner.model.GraphBundle">

        <property name="path" value="/path/to/your/graph-bundle/goes/here" />

    </bean>



</beans>



The main thing to do here is change the `path` setting to match the directory of your serialized graph bundle that you produced with GraphBuilder.

# Start the Server

Right click on your server instance and select "Start" to start the Tomcat server.



