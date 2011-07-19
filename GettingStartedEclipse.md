Download and install the latest version of Eclipse IDE 'Galileo'

Go to 'Help' and then 'Install New Software' and install

  --Subclipse

  --Maven

Navigate to the Subversion Repository Perspective

Click the button "Add SVN Repository"

Add "https://svn.opentripplanner.org"

Open the file tree for the newly added repository. Navigate to 'trunk->jags', open the context window, and select 'Checkout'

  --Select "Check out as a project in the workspace"

  --Give it a sensible local project name like 'jags-trunk'

  --Click okay

Navigate back to the Java Perspective

Click on the jags-trunk project. Open the context menu, and select Maven -> Enable Dependency Mangement. If that option isn't available, then dependency management is already enabled.



