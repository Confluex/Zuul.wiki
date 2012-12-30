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

You can use the zuul-spring-client to simplify access to these resources if you are using the spring framework. The spring client has been moved to a top level project. The documentation is provided here:

https://github.com/mcantrell/zuul-spring-client

<hr/>

# Jasypt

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
Future versions may support stronger crypto algorithms such as PBEWithMD5AndTripleDES. This will require that the server have the <em>Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files</em> installed.
</blockquote>