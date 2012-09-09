Zuul provides RESTful web services to render configurations for your applications. Configurations can be accessed via URL conventions.

<pre>
http://mydomain/zuul/settings/{environment}/{config-name}.{extension}
</pre>

# Example URLS

**HTML**

<pre>
http://mydomain/zuul/settings/dev/hr-services-config
http://mydomain/zuul/settings/qa/hr-services-config
http://mydomain/zuul/settings/qa/hr-services-config
</pre>

**Java Properties**
<pre>
http://mydomain/zuul/settings/dev/hr-services-config.properties
http://mydomain/zuul/settings/qa/hr-services-config.properties
http://mydomain/zuul/settings/qa/hr-services-config.properties
</pre>

**JSON**
<pre>
http://mydomain/zuul/settings/dev/hr-services-config.json
http://mydomain/zuul/settings/qa/hr-services-config.json
http://mydomain/zuul/settings/qa/hr-services-config.json
</pre>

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
    <zuul:properties id="appDataConfig" host="localhost" config="app-data-config" port="8081" environment="prod">
        <zuul:file-store/>
    </zuul:properties>
</beans>
```

# Jaspyt
If you prefer
