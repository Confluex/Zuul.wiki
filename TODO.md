Release Candidate TODO List:

* Work on documentation
* Finish SSO integration with other Login Providers (currently only works with Google and Yahoo)
* CRUD pages to customize environments (dev/qa/prod are hard coded right now)
* Implement Liquibase from initial database installation/population
* Externalize more of the configuration into ZUUL_HOME
 - Provide LDAP/Active Directory alternative login
 - Provide other database examples (mysql, mssql, etc.)
* ~~~Improve data model constraints, validations, indexes, etc.~~~
* Get artifacts released to Maven Central Repo