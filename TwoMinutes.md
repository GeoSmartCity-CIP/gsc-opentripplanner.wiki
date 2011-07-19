# Two Minute Introduction to OTP

Intent is to get OTP running on your system with pre-built data (for Portland, Oregon) fairly quickly.



 1. Download http://maps5.trimet.org/otp-dev/current.zip (~90 megs).

 1. Unzip the contents to the / directory (or C:\ for Windows users).

 1. Download a pre-built Graph.org file from http://maps5.trimet.org/otp-dev/Graph.obj (~300 megs)

 1. Move Graph.obj to /otp/Graph.obj

 1. cd to /otp/

 1. bin/startup.sh (or bin/startup.bat for Windows users)

 1. Open http://localhost:8080/opentripplanner-webapp in a web browser.



See the FiveMinutes deep dive into OTP for instructions on how to build your own Graph.obj