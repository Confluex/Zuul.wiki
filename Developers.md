In order to build SNAPSHOTS of this  project, you'll need to add the sonatype repo in your settings.xml or in your maven proxy (if you have one).

<blockquote>
Sonatype frowns upon adding repositories to POM files for Centro Repo synchronization. Since this project deploys the spring-client to the central repo, I'm refraining from adding it to the parent pom. If anyone really wants it, we can add a profile which includes this repository so you don't have to modify your settings.xml but you'll obviously have to run the builds with the appropriate maven profile switch.
</blockquote>

```xml
<repository>
	<id>sonatype-snapshots</id>
	<name>Sonatype OSS Maven Repo (snapshots)</name>
	<url>https://oss.sonatype.org/content/repositories/snapshots/</url>
	<snapshots>
		<enabled>true</enabled>
	</snapshots>
	<releases>
		<enabled>false</enabled>
	</releases>
</repository>
```

After setting up the repository, a typical mvn install or mvn test should work.