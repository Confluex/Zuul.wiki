Zuul is a free, open source web application which can be used to centralize and manage configuration for your internal applications. It enables your operations team to control changes and your developers a centralized place to organize settings. 

# Download 

[See the installation page for download and configuration instructions.](https://github.com/mcantrell/zuul/wiki/Installation)

# Features

* Encryption for sensitive values (PGP, AES, Triple DES, and DES)
 - PGP only supports public key, no decryption operations are possible on the server
* OpenID or LDAP Authentication
* Role based access control 
* Isolated configurations by environment (qa, dev, prod, etc.)
* RESTful web services for easy client integration
 - JSON
 - Java Properties
* [Spring Client for Java Applications](https://github.com/mcantrell/zuul-spring-client)
 - Custom Namespace
 - Disk caching for offline development or system down status
* Auditing
* Searching
* Environmental role restrictions

# Road Map

* Configuration Hierarchies
* Client access analysis (to see dependencies)
* Spring profile support
* More client APIs


[Project Homepage](http://devnull.org/)

# Client Integration

To integrate your applications, see the following pages:

* [Client Integration] (https://github.com/mcantrell/Zuul/wiki/Client-Integration)
* [Encryption] (https://github.com/mcantrell/Zuul/wiki/Encryption)

# Authentication and Authorization

See the [Security] (https://github.com/mcantrell/Zuul/wiki/Security) page.




