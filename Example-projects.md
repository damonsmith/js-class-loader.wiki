In the source tree there are a few different example projects:

## jscl-maven-build-example

This example uses JSCL as a maven build-time dependency, which means that the javascript bundle is built when the maven resources phase runs. The maven plugin part of JSCL also instructs eclipse M2E to generate the bundle on full and incremental builds, so anyone using eclipse with M2E should be able to open this module as a project, make changes to js files and see the bundle change automatically.

See [[Eclipse, IntelliJ and other IDEs]] for more info on IDEs and how to integrate with them.

## jscl-maven-servlet-example

This example has the JSCL servlet set up in the web.xml file, so there is no build time work to be done. The servlet will bundle everything at request time and serve it. For large codebases this is an inefficient way to serve javascript, as the servlet does not cache anything and will re-read and recalculate dependencies for every request.

## jscl-gradle-servlet-example

This example has a very simple gradle runtime dependency on JSCL which is used to bundle and serve js files.



.. more examples to come.