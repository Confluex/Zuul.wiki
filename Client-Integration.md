Zuul provides RESTful web services to render configurations for your applications. Configurations can be accessed via URL conventions.

<pre>
http://mydomain/zuul/settings/{environment}/{config-name}.{extension}
</pre>

# Example URLS

**HTML**

<pre>
http://mydomain/zuul/settings/dev/hr-services-config
http://mydomain/zuul/settings/qa/hr-services-config
http://mydomain/zuul/settings/prod/hr-services-config
</pre>

**Java Properties**
<pre>
http://mydomain/zuul/settings/dev/hr-services-config.properties
http://mydomain/zuul/settings/qa/hr-services-config.properties
http://mydomain/zuul/settings/prod/hr-services-config.properties
</pre>

**JSON**
<pre>
http://mydomain/zuul/settings/dev/hr-services-config.json
http://mydomain/zuul/settings/qa/hr-services-config.json
http://mydomain/zuul/settings/prod/hr-services-config.json
</pre>
<hr/>

# Spring Client

You can use the zuul-spring-client to simplify access to these resources if you are using the spring framework.

**Maven Dependency**
```xml
<groupId>org.devnull</groupId>
<artifactId>zuul-spring-client</artifactId>
<version>1.0-SNAPSHOT</version>
```

**context.xml**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:zuul="http://www.devnull.org/schema/zuul-spring-client"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="
http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
http://www.devnull.org/schema/zuul-spring-client http://www.devnull.org/schema/zuul-spring-client-1.0-SNAPSHOT.xsd
http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.1.xsd">


    <context:property-placeholder properties-ref="appDataConfig"/>
    <zuul:properties id="appDataConfig" config="app-data-config" environment="prod">
        <zuul:file-store/>
    </zuul:properties>
</beans>
```

There are a variety of strategies for configuring the environment property (Spring expression language, properties files, environment variables, etc.). Get creative. I'll post some examples if I get some time. 

<hr/>

**zuul:properties attributes**
<table>
	<thead>
		<tr>
			<th>Attribute</th>
			<th>Description</th>
			<th>Default</th>
			<th>Required</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>config</td>
			<td>Name of the configuration to render</td>
			<td>n/a</td>
			<td>true</td>
		<tr>
		<tr>
			<td>host</td>
			<td>DNS or IP address of the zuul server</td>
			<td>localhost</td>
			<td>false</td>
		<tr>
		<tr>
			<td>port</td>
			<td>TCP port where the server is running</td>
			<td>80</td>
			<td>false</td>
		<tr>
		<tr>
			<td>context</td>
			<td>URI path to the root zuul application</td>
			<td>/zuul</td>
			<td>false</td>
		<tr>
		<tr>
			<td>environment</td>
			<td>Which environment set to retrieve</td>
			<td>dev</td>
			<td>false</td>
		<tr>
		<tr>
			<td>http-client-ref</td>
			<td>Reference to a custom httpcomponents http-client</td>
			<td>A default client is created by default. You can override if needed</td>
			<td>false</td>
		<tr>
	</tbody>
</table>
<hr/>

**zuul:file-store attributes**

The zuul:file-store element is optional. It caches copies of the files (with encrypted values) to the local filesystem. If configured, it will be used as a backup strategy if the zuul web services are unavailable. 

_If left un-configured, the application will throw an exception upon startup if the service is not available._

<table>
	<thead>
		<tr>
			<th>Attribute</th>
			<th>Description</th>
			<th>Default</th>
			<th>Required</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>path</td>
			<td>File Resource to contain the cached files.</td>
			<td>Uses the java.io.tmp system property by default</td>
			<td>false</td>
		<tr>
	</tbody>
</table>
<hr/>

**Decryption**

If you have encrypted properties, you'll need to configure the password. This is currently read from the system environment variable: ZUUL_PASSWORD. 

One convenient way of configuring this is to simply start your server with the configuration option.

<pre>
-DZUUL_PASSWORD=badpassword1
</pre>

This isn't the most secure but it works. Alternately, you could set the system environment variable pragmatically before the spring bootstrap runs. Ultimately, this is more secure but still not perfect. I'm still working on ideas for making this password exchange more secure. 
<hr/>

# Jaspyt

If you prefer you can use the [Jasypt](http://www.jasypt.org/) java API directly.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:encryption="http://www.jasypt.org/schema/encryption"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
http://www.jasypt.org/schema/encryption http://www.jasypt.org/schema/encryption/jasypt-spring31-encryption-1.xsd">

    <encryption:string-encryptor id="encryptor" password="badpassword1"/>
    <encryption:encryptable-property-placeholder
            location="http://localhost:8081/zuul/settings/prod/app-data-config.properties"
            encryptor="encryptor"/>

</beans>
```

If you aren't using spring, you can configure the properties file directly from their API. Take a look at their docs until I can get time to provide an example.
<hr/>

# Non-Java Clients

Accessing the json or properties file with the language or API of your choice should be straight forward.  The values are encrypted with PBEWithMD5AndDES and encoded with Base64.

<blockquote>
Future versions may support stronger crypto algorithms such as PBEWithMD5AndTripleDES. This will require that the server have the [Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files] (https://www.google.com/search?q=Java+Cryptography+Extension+(JCE)+Unlimited+Strength+Jurisdiction+Policy+Files) installed.
</blockquote>

