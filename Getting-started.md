Before you get into integrating it into your build, server or IDE, you can try it out from the command line with these simple steps:

* Step 0: Have Java 1.7 or later installed on your computer

* Step 1: Download the latest stable release of JS-Class-Loader from the releases page

* Step 2: unpack it somewhere handy, like ~/tmp

* Step 3: cd into your web project base folder

* Step 4: copy the properties file into your current folder from here: https://github.com/damonsmith/js-class-loader/blob/master/js-class-loader/src/main/resources/js-class-loader-default.properties

* Step 5: edit the properties file and just set the sourceFolders and the seedFiles options, don't worry about the rest just yet.

* Step 6: run `java -jar ~/tmp/js-class-loader.jar --config=js-class-loader-default.properties`

Once you have it working you should see a load of javascript output. By default jscl prints to standard out.

* Step 7. run `java -jar ~/tmp/js-class-loader.jar --config=js-class-loader-default.properties --list` to see a list of the js files that are included in the bundle in order.

* Step 8. add a new js class file somewhere and reference it from some already included code and then run the bundler again. You should see that the new class file has been added to the bundle list automatically, without you having to configure it or include it anywhere.

* Step 9. See [[Usage scenarios]] for info on how to integrate the bundler properly with your project.