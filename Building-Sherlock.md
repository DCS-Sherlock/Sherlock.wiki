# Building
To build Sherlock use `gradlew(.bat) build`.

The standard and development JARs, along with the WAR file for running Sherlock on a server, will be built into the `./build/out` directory.

# Running/Testing
The compiled jar is executable and can be run either by double clicking in most operating systems, or using the `java -jar Sherlock-x.x.x.jar` command.

Alternatively, Sherlock can be run directly within the gradle environment using the command `gradlew(.bat) bootRun`, this has no prior requirements, does not require or produce jar/war files and can be run directly on a fresh clone of the repo. This command enables more detailed logging to console, which can also be achieved using the VM option: `-Dspring.output.ansi.enabled=ALWAYS -Dspring.profiles.active=dev`.

SherlockClient should be used as the starting class in a development environment. The image below shows the VM options for running the SherlockClient class in IntelliJ.
![IntelliJ's Run/Debug Configurations Window](https://i.imgur.com/tYWgbrs.png)
`-Dspring.output.ansi.enabled=ALWAYS -Dspring.profiles.active=dev` enables more detailed logging to the console.

Adding the `webdev` profile to the active profiles list enables the extra settings found in the `src/resources/application-webdev.properties` file. Currently it enables the following:
* Spring will automatically reload the templates stored in `/src/main/resources/templates/`. Please note that this will cause Spring to fail to load any templates if the working directory is not set to the root of the repo.
* Spring will automatically reload the resources stored in `/src/main/resources/static/`. Please note the same issue mentioned above occurs if the working directory is not set correctly.
* The H2 Console will be enabled and accessible from http://localhost:2218/h2-console

The website is different if Sherlock is deployed to a server compared to when it runs locally. Therefore, if you would like to test the server interface without deploying Sherlock to a server, you need to add additional VM options.
![IntelliJ IDEA's Run/Debug Configurations Window](https://i.imgur.com/dgYa0dd.png)
`-Doverride=True` tells Sherlock to force the website to believe it has been deployed to a server.

# CSS and JavaScript
This project uses Sass (https://sass-lang.com/) to compile the CSS files for the web interface, the Sass files are stored in `src/main/sass`. The original JavaScript files are stored in `src/main/javascript`. Please do not edit the CSS or JavaScript files in `src/main/resources/static`, any changes you make to these files will be overwritten. Gradle will automatically compile the CSS files and minify the Javascript files when you run `gradlew(.bat) build`.

If you would like to compile the CSS files without running the build command, please run `gradlew(.bat) sassCompile`.

If you would like to combine and minify the JavaScript files, please run `gradlew(.bat) minifyJs`.