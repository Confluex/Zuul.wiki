<blockquote>
<strong>Under Construction</strong>: I'm still working on this documentation. I should have more details available soon. 
</blockquote>

Zuul utilizes PBE (Password Based Encryption) algorithms from the JCE (Java Cryptography Extension) and [Bouncy Castle](http://www.bouncycastle.org/) via the [Jasypt](http://www.jasypt.org/) API.


# Algorithms

By default, every JVM is able to do simple encryption. Without any modifications, any java client can use DES encryption but it's no longer considered secure due to its small key size. Zuul has the ability to use stronger algorithms but the server and clients will have extra dependencies.

The Zuul server and [spring client](https://github.com/mcantrell/zuul-spring-client) are both bundled with everything except for the JCE Policy files. You'll need to [download](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html) and install them into your JAVA_HOME/jre/lib/security directory.

If you're using Jasypt directly or using another language such as Node.js, Ruby, etc., The following details will help you get started. I'm working on a Node.js client which should be available soon.

**AES (Bouncy Castle)**

- Name: PBEWITHSHA256AND128BITAES-CBC-BC
- Requirements: [Bouncy Castle API](http://www.bouncycastle.org/) and [JCE Unlimited Strength Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html)
- Hashing Algorithm: SHA256
- Hashing Iterations: 1000

**Triple DES (Bouncy Castle)**

- Name: PBEWithSHAAnd2-KeyTripleDES-CBC
- Requirements: [Bouncy Castle API](http://www.bouncycastle.org/) and [JCE Unlimited Strength Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html)
- Hashing Algorithm: SHA2 (TODO: verify which size)
- Hashing Iterations: 1000

**Triple DES (JCE)**

- Name: PBEWithMD5AndTripleDES
- Requirements: [JCE Unlimited Strength Policy Files](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html)
- Hashing Algorithm: MD5
- Hashing Iterations: 1000

**DES (JCE)**

- Name: PBEWithMD5AndDES
- Requirements: none (but not secure)
- Hashing Algorithm: MD5
- Hashing Iterations: 1000

# Java PBE Details

TODO document how passwords, salts, iteration vectors and hashing works.