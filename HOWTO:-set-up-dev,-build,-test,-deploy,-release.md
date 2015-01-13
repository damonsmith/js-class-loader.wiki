## Set up dev:
1. Install Java 7 or greater
2. Install maven 2 or greater
3. clone repository so that the base folder of the repo is called js-class-loader-parent
4. cd into js-class-loader-parent, run `mvn install`

### For eclipse:
1. in base folder, run mvn eclipse:eclipse
2. start eclipse, go to File->Import->General->Existing Projects
It should find the parent, js-class-loader and js-class-loader-mojo projects
I usually just open the js-class-loader project and the js-class-loader mojo project, but not
the parent project.

## Build: 
To build a version of the jar for testing run mvn install again in the parent folder. Then run it or copy it from js-class-loader-parent/js-class-loader/target/js-class-loader-1.x.x-SNAPSHOT.jar to wherever you want.

## Test:
1. Build the jar as above, run java -jar <location of jar> --help, make sure that works.
2. Go into jscl-maven-build-example, open the pom.xml in there and make sure it uses the latest snapshot version
3. run `mvn clean install` in there, check if target/jscl-maven-build-example/gen/bundle.js exists and all the other files in there exist and have the right stuff in them.

###TODO - insert more info about testing with command line, gradle and servlet versions.

## Testing in Eclipse web IDE:

## Release:
edit your `~/.m2/settings.xml` file, make sure you have the following
```xml
<settings>
  <servers>
    <server>
      <id>sonatype-nexus-staging</id>
      <username>damonsmith</username>
      <password>your-sonatype-jira-pwd</password>
    </server>
    <server>
      <id>sonatype-nexus-snapshots</id>
      <username>damonsmith</username>
      <password>your-sonatype-jira-pwd</password>
    </server>
  </servers>
  <profiles>
    <profile>
      <id>javadoc-fix</id>
      <properties>
        <maven.javadoc.failOnError>false</maven.javadoc.failOnError>
      </properties>
    </profile>
  </profiles>

  <activeProfiles>
    <activeProfile>javadoc-fix</activeProfile>
  </activeProfiles>

</settings>
```
Then also make sure you have a published gpg key. This is a bit out of scope for this doc but try signing something with `gpg -ab some.file.txt` and see if that works.

then run 
`mvn release:prepare`
this will update the version number in the pom and make sure everything is ready. If that is successful then run 
`mvn release:perform`
which will do the build and upload the new artifact to oss.sonatype.com and end up on Maven Central repository.


