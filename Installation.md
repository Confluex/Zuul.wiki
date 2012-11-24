Zuul requires a java servlet container. For this document, I'll assume you're using [Tomcat](http://tomcat.apache.org).

<blockquote>
  This document covers the latest version (1.1). You can view the <a href="https://github.com/mcantrell/Zuul/wiki/archive---1.0-Installation">1.0 installation document here</a>
</blockquote>


# Download

* [1.1-SNAPSHOT](https://s3.amazonaws.com/devnull.org/zuul-web-1.1-SNAPSHOT.war)
* [1.0 Release](https://s3.amazonaws.com/devnull.org/zuul-web-1.0.war)

# Deployment

* Unzip the .war archive to your application server. 
 - example: $TOMCAT_HOME/webapps/zuul
* Copy the config files located in WEB-INF/classes/examples somewhere into the server's classpath. 
 - example: $TOMCAT_HOME/lib works for Tomcat
* Update the config files to match your environment (see notes below)
* Start the server
* Access the application http://servername:8080/zuul

# Database Configuration

In step #2 above, you copied the sample config files into your server's classpath. By default, it will start up with an embedded database for evaluation purposes. This database will be reset between server restarts so you will need to configure a more permanent location for your data.

* Copy your database driver jar into the serrver's classpath. e.g.: $TOMCAT_HOME/lib
 - it comes with drivers for H2 if you're using it in TCP mode
* Edit zuul-data-config.properties
 - Modify the jdbc.zuul.* settings (see comments inside the file)
* Restart your server

<blockquote>
Zuul needs to have admin access to the database upon startup in order to create the tables. You can demote its access to read/write after the initial deployment.
</blockquote> 

# Email Configuration

Zuul can send out notifications via email. For instance, users can request elevated permissions from the administrators. In order for this functionality to work, the SMTP server will need to be configured. 

See the smtp.* settings in zuul-data-config.properties

# Administrator Account

The first user to sign in should automatically be provisioned as a system administrator. Subsequent users will follow the normal workflow.

# Custom Security

Zuul is built upon a pluggable security framework. If you require changes (such as LDAP authentication) please [see the Security wiki page] (https://github.com/mcantrell/Zuul/wiki/Security).