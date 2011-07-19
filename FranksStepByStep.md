**JUMP START OTP w/pre-built binaries**

<br>

First try this: TwoMinutes

<br>

Then try: FiveMinutes

<br>



**BUILD OTP from a Command Line**

<br>

GraphBuilder#RunningGraphBuilderfromthecommandline

<br>



<br>



=================================================================

<br>

NOTE: below are old instructions that don't seem to work anymore

<br>

=================================================================

<br>

<br>



**BUILD OTP** (on your local PC)

<br>

======================



1. install apache maven -- IMPORTANT: you need a recent mvn version (eg: 2.2.1), else you'll run into a lot of problems that are hard to debug (I've made this mistake twice...grr).



2. svn co https://svn.opentripplanner.org/trunk opentripplanner



3. edit the following:

 * opentripplanner/opentripplanner-integration/pom.xml (~line 148 ... change comments so that cargo.jvmargs is pointing to the longer debug argument string)

 * opentripplanner/opentripplanner-gui/pom.xml (!line 63 ... comment out the huge waste of time jar-with-dependencies plugin)

 * opentripplanner/opentripplanner-graph-builder/pom.xml (!line 93 ... comment out the huge waste of time jar-with-dependencies plugin)





4. Edit two XML files in /opentripplanner/opentripplanner-integration/src/main/resources/(graph-builder.xml & data-sources.xml).  We want to have the graph in a reliable place on both development and production servers.  I designated this:



    <bean id="graphBundle" class="org.opentripplanner.model.GraphBundle">

        <property name="path" value="/home/otp/graph" />

    </bean>



NOTE: if you don't have either of these XML files in /opentripplanner/opentripplanner-integration/src/main/resources, look in the directory /opentripplanner/opentripplanner-integration/src/defaults/resources/ and edit the files there.



5. mvn integration-test -DskipTests (NOTE: case is very important here)



6. http://localhost:8080/opentripplanner-api-webapp/ws/plan?fromPlace=45.52123,-122.67611&toPlace=45.514284,-122.68019



