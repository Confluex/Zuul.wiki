Zuul requires a java servlet container. For this document, I'll assume you're using [Tomcat](http://tomcat.apache.org).

# Downloads

<table>
	<thead>
		<tr>
			<th>Version</th>
			<th>Released</th>
			<th>Stable</th>
			<th>Notes</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><a href="https://s3.amazonaws.com/devnull.org/zuul-web-1.0-RC1.war">1.0-RC1</a></td>
			<td>10/10/2012</td>
			<td>pre-production (stable)</td>
			<td>1.0 Release Candidate #1</td>
		<tr>	
		<tr>
			<td><a href="https://s3.amazonaws.com/devnull.org/zuul-web-1.0-RC2-SNAPSHOT.war">1.0-RC2-SNAPSHOT</a></td>
			<td>10/11/2012</td>
			<td>development</td>
			<td>1.0 Release Candidate #2 - SNAPSHOT</td>
		<tr>
	</tbody>
</table>

# Upgrades

If you're updating from a previous version of Zuul, please
[See the Upgrades wiki page](https://github.com/mcantrell/zuul/wiki/Upgrades).

# Deployment

* Copy the war file to TOMCAT_HOME/deploy/zuul.war 
* Start the server
* Access the application http://servername:8080/zuul

<blockquote>
Tomcat uses the name as the context for the URL. For instance, if you name it config.war, the application will be available as http://servername:8080/config. If you'd like to have it accessible from /, then rename it to ROOT.war 
</blockquote>

# Evaluation Mode

By default, you don't have to change anything to evaluate Zuul. It runs an embedded (in-memory) database and SMTP server. When you decide to deploy, you'll need to configure the database and SMTP server for notifications.

# Database Configuration

For a production environment, you'll need to edit the TOMCAT_HOME/webapps/zuul/WEB-INF/classes/zuul-data-config.properties. 

* Copy your database driver jar into TOMCAT_HOME/lib
* Edit the jdbc.zuul.* settings
* Restart your container

<blockquote>
Zuul needs to have admin access to the database upon startup in order to create the tables. You can demote its access to read/write after the initial deployment.
</blockquote> 

**JDBC Settings**

There are per-configured examples in the file for different databases. It's not a comprehensive list. If you need to support a different database, these are the important settings and what they mean:

<pre>
jdbc.zuul.url=(JDBC driver specific URL)
jdbc.zuul.generate.ddl=(validate or none)
jdbc.zuul.username=(your login name)
jdbc.zuul.password=(your login password)
jdbc.zuul.driver=(JDBC driver class name)
jdbc.zuul.dialect=(Hibernate dialect class name)
jdbc.zuul.validationQuery=(Query which can be used to validate the connection)
</pre>



# Email Configuration

You'll also want to put in your SMTP server values in order to receive mail notifications. In future deployments, the SMTP settings will be moved to the database and I'll provide a user interface to modify the settings.


**Important Properties**
<pre>
smtp.port=(probably 25)
smtp.host=(DNS or IP of your outgoing SMTP server)
smtp.from=(email address to send emails as)
smtp.username=(optional credentials if your server requires it)
smtp.password=(optional credentials if your server requires it)
</pre>

# Administrator Account

The first user to sign in should automatically be provisioned as a system administrator. Subsequent users will follow the normal workflow.

# Custom Security

Zuul is built upon a pluggable security framework. If you require changes to the default security settings please [see the Security wiki page] (https://github.com/mcantrell/Zuul/wiki/Security).

