Zuul requires a java servlet container. For this document, I'll assume you're using [Tomcat](http://tomcat.apache.org).

# Downloads

<table>
	<thead>
		<tr>
			<th>Version</th>
			<th>Notes</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><a href="https://s3.amazonaws.com/devnull.org/zuul-web-1.0-SNAPSHOT.war">1.0-SNAPSHOT</a></td>
			<td><strong>warning:</strong> <em>still under active development</em></td>
		<tr>
	</tbody>
</table>

# Deployment

* Copy the war file to TOMCAT_HOME/deploy/zuul.war 
* Start the server
* Access the application http://servername:8080/zuul

<blockquote>
Tomcat uses the name as the context for the URL. For instance, if you name it config.war, the application will be available as http://servername:8080/config. If you'd like to have it accessible from /, then rename it to ROOT.war 
</blockquote>

# Database Configuration

By default, Zuul starts up in an evaluation mode. It uses an embedded, in-memory database which will be wiped between restarts. For a production environment, you'll need to edit the TOMCAT_HOME/webapps/zuul/WEB-INF/classes/zuul-data-config.properties. 

* Copy your database driver jar into TOMCAT_HOME/lib
* Edit the jdbc.zuul.* settings
* Restart your container

<blockquote>
Zuul needs to have admin access to the database upon startup in order to create the tables. You can demote its access to read/write after the initial deployment.
</blockquote> 

**Important Settings**

There are example configurations in the file for different databases or you can provide your own. Here are the important properties and a brief description:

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

[See the Security wiki page] (https://github.com/mcantrell/Zuul/wiki/Security)

