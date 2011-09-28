To start, make sure you are using the latest version of Eclipse, available at [http://eclipse.org/downloads/](http://eclipse.org/downloads/).  If you are using Ubuntu 10.04 or greater, please use the Ubuntu package of Eclipse.



If you plan on doing development work on the OpenTripPlanner web interfaces (either the REST API or the user webapp), it might be helpful to download the "Eclipse IDE for Java EE Developers" flavor of Eclipse, as it includes many of the necessary plugins for webapp development.

NOTE: --THE BELOW INSTRUCTIONS NEED TO BE UPDATED - OTP IS NOW USING GIT INSTEAD OF SUBVERSION--

Next, you'll need to have a few Eclipse plugins installed to help with development.  Specifically, you'll need:



 * SVN plugin - we recommend subclipse at http://subclipse.tigris.org/

 * Eclipse update site: http://subclipse.tigris.org/update_1.6.x

 * Maven plugin - use M2Eclipse at http://m2eclipse.codehaus.org/

 * Eclipse update site: http://m2eclipse.sonatype.org/sites/m2e/

 * Must include these Maven 'optional' components:

 * Eclipse OPTIONAL COMPONENTS update site: http://m2eclipse.sonatype.org/sites/m2e-extras

 * Maven SCM handler for Subclipse

 * If you want to work on the web interfaces, you must include these *Maven Project Configurators* components:

 * Maven Integration for WTP

 * On Ubuntu 9.10 (using its packaged version of Eclipse 3.5), I had to add http://download.eclipse.org/releases/galileo/ as an "Available Software Site" to get the Maven plugin to install (to satisfy one of its dependencies). The site can be added by going to Window > Preferences > Install/Update > Available Software. You might also have to make [this modification](http://tathagatadg.blogspot.com/2010/03/subclipse-16x-and-eclipse-35-on-ubuntu.html) to your Eclipse installation to make it run properly on Ubuntu (tested on 9.10 Karmic Koala). 

 * If using the packaged version of Eclipse from Fedora, you might have to also install AspectJ (for the ajdt libraries): http://www.eclipse.org/ajdt/downloads/

 * Eclipse update site: http://download.eclipse.org/tools/ajdt/35/dev/update

 * WST plugins (optional) - Web Standards Tools, part of Eclipse's [Web Tools Project](http://www.eclipse.org/webtools/), helpful for work on the OpenTripPlanner web interfaces

 * If these weren't included with your Eclipse distribution already, you can install them by selecting the "Galileo" update site and installing everything under "Web, XML, and Java EE Development"



You can install plugins by using the the 'Help -> Install New Software...' menu item.  Each of the plugins above mentions an 'Install/Update Site' url that you can add to Eclipse to find the plugin.

## Checking Out the Source from Subversion

Switch to the "SVN Repository Exploring" perspective in Eclipse by selecting *Window -> Open Perspective -> SVN Repositories* (if you don't see this option under *Open Perspective*, choose *Window -> Open Perspective -> Other...* and select *SVN Repository Exploring*).  Click on the add repository button as shown below:



![image](https://github.com/openplans/OpenTripPlanner/wiki/GettingStartedEclipse/NewRepository.png)



Enter `https://svn.opentripplanner.org` for the URL and click *Finish*.



![image](https://github.com/openplans/OpenTripPlanner/wiki/GettingStartedEclipse/NewRepositoryURL.png)



Browse to "trunk" within the OpenTripPlanner SVN repository entry, right click on the trunk folder, and click "Check out as Maven Project...", as in the following figure:



![image](https://github.com/openplans/OpenTripPlanner/wiki/GettingStartedEclipse/CheckoutTrunkAsMavenProject.png)



The next dialog gives you a couple options for modifying the checkout.  The most important option is probably to make sure "Check out All projects" is selected, so all the individual Maven module projects within the OpenTripPlanner source tree will be checked out as individual projects.  See the figure below:



![image](https://github.com/openplans/OpenTripPlanner/wiki/GettingStartedEclipse/MavenProjectCheckoutOptions.png)

## Importing Existing Source into Eclipse

If you have already checked out the OpenTripPlanner source code using an external tool, such as the SVN command line, you can easily import the OpenTripPlanner source into Eclipse.  Under the menu option "File -> Import", browse to the "General -> Maven Projects" element:



![image](https://github.com/openplans/OpenTripPlanner/wiki/GettingStartedEclipse/EclipseImport.png)



Browse to the root folder of the source tree and then select all the projects of interest:



![image](https://github.com/openplans/OpenTripPlanner/wiki/GettingStartedEclipse/ImportMavenProjects.png)

## The Result

When everything works correctly, you should see each OpenTripPlanner maven module checked out as an individual Eclipse project in your workspace:



Note that on initial checkout, it may take a while to initially build all the projects in your workspace.  In the background, the Maven plugin is downloading all the project dependencies (there are a quite a few).  This bulk download only happens once.



![image](https://github.com/openplans/OpenTripPlanner/wiki/GettingStartedEclipse/ResultingProjectsInEclipse.png)

## What Next?

You might look at:



 * [[GraphBuilder]] -- you need to build a graph from your transit data.

 * [[SettingUpATomcatServerInEclipse]] -- then you need to serve the webapps









