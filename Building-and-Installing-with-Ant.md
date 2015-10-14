If you have made changes to the code, the ant build script can install it for you:

1. Install Pentaho biserver-ce version 5.3 or later. This should include tomcat.

1. Install the BIRT viewer web application into the tomcat webapps folder. Just putting the war file in there should be enough.

2. Edit build.properties to correct the two paths.  One is the path to the BIRT viewer WEB-INF folder inside tomcat.  The other is the root folder of biserver-ce.

3. Execute build.xml with ant with the target "deploy".

4. Restart Pentaho.