To build OTP locally from source you will need a few pieces of software:
- Java Development Kit, preferably version 7 (AKA 1.7)
- Git, a version control system
- Maven, a build and dependency management system

To install these packages on a Debian/Ubuntu system, run: `sudo apt-get install openjdk-7-jdk maven git`.

Then create and/or switch to the directory where you keep your git repositories:

```shell
mkdir git
cd git
git clone git@github.com:opentripplanner/OpenTripPlanner.git
```

Then change to the newly cloned OpenTripPlanner repository directory and run a build:

```shell
cd OpenTripPlanner
mvn clean package
```

Maven should then be able to download all the libraries and other dependencies necessary to compile OTP.
