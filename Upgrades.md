The upgrade process involves backing up and restoring any configuration changes. In the future, I'll try to drive as much of the configuration to the database as possible which will minimize upgrade efforts. 

# Database Changes

* Backup your database
* Ensure the zuul user has administrative access to its database

<blockquote>
Database changes are ran automatically during the first start up. During this time, the zuul database user will need to have administrative access to the database (which can be revoked after the deployment). 
</blockquote>

# Configuration

* Create a backup copy of WEB-INF/classes/zuul-data-config.properties
* Create a backup copy of WEB-INF/classes/security-context.xml (if modified)
* Backup any other files you may have modified
 
After the deployment is complete, you'll want to restore these files. If there are any configuration changes between versions, I will list them here.

# Deployment

* Stop Tomcat
* Remove or backup TOMCAT_HOME/webapps/zuul and  TOMCAT_HOME/webapps/zuul.war
* Deploy the new zuul.war file
* Restore any previously modified files (see last step)
* Start Tomcat

<blockquote>
This document assumes Tomcat but the process should be similar for your application server of choice.
</blockquote>