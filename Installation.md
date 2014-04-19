Zuul requires a java servlet container. For this document, I'll assume you're using [Tomcat](http://tomcat.apache.org).

<blockquote>
<strong>
As of Zuul 1.5, a JSP 2.2 or higher container is required (such as Tomcat 7). See <a href="https://github.com/mcantrell/Zuul/issues/46">issue #46</a> for details.
</strong>
</blockquote>

# Download

* [1.5 Release](https://github.com/mcantrell/Zuul/releases/download/1.5.1/zuul.war) - 4/19/2014
* [1.4 Release](https://s3.amazonaws.com/devnull.org/zuul-web-1.4.1.war) - 1/23/2012
* [1.3 Release](https://s3.amazonaws.com/devnull.org/zuul-web-1.3.war) - 1/6/2012
* [1.2 Release](https://s3.amazonaws.com/devnull.org/zuul-web-1.2.1war) - 12/17/2012
* [1.1 Release](https://s3.amazonaws.com/devnull.org/zuul-web-1.1.war) - 11/29/2012
* [1.0 Release](https://s3.amazonaws.com/devnull.org/zuul-web-1.0.war) - 10/25/2012

# Upgrades

* Remember to backup your existing installation 
 - Database
 - Zuul web context

# Deployment

* Stop your server
* Unzip the .war archive to your application server. 
 - example: $TOMCAT_HOME/webapps/zuul
* Copy the config files located in WEB-INF/classes/examples somewhere into the server's classpath. 
 - example: $TOMCAT_HOME/lib
 - make the appropriate changes to match your environment
* Start the server
* Access the application http://servername:8080/zuul

# Database Configuration

<blockquote>
In step #2 above, you copied the sample config files into your server's classpath. The zuul-data-config.propeties file contains the database related settings.
</blockquote>

By default, it will start up with an embedded database for evaluation purposes. This database will be reset between server restarts so you will need to configure a more permanent location for your data.

* Copy your database driver jar into the server's classpath. e.g.: $TOMCAT_HOME/lib
 - it comes with drivers for H2 if you're using it in TCP mode
* Edit zuul-data-config.properties
 - Modify the jdbc.zuul.* settings (see comments inside the file)
* Restart your server

<blockquote>
Zuul needs to have admin access to the database upon startup in order to create the tables. You can demote its access to read/write after the initial deployment.
</blockquote> 

# Email Configuration

Zuul can send out notifications via email. For instance, users can request elevated permissions from the administrators. In order for this functionality to work, the SMTP server will need to be configured. 

* Edit the zuul-data-config.properties
 - Modify the smtp.* settings

# Encryption

Unfortunately, the JVM does not support strong encryption algorithms by default. You'll need to download and install the [Unlimited Strength JCE Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html). Simply unzip the jars and place them in your JAVA_HOME/jre/lib/security directory.

# Security

OpenID Single Sign On is enabled by default. LDAP authentication is also supported. See the [Security Page](Security) for more details.