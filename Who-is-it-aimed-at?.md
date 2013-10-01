Many developers in the world of Javascript would argue that using old fashioned classes and inheritance is outdated in your modern scripting language. Especially in projects that require little more than to import some third party libraries and then write some definitions and customisations to glue it all together.

Often a reason for the anti-OO attitude is that it is hard to write OO javascript well, the tools don't exist and therefore trying to trawl your way through the code to find or create the class definitions is time consuming and error prone. It might seem much simpler to just write some simple ad-hoc objects, glue together some libs and bang out a working prototype in no time.

However the approach that works for a prototype doesn't usually work for a large codebase, and this tool is designed for developers who want to build a large javascript codebase properly, using all of the concepts and structure of object orientation in their code. It automates away the class management part in the same way that other IDEs and build tools would.

The ideal user of this tool is a team who are working on a big java web application, have been structuring their Javascript in a class/package structure already and manually managing the bundling config, and who would value a tool that makes their javscript file management problem go away.

Non java projects that have a large codebase of javascript that is structured this way might find that the invisible and automatic dependency management bit is worthwhile enough to use on their project even though they're not java developers and it involves lots of new software.

For other projects that haven't structured their code this way, this tool could be useful as the basis of a big refactor but if there is a lot of code then it will most likely be difficult and time consuming.

Also, for small projects and prototypes, JS-Class-Loader will provide a load of simple example projects for common IDEs servers and build systems that can just be unwrapped and used. Small projects starting out as 5 classes can grow to hundreds of classes without ever having to worry about js loading.

