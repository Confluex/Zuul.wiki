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

# LDAP and Active Directory Authentication

In order to enable LDAP authentication, edit the  WEB-INF/classes/security-context.xml

**Disable Open ID**
* Comment out the import for security/security-openid.xml
* Comment out the section which says Open ID Configuration inside the http element

**Enable LDAP**
* Uncomment the security/security-ldap.xml
* Uncomment the section that says LDAP Configuration inside the http element

The LDAP server configuration should be in the ldap.properties file which you copied into your server's classpath during [Installation](Installation). This file will need to be edited to match your environment.
