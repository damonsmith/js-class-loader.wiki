JS-Class-Loader aims to work as an invisible extra build step, generating a bundle and tags file whenever javascript or related files change without needing extra tools or apps or servers. In eclipse with Maven and the M2E plugin this is easy, you can just add JSCL to your maven build and eclipse M2E will notice it and generate your bundle. In IntelliJ it's not so easy, you can't tell intelliJ to run a maven plugin or anything else as part of it's update resources task, without building an intelliJ plugin. Which I haven't done yet. The best process I've gotten to is to go to the maven steps, save process-resources as a build config and then you can just hit Ctrl-F5 to generate the bundle. It's not seamless though and it depends on the build config being there.
For Eclipse without maven and other IDEs it's fairly straightforward to add a custom builder that runs when you save JS, each known way will be listed below, but none of them will be considered truly satisfactory until  you can add something to your build config that tells the IDE to generate the bundle. The only satisfactory workflow for new developers is to import the project, build it and run it, without having to setup extra builder configs.

Status of JSCL integration in IDEs:
- **Any IDE with JSCL Servlet** - The java servlet takes care of bundling so you don't need to use IDE integration.
- **Eclipse with M2E** - add the xml from the maven-build-example to your pom and set up the config.
- **Eclipse** - add a custom builder that runs JS-Class-Loader when building
- **IntelliJ with a Maven project** - Save Maven process-resources as a build config and run it to generate bundle.
- **IntelliJ without maven** - create a build config to run the command line bundler, run it to generate
- **IntelliJ derivatives (WebStorm, PHPStorm, RubyMine, etc)** - as above, create a build config and run it when you want to generate.
- **Visual Studio** - never tried it, if anyone wants to try porting to C# I'd be glad to help

