This plugin will act upon files with the .rptdocument file extension.  When you click "Open" for one of these files it will bring up the BIRT viewer showing the report document.

Then, if you want to modify this code or just look at it in eclipse without annoying errors, read 
[Source Code in Eclipse](Source Code in Eclipse).

To install this plugin read [Installation](Installation).

Alternatively if you have made changes to the code, the ant build script can install it for you:

1. Make sure biserver-ce and BIRT are installed as above.

2. Edit build.properties to correct the two paths.  One is the path to the BIRT viewer WEB-INF folder inside tomcat.  The other is the root folder of biserver-ce.

3. Execute build.xml with ant with the target "deploy".

4. Restart Pentaho.