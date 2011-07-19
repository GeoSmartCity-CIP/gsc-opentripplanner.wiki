[[PageOutline]([PageOutline)]

## Setting Up Maven

Maven is a command-line tool for building Java projects.  Start by making sure you are using a recent version Maven, which you can find at http://maven.apache.org/

## Checking Out the Source from Subversion

Using your SVN tool of choice, checkout the OpenTripPlanner project from the source repository:



svn co https://svn.opentripplanner.org/trunk opentripplanner



This will check out the current trunk of the source tree into the `opentripplanner` directory.

## Project Structure

The OpenTripPlanner project uses a Maven aggregator/multi-module layout (http://maven.apache.org/pom.html#Aggregation) to organize the various components of the system.  Taking a look at the project directory structure, you will see the following directories and files.



opentripplanner-routing/pom.xml

opentripplanner-routing/...

opentripplanner-api-webapp/pom.xml

opentripplanner-api-webapp/...

opentripplanner-webapp/pom.xml

opentripplanner-webapp/...

pom.xml

README

...



Maven looks for `pom.xml` files to define project settings.  The root `pom.xml` defines the parent `opentripplanner` project and references individual project modules, including `opentripplanner-routing`, `opentripplanner-api-webapp`, `opentripplanner-webapp`, and potentially other modules as the project grows in size and complexity.

## Compiling the Code

You can compile all the code with the following command from the project root:



mvn compile

## Running the Unit Tests

To run all the unit tests, run the following command from the project root:



mvn test

## Packaging the Code

To build jars, wars, and other packaged build artifacts, run the following command from the project root:



mvn package

## Skipping Tests

If you want to temporarily disable unit tests, add the following to your Maven command line:



-DskipTests

## Running Specific Tests

If you want to run only a specific unit test, add the following to your Maven command line:



-Dtest=TestIWantToRun

## Tips and Tricks for Working with Multiple Modules

Most maven commands, such as `compile`, `test`, `package`, and `install` will run on the entire project tree, including all sub-modules.  This can be tedious when you are working with just one specific module.  However, if you change into the directory of one of the specific modules and execute a Maven command (for example, `mvn package`), you will often get complaints from Maven that it can't find dependencies for other modules within the project.  Annoying, I agree.



The solution is the [Maven Reactor plugin](http://maven.apache.org/plugins/maven-reactor-plugin/), which is built in to Maven and is designed to allow working with just a subset of Maven modules.



For example, if we wanted to package the `onebusaway-api-webapp` war, along with all its dependencies, we could execute:



mvn reactor:make -Dmake.folders=opentripplanner-api-webapp/ -Dmake.goals=clean,package,-DskipTests=true



To walk through what's going on, we are running a Reactor build ("reactor:make"), targeting the `opentripplanner-api-webapp` module (`-Dmake.folders=opentripplanner-api-webapp/`).  We want to execute the following goals: clean and package, while skipping tests (`-Dmake.goals=clean,package,-DskipTests=true`).

