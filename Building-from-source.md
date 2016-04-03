1. Download and install Netbeans IDE from Oracle
2. Open Netbeans, and open the project
3. Point Netbeans to the correct location of dom4j-1.5.2.jar, zimbracommon.jar, zimbrastore.jar 
4. Shift+F11 or Run -> Clean and build project
5. Open the compiled jar file dist/ADPassword.jar
6. Open in text editor META-INF/MANIFEST.MF and make sure the following line is present:

        Zimbra-Extension-Class: it.iknowconsulting.adpassword.ADPassword