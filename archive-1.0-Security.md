<blockquote>
<h3>Legacy Documentation</h3>
This document is an archived version for version 1.0. <a href="https://github.com/mcantrell/Zuul/wiki/Security">See the current document here</a>.
</blockquote>

By default, Zuul uses OpenID as its authentication mechanism. Users will be allowed in under a guest role until they complete their profile registration. Upon registration, they will become read-only users of the system. 

# Roles

The following roles are used to secure functions of the application.

<table>
	<thead>
		<tr>
			<td>Internal Name</td>
			<td>Human Name</td>
			<td>Description</td>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>ROLE_GUEST</td>
			<td>Guest</td>
			<td>Used for login/registration workflow. Very limited access.</td>
		</tr>
		<tr>
			<td>ROLE_USER</td>
			<td>User</td>
			<td>Read only access to the application. This user is unable to decrypt values</td>
		</tr>
		<tr>
			<td>ROLE_ADMIN</td>
			<td>Admin</td>
			<td>Same rights as ROLE_USER but they can also edit settings and encrypt/decrypt values.</td>
		</tr>
		<tr>
			<td>ROLE_SYSTEM_ADMIN</td>
			<td>Sysadmin</td>
			<td>Same rights as ROLE_ADMIN but they can also edit encryption keys, manage users, etc.</td>
		</tr>
	</tbody>
</table>


# First User

In order to ease the installation process, the first user to login to the system will automatically be granted ROLE_SYSTEM_ADMIN. Subsequent users will go through the normal workflow/role assignments.

# Access Control

Zuul takes a very liberal approach to accessing the configuration services. By default, everyone is allowed to read the services. Sensitive values should be encrypted. If you decide that you'd rather tweak the settings, take a look at the URL mappings in WEB-INF/classes/security-context.xml

```xml
        <intercept-url pattern="/account/**" access="hasRole('ROLE_GUEST')"/>
        <intercept-url pattern="/settings/create**" access="hasRole('ROLE_ADMIN')"/>
        <intercept-url pattern="/settings/**/*.properties" access="permitAll" method="GET"/>
        <intercept-url pattern="/settings/**/*.json" access="permitAll" method="GET"/>
        <intercept-url pattern="/settings/**" access="hasRole('ROLE_USER')"/>
        <intercept-url pattern="/system/**" access="hasRole('ROLE_SYSTEM_ADMIN')"/>
        <intercept-url pattern="/admin/**" access="hasRole('ROLE_ADMIN')"/>
        <intercept-url pattern="/**" access="permitAll"/>
```
Please view the [Spring-Security documentation](http://static.springsource.org/spring-security/site/docs/3.1.x/reference/ns-config.html#ns-minimal) for more details.

# Custom Security

Spring-Security is a pluggable security framework which is used by Zuul. If you find that you have different security requirements than the default, you can edit the configuration files to your liking. 

For instance, if you'd rather use Active Directory with Basic Authentication you can edit the WEB-INF/classes/security-context.xml file with the following configuration:

<blockquote>
Due to the nature of how LDAP or Active Directory can be configured, your mileage may vary. You'll probably want to adjust the search paths and login credentials to match your environment and needs but this will get you started. Please check the [Spring-Security documentation] (http://static.springsource.org/spring-security/site/docs/3.1.x/reference/ldap.html) to learn more. 

If you need assistance, open and issue and I'll do my best to assist. At some point in the future, I plan on building in a more sophisticated method for configuring alternate authentication mechanisms.
</blockquote>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:s="http://www.springframework.org/schema/security"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
    http://www.springframework.org/schema/security http://www.springframework.org/schema/security/spring-security-3.1.xsd">


    <import resource="security-common-context.xml"/>
    
    <s:ldap-server
            url="#{systemProperties['zuul.ldap.url']}"
            manager-dn="#{systemProperties['zuul.ldap.username']}"
            manager-password="#{systemProperties['zuul.ldap.password']}"/>


    <bean id="ldapUserContextMapper" class="org.devnull.security.spring.LdapUserContextMapper">
        <constructor-arg>
            <map>
                <entry key="CN=Super Duper Admins,CN=Users,DC=acme,DC=com">
                    <list>
                        <value>ROLE_SYSTEM_ADMIN</value>
                    </list>
                </entry>
                <entry key="CN=Admins,CN=Users,DC=acme,DC=com">
                    <list>
                        <value>ROLE_ADMIN</value>
                    </list>
                </entry>
                <entry key="CN=Read Only,CN=Users,DC=acme,DC=com">
                    <list>
                        <value>ROLE_USER</value>
                    </list>
                </entry>
            </map>
        </constructor-arg>
    </bean>

    <s:authentication-manager id="ldapAuthenticationManager" alias="authenticationManager">
        <s:ldap-authentication-provider
                user-context-mapper-ref="ldapUserContextMapper"
                group-search-base="cn=Users,DC=acme,DC=com"
                group-role-attribute="distinguishedName"
                role-prefix="none"
                group-search-filter="member={0}"
                user-search-base="cn=Users,DC=acme,DC=com"
                user-search-filter="samAccountName={0}"/>
    </s:authentication-manager>


    <s:http use-expressions="true"
            authentication-manager-ref="authenticationManager"
            access-decision-manager-ref="accessDecisionManager">
        <s:intercept-url pattern="/account/**" access="hasRole('ROLE_GUEST')"/>
        <s:intercept-url pattern="/settings/create**" access="hasRole('ROLE_ADMIN')"/>
        <s:intercept-url pattern="/settings/**/*.properties" access="permitAll" method="GET"/>
        <s:intercept-url pattern="/settings/**/*.json" access="permitAll" method="GET"/>
        <s:intercept-url pattern="/settings/**" access="hasRole('ROLE_USER')"/>
        <s:intercept-url pattern="/system/**" access="hasRole('ROLE_SYSTEM_ADMIN')"/>
        <s:intercept-url pattern="/admin/**" access="hasRole('ROLE_ADMIN')"/>
        <s:intercept-url pattern="/assets/**" access="permitAll"/>
        <s:intercept-url pattern="/**" access="hasRole('ROLE_USER')"/>
        <s:http-basic/>
        <s:logout logout-url="/logout" logout-success-url="/"/>
    </s:http>
</beans>
```

