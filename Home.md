## What is JS-Class-Loader?

It is a javascript bundler, written in Java, that automatically detects your dependencies and builds you both a single bundle file as well as an HTML snippet of script tags that you can use in development. 

It can be used as a java servlet, as a task in your build, as a command line program, as a build step in your IDE or any other way you can think of.

**The advantages of this tool are:**

1. It is small and very fast

2. It does not require anything other than java

3. It is very simple to integrate into your app or build

4. Once it is working you can add, change or remove classes and modules without having to touch it or think about it.

**The disadvantages of this tool are:**

1. It only works if you use a Java or C# style class/package to file/folder scheme. That means you can't just add ad-hoc bits of classes to any old file. Which is just plain old good discipline anyway. 

2. It's a Java application. However there are plenty of examples of how to integrate this with other types of app server and/or editing tool. 

## Example scenario - Java/maven web app

In development mode - use JS-Class-Loader to include the script tag list for easy editing and debugging

At build time - use the Maven mojo, run it from Ant or Gradle or run it via the command line from any other build tool to generate a static bundle of all of your required js.

In production mode - use a single script tag pointing at the static bundle file which is generated at build time.

## Example scenario - PHP web app

In the IDE - add as a custom build step to Eclipse, IntelliJ or any other IDE to generate both the bundle and the list of script tags.

In development mode - use a ?debug query param to include the list of script tags, and when the param is not there, include a single script tag pointing at the bundle js file.

## Usage;

This tool has been designed with large scale Java web applications in mind, however it can be useful for other projects, even simple hobby projects using only a web server.

* [[Usage - Command line]]
* [[Usage - Java web app]]
* [[Usage - Maven]]
* [[Usage - Non-Java web app]]
* [[Usage - Apache/PHP project]]
