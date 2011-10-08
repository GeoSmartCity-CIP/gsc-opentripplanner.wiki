# Getting Started with OTP in Netbeans

IMPORTANT CAVEAT: Native Git support is new in Netbeans 7.1 beta, and we have not yet confirmed the ability to commit, pull, push, or fetch updates to/from repos without issues.  However, we have confirmed the ability to check out the OTP code in Netbeans and get it up and running in Apache Tomcat or Glassfish.

## Prerequisites

We recommend that you download and install [JDK 6 (i.e., Java 1.6 development kit)](http://www.oracle.com/technetwork/java/javase/downloads/index.html) prior to installing Netbeans.  OTP won't compile properly in JDK 7 (i.e., Java 1.7), so its best if you configure Netbeans to use JDK 6 when you're installing Netbeans.

## Download Netbeans 7.1 beta

Native Git support is new in Netbeans 7.1 beta, so you'll need to grab version 7.1 beta (NOT 7.0.x) from the [Netbeans download site](http://netbeans.org/community/releases/71/). We have confirmed that OTP works in the complete Netbeans download package (right-most download option that includes all features), but it should work in the Java EE version as well.

## Installing Netbeans 7.1 beta

You'll need to choose the "Custom" installation option if you want to install Apache Tomcat 7 along with Netbeans.  By default, Glassfish Java Application Server 3.1 will be installed.

Choose to use JDK 6 (default install location of something like "C:\Program Files\Java\jdk1.6.0_22") for Netbeans.  If you accidentally choose JDK 7, don't panic, since you can edit the Netbeans config file after it installed and change the default JDK by opening the file C:\Program Files\NetBeans 7.1 Beta\etc\netbeans.conf, and change to path of JDK 1.6.

The important thing is that you have Netbeans set up to use JDK 6 before cloning the OTP repository in the next steps.

## Clone and Import the OTP Source

OTP is versioned using Git and its build process and dependencies are managed by Maven, but both Git and Maven support is native in Netbeans, so you don't need to install any plugins and we can get straight to grabbing the source code by cloning the OTP Git repository (i.e., copying the OTP repository to your PC).



## Configure Code Style in Eclipse

If you expect to submit patches to OTP, please download the GeoTools format specification and apply it to the OTP projects in Eclipse. See the "Code Style" section of the [OTP Developer's Guide](DevelopersGuide) for instructions on how to do this. This will keep code formatting consistent, and improves readabiility by avoiding a mixture of tabs and spaces in the code.


## What Next?

You might look at:

 * [[GraphBuilder]] -- you need to build a graph from your transit data

 * [[SettingUpATomcatServerInEclipse]] -- then you need to serve the webapps


## Having Problems?

 * Check out our [[Troubleshooting]] page
