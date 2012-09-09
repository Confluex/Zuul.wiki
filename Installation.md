Zuul requires a java servlet container. For this document, I'll assume you're using [Tomcat](http://tomcat.apache.org).

# Downloads

[1.0-SNAPSHOT](https://s3.amazonaws.com/zuul/zuul-web-1.0-SNAPSHOT.war) **warning:** _still under active development_

# Environment

* Create an environment variable named ZUUL_HOME
* Unzip [the sample configuration](https://s3.amazonaws.com/zuul/ZUUL_HOME.zip) into this directory.

Have a look around the ZUUL_HOME/config/zuul-data-config.properties file. You'll probably want to make some adjustments. By default, it's setup to run an embedded database and SMTP server for evaluation purposes. 

**Warning**
I'm still working on a longer term plan for database provisioning so this is subject to change in the final release.

# War File

Copy the zuul war file into the TOMCAT_HOME/webapps directory. You'll probably want to remove the version off of the name of the file to match the context you'd like to use. For instance:

``
TOMAT_HOME/webapps/zuul.war
``

Once you start your server, you should be able to access the application:

``
http://yourserver/zuul
``

_The first user to sign in should automcatically be provisioned as a system administrator._ 
