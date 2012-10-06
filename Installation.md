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
			<td><a href="https://s3.amazonaws.com/devnull.org/zuul-1.0-SNAPSHOT.zip">1.0-SNAPSHOT</a></td>
			<td><strong>warning:</strong> <em>still under active development</em></td>
		<tr>
	</tbody>
</table>
# Environment

* Create an environment variable named ZUUL_HOME
* Unzip install file into this directory.
* Copy the deploy/zuul.war file into your servlet container's appropriate directory (TOMCAT_HOME/webapps for Tomcat).

Have a look around the ZUUL_HOME/conf/zuul-data-config.properties file. You'll probably want to make some adjustments. By default, it's setup to run an embedded database and SMTP server for evaluation purposes. 

**Warning**
I'm still working on a longer term plan for database provisioning so this is subject to change in the final release.

_The first user to sign in should automatically be provisioned as a system administrator._ 

# Custom Security

[See the Security wiki page] (https://github.com/mcantrell/Zuul/wiki/Security)

# Other Databases

ZUUL_HOME/conf/zuul-data-config.properties has some sample configurations for other databases. It should be relatively straight forward. You'll have to drop your JDBC jar into the classpath somewhere (TOMCAT_HOME/lib for instance). If you need help, open up an issue and I'll be glad to assist.
