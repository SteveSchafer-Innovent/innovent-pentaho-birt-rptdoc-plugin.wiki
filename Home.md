This plugin will act upon files with the .rptdocument file extension.  When you click "Open" for one of these files it will bring up the BIRT viewer showing the report document.

First clone this repository.

Then, if you want to modify this code or just look at it in eclipse without annoying errors, read the following paragraph:

This is an eclipse project dependencies on two libraries: commons-logging-1.1.1.jar and servlet-api-2.5.jar.  It expects these to be in another project in the workspace called pentaho-platform-extensions in its lib folder.  You may clone pentaho-platform-extensions and add it to your workspace or get these two jars from elsewhere and manually fix the build path to get rid of errors.

To install this plugin do this:

1. Install Pentaho biserver-ce.  This should include tomcat.

2. Install the BIRT viewer web application into the tomcat webapps folder.  Just putting the war file in there should be enough.

3. Edit build.properties to correct the two paths.  One is the path to the BIRT viewer WEB-INF folder inside tomcat.  The other is the root folder of biserver-ce.

4. Execute build.xml with ant with the target "deploy".

5. Restart Pentaho.