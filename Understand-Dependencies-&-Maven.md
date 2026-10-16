 ## Installation

1. Download Maven 3.10.0: [here](https://maven.apache.org/download.cgi#Maven39x)
2. Add to the environment variables in PATH, the path to the bin in the downloaded binary folder.
3. Next test if its correctly installed with : `mvn -v`

## Maven Phases

Although hardly a comprehensive list, these are the most common default lifecycle phases executed.

* `validate` : validate the project is correct and all necessary information is available
* `compile` : compile the source code of the project
* `test` : test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed
* `package` : take the compiled code and package it in its distributable format, such as a JAR.
* `integration-test` : process and deploy the package if necessary into an environment where integration tests can be run
* `verify` : run any checks to verify the package is valid and meets quality criteria
* `install` : install the package into the local repository, for use as a dependency in other projects locally
* `deploy` : done in an integration or release environment, copies the final package to the remote repository for sharing with other developers and projects.

There are two other Maven lifecycles of note beyond the default list above. They are
* `clean`: cleans up artifacts created by prior builds
* `site` : generates site documentation for this project

## Dependencies

### Basics

1. `spring-boot-starter-webmvc` : Spring MVC.

### Dev dependencies 

1. `spring-boot-maven-plugin` : Build Jar archive (nested)
2. `spring-boot-starter-webmvc-test`
