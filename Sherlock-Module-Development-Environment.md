This page assumes an understanding of how to build and run Sherlock. It requires both the executable and dev JAR files, which are typically named `Sherlock-x.x.x.jar` and `Sherlock-x.x.x-dev.jar` respectively. Please visit the [Building & Testing Sherlock](https://github.com/DCS-Sherlock/Sherlock/wiki/Building-and-Testing-Sherlock) page for a guide to build these JAR files.

## Development Environment
The first step is setting up the development environment and an appropriate build script. A recommended `build.gradle` file can be found below or in the [Sherlock Extra](https://github.com/DCS-Sherlock/Sherlock-Extra/blob/master/build.gradle) repository.

```gradle
apply plugin: "java"

//================================================================
//          Set to current Sherlock version found in ./libs/
//          Both normal and dev jars must be in ./libs/
//================================================================
project.ext.sherlockVersion = "0.5.1"


archivesBaseName = "Sherlock-Extra"
group = 'uk.ac.warwick.dcs.sherlock'
version = "1.0"

project.ext.libsDir = "libs"
project.ext.buildDir = "build"

sourceCompatibility = 1.8
targetCompatibility = 1.8

repositories {
    flatDir {
        dirs "${project.libsDir}"
    }
    jcenter()
    mavenCentral()
}

dependencies {
    compile name: "Sherlock-${project.sherlockVersion}-dev"

    compile 'org.antlr:antlr4-runtime:4.7.2'
}

task run(dependsOn:jar) {
    doLast {
        javaexec {
            main = "-jar"
            args = ["${project.libsDir}/Sherlock-${project.sherlockVersion}.jar"]
            jvmArgs = [
                    "-Dmodules=${project.buildDir}/libs/", // Sets Sherlock to load modules from the build output directory, which loads the jar Gradle just built
                    "-Dspring.output.ansi.enabled=ALWAYS",
                    "-Dspring.profiles.active=dev"
                    ]
        }
    }
}
```

The executable and dev JAR files must be placed inside the `lib/` directory, inside the root project directory. The project directory structure should be:
```
root/
 |_ gradle/
 |_ libs/
 |   |_ Sherlock-x.x.x.jar
 |   |_ Sherlock-x.x.x-dev.jar
 |_ src/
 |   |_ main/java/...
 |_ build.gradle
 |_ gradlew
 |_ gradlew.bat

```

The `project.ext.sherlockVersion` string must be changed to match the version number `x.x.x` of the JAR files. 

## Building
Module sources should be compiled against the dev JAR file. The `./gradlew(.bat) build` command will build the sources to the `build/libs` directory.

## Running using gradle
The build script defines a command `./gradlew(.bat) run` which builds the module and runs Sherlock. The `-Dmodules=${project.buildDir}/libs/` JVM argument sets Sherlock to load modules directly from the gradle build directory. It is recommended to use this command to test a module during development, as Sherlock cannot load loose classes.


***

This guide continues in [part 2](https://github.com/DCS-Sherlock/Sherlock/wiki/Sherlock-Module-Development-Implementation)