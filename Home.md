## Main areas in the Wiki:
* [[Getting started]]
* [[Usage scenarios]]
* [[Example projects]]
* [[Who is it aimed at?]]

## What is JS-Class-Loader?

It is a tool written in Java that looks at your javascript file trees, detects your dependencies and builds you both a single bundle file as well as an HTML snippet of script tags that you can use in development. 

It can be used as a java servlet, as a task in your build, as a command line program, as a build step in your IDE or any other way you can think of. It is designed with a fast development process in mind, you should be able to save your javascript file, hit reload in your browser and see your changes with no delays or other faffing about required.

## Advantages and disadvantages

**The advantages of this tool are:**

1. It is small and very fast

2. It does not require anything other than java

3. It is very simple to integrate into your app or build

4. Once you've got it working you can add, change or remove classes and modules without having to touch it or think about it.

**The disadvantages of this tool are:**

1. It only works if you use a Java or C# style class/package to file/folder scheme. That means you can't just add ad-hoc bits of classes to any old file. Which is just plain old good discipline anyway. 

2. It's a Java application. However there are plenty of examples of how to integrate this with other types of app server and/or editing tool. 
