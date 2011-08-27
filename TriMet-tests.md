You can run the TriMet tests locally with Selenium IDE

1. Download this zipfile: http://maps5.trimet.org/otp-bugs/tests.zip
1. Install Selenium IDE for Firefox -- http://seleniumhq.org/projects/ide/
1. Open Selenium (from tools menu, tools->Selenium IDE)
1. File->Open Test Suite ...
1. Open TestSuite.html that's within this folder.
1. Run...


If you want to run tests against the daily graph built at TriMet, you can simple use: http://maps5.trimet.org/selenium/core/TestRunner.html?test=../otp/TestSuite.html

The daily graph is built with the config files at: http://maps5.trimet.org/otp-bugs/