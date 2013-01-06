<blockquote>
<strong>Under Construction</strong>: I'm still working on this documentation. I should have more details available soon. 
</blockquote>

Zuul utilizes PBE (Password Based Encryption) algorithms from the JCE (Java Cryptography Extension) and [Bouncy Castle](http://www.bouncycastle.org/) via the [Jasypt](http://www.jasypt.org/) API.

The Zuul server and [spring client](https://github.com/mcantrell/zuul-spring-client) are both bundled with everything except for the JCE Policy files. You'll need to [download](http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html) and install them into your JAVA_HOME/jre/lib/security directory.

If you're using Jasypt directly or using another language such as Node.js, Ruby, etc., The following details will help you get started. I'm working on a Node.js client which should be available soon.

# Algorithms

By default, every JVM is able to do simple encryption. Without any modifications, any java client can use DES encryption but it's no longer considered secure due to its small key size. Zuul has the ability to use stronger algorithms but the server and clients will have extra dependencies.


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

<blockquote>The PBE algorithms inside the JCE hide the details but if you're not using a Java Client, the following information may be useful for integrating your client into Zuul. I'll do my best to explain this to the extent of my knowledge.</blockquote>

Essentially, algorithms must have a key of x bits and should be relatively random. Using passwords as keys posses two problems:

 - They probably aren't going to match the number of bits you'll need to create a key
 - They're based on a limited number of characters which restricts the amount of randomness available even if you have a super, duper, really great password.

To overcome this limitation, RSA Labs created a few specs such as [PKCS#5](http://www.rsa.com/rsalabs/node.asp?id=2127) which outlines how to create cryptography keys from passwords with increased security.

Essentially, the password is combined with a salt (usually random bits). This is then fed through a hashing algorithm many (1000+) times to create the secret key via a Key Derivation Function (KDF). The salt, hashing algorithm and iteration counts are not considered to be secret and may be freely exchanged.

The encrypted values produced by Jasypt (and thus Zuul) are are prefixed with the salt (usually 8 or 16 bytes depending on the algorithm requirements). They are then Base64 encoded. Decrypting the results goes something like this:

- Convert the Base64 string to bytes
- Strip off the first 8 or 16 bytes as the salt
- Keep the remaining bytes for the encrypted payload
- Invoke the KDF function with the salt, iteration count and the password to create the secret key.
- Use the secret key to decrypt the encrypted payload

TODO document KDF functions and examples in various languages.