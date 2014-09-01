# Setting up a development environment in IntelliJ IDEA

Setting up a development environment for OTP used to be a rather irritating process, but things have been greatly simplified recently. Now that the master branch of OTP no longer requires a multi-module Maven build, deployment to servlet containers, Spring-based configuration, or Lombok IDE plugins it is much easier to dive in to the OTP code base. 

## The IDEA IDE
At the suggestion of Joost at Go About I decided to give IntelliJ Idea IDE a try recently and haven't looked back. It is a commercial product which has a "community edition" and supports open source by providing licenses for their flagship product gratis to FOSS projects. My impression is that it is more responsive and less crash-prone than Eclipse, which I found to be hindered by an overly complex "Marketplace" extension discovery mechanism and frequently mismatched or conflicting plugin versions. Superficially, interface also tends toward compact, crisp text and layout which I prefer in software development environments. On the other hand, Eclipse does an excellent job of executing Java projects that are full of compile errors and following through with the entire build even when errors exist. It took me a while to get used to fixing every last glitch before I tried out some experimental code.

## Install Idea
If you don't already have it, grab the "ultimate edition" from http://www.jetbrains.com/idea/download/
JetBrains has given us a license for work on OTP as an open source project.
Extract it somewhere convenient like your home directory, and run bin/idea.sh to start the IDE. You should then be presented with a series of step-by-step configuration dialog boxes.
Evaluate IDEA for 30 days or enter the license code (contact Andrew from the mailing list). You can always enter the code later if you decide to evaluate first.
Uncheck all the version control plugins except Git unless you also use one of the other version control systems such as Subversion, CVS, or Hg.
Disable all the Web/EE plugins unless you want to deploy OTP to a Java application server from within IDEA. This would only be useful for people who have a strong preference or requirement for deploying to Java application servers and know what they're doing. I've avoided doing this recently, and don't recommend it when beginning to work with OTP.
Disable all the HTML/JS plugins except maybe CSS, HTML Tools, JavaScript, and W3C Validators if you plan to work on the front end.
Disable all "other plugins" except GitHub, JUnit, Maven (our build system), and Properties. 
Additionally you might get some use out of Gradle (being evaluated as our future build system), Structural Search, the REST client.

##  Clone the OTP repository from GitHub

IDEA provides means to check out Git repositories from GitHub via its GUI: "Check out from version control" in the "Welcome to IntelliJ IDEA" dialog. You can choose either the git plugin (which will accept a URL for an arbitrary Git repository) or the GitHub plugin (which will log in to your GitHub account and fetch a list of projects you work on). You'll also need to create a directory for your checked out source trees, e.g. `IdeaProjects` under your home directory. If you are using the plain Git plugin, enter the HTTPS clone URL from the right sidebar on the OTP Github page, which should be `https://github.com/opentripplanner/OpenTripPlanner.git`. Alternatively, if you prefer to use command-line Git tools you can manually clone the repo into a directory of your choice using the command `git clone https://github.com/opentripplanner/OpenTripPlanner.git` and then import the project into IDEA using the "Import project" dialog available under the File menu or the "Welcome to IntelliJ IDEA" dialog.
When the repo is successfully cloned, you should see the message "You have checked out an IntelliJ IDEA project file: .../OpenTripPlanner/pom.xml. Would you like to open it?" Click "yes", and if confronted with any messages about language level changes ask to restart Idea. After dismissing the "tip of the day" you will be presented with a nearly blank screen. Clicking the small box icon in the lower left of the Idea window will allow you to open the Project pane and browse through the OTP directory hierarchy.

Import project from external model (Maven)

Import maven projects automatically, Automatically download sources and documentation.

Select project SDK, if no JDKs are available click the green plus icon and add one available on your machine. Select it and hit next. Approve the project name and finish.

## Working on older versions of OTP

Note that older versions of OTP (the 0.11.x and 0.10.x branches) require significantly more plugins and configuration than the master branch. We encourage you to carry out development on the current master branch since we don't always have time to rebase bugfixes and patches between versions, and `master` will become our next relase. If for some reason you need to work with an older version, you will need to install a Lombok IDE plugin, import a multi-module Maven project, and possibly build OTP into a WAR package that is deployed to a Java application server.
 
