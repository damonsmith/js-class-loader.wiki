### Table of contents

* [Usage - command line](./Usage-scenarios#usage---command-line)
* [Usage - Java web application](./Usage-scenarios#usage---usage-java-web-application)
* [Usage - Maven build](./Usage-scenarios#usage-maven-build)
* [Usage - Non Java web apps](./Usage-scenarios#usage-non-java-web-apps)
* [Usage - Simple Apache project](./Usage-scenarios#usage-simple-apache-project)

---

# Usage - command line

The JS-Class-Loader jar can be executed with java to bundle a set of source trees or get diagnostics. The simplest use case is this: Download the latest js-class-loader.jar release, then go into the base of your project and run:

linux style:<br />
`java -jar ~/Downloads/js-class-loader.jar --sourcePaths=script --seedClasses=com.myproject.AppClassName`

windows style:<br />
`java -jar %HOMEPATH%\Downloads\js-class-loader.jar --sourcPaths=script --seedClasses=com.myproject.AppClassName`

Then you need to understand the basic arguments:

Either specify a properties file with all the configuration in it, like this:
java -jar js-class-loader.jar --configFile=conf/my-js-class-loader.properties

or specify each config option:
java -jar js-class-loader.jar \
     --sourcePaths="modules/module1/src,module/module2/src" \
     --seedFiles="classList.txt,types.xml,src/stuff/BaseClass.js"
\
     --scriptTagOutput=gen/script-tag-list.html
\
     --bundleOutput=gen/bundle.js

or you can both specify a config file and then override it with options.

Options:<br />
`-b=, --basePath=` - All other path arguments will be relative to this one, defaults to current directory.

`-sp=, --sourcePaths=` - Comma separated list of source folders containing class files and folders.

`-sc=, --seedClasses=` - Comma separated list of fully qualified class names to use as seeds.

`-sf=, --seedFiles=` - Comma separated list of files containing text that matches fully qualified classes.

`-l, --list` - list the files instead of generating anything

`-c=, --configFile=` - path of a config properties file to use instead of all these other arguments.

`-t=, --scriptTagOutput=` - path of the script tag list file to generate.

`-o=, --bundleOutput=` - File to write the bundle to, if not set then print to stdout.

`-b= or --basePath=/some/folder` - this defaults to the current directory, all the other path arguments will be relative to this.

`-sp= or --sourcePaths=js/*/src,lib/*` - this a list of path wildcards where the base javascript source 

# Usage - Java web application


# Usage - Maven build


# Usage - Non Java web apps


# Usage - Apache project