These settings can be used either on the command line or inside a config file. For any real projects you should set up these settings once inside a js-class-loader.properties file.

###basePath

This is the base folder of your web app, think of it as the location of your source index.html file. It defaults to the current folder and for Maven builds it defaults to the src/main/webapp folder. 

If you have created an eclipse web app project you will need to set this to the full path to your WebContent folder.

This setting is only used as a base to hang the relative sourcePaths and seedFiles path settings from.

###sourcePaths

A comma separated list of the paths where your js source trees live.

A simple js project might just have one tree of files in a folder called src, script or js in the base folder of your project. In that case just set this to src or js or whatever that folder is called, it will be relative to the basePath setting above.  

For larger projects you often have source code broken up into modules, where each module folder has it's own js source tree. JS-Class-Loader supports rich wildcards, so an example larger project config would be 

`sourcePaths=js/lib/*,js/modules/*`

and for even more involved codebases you might have a folder of modules, each of which has it's own source folder, and then external libraries inside a thirdparty/src folder:

`sourcePaths=thirdparty/src,modules/*/src`

That way you can add and remove modules without having to think about your JSCL configuration.

### seedClasses

This is a list of fully qualified class names that you want to start your dependencies from. If you know that you are always going to start your application by constructing a class called com.myproject.ApplicationEntry then you can set this to:

`seedClasses=com.myproject.ApplicationEntry`

and the bundler will find and package all dependencies. It is a comma separated list so you can add as many as you like here.

### seedFiles

If the seedClasses setting isn't flexible enough for you (i.e. you choose which class to start based on config, or you want to include a range of different apps in the one bundle, you can specify any sort of text files here and they will be parsed to find class references, so if you have a layout xml file that contains

'
<app1><class>com.myproject.ShoppingApp</class></app>
'

then JS-Class-Loader can parse it and will match the "com.myproject.ShoppingApp" string in there, and use that class as one of the seed classes.

### scriptTagOutput

The script tag html file is designed only to be used in dev, where you don't care about the number of assets loaded and just want js source in the browser to match the source files line-for-line.

This setting is the absolute path to generate the script tag html snippet file at. It defaults to gen/scripts.html, and for maven projects it defaults to target/<appname>/gen/scripts.html.

If you use a relative path then it will be relative to the **basePath**, if you use an absolute path then it will be treated as such.

### bundleOutput

This is the path and filename at where the bundle will be generated. As above, relative paths will be relative to **basePath** and absolute paths will be absolute.

