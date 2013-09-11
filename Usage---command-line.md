JS-Class-Loader expects to be run on a file tree containing one or more javascript source folders, each with a structure of paths and files. See [[Usage - general]] for basic info on what js-class-loader does.

To start with, you can print a list of files that would be bundled from a single source folder by cd'ing into that folder, choosing a class to act as your seed class and running:
```
java -jar /path/to/js-class-loader-1.0.jar -l -sc my.package.Loader
```

where my.package.Loader is the package and class name of a js class in your code that you want to start your dependency tree off from.

To generate a bundle of those files, remove the -l and 

Arguments:

```
-l --list - outputs a simple text listing of all of the files that would appear in the bundle, in the correct order

-sp= --source.paths= - (defaults to .} a comma separated list of source roots for your project. This may include your own javascript module roots as well as roots for already-bundled third party libraries that you want to include.

-f= --seed.files= - A comma separated list of files to look through that will act as the base of your dependency tree. If your web app layout is in configuration files that list class names, put those files into this argument.

-sc= --seed.classes= - If your app is driven from one or more code entry points that can act as the base of a dependency tree, list those here to build the bundle from those.

-c= --config-file= - The config file can set the above options as well as define things like the regex that is used to match parse-time dependencies. For more info see [[Config file]]

-b= --base-path= - Alternative base path to base all relative paths from.
```