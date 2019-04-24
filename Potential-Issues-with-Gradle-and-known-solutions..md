# Gradle is looking in the JRE folder for the JDK installation:
In the same folder as the grade scripts (The top level folder as of writing this) create a file called gradle.properties, which directs gradle to your JDK path. The contents should look like this:

`org.gradle.java.home=C:\\Program Files\\Java\\jdk-11.0.2`

Where the file path is the path to your JDK installation and every \ is escaped.
Now run gradlew as instructed and it should correctly find the JDK for compilation.

# Common solutions for spring errors during initial run or a recompile 
Sometimes the gradle build or bootRun commands will result in a spring exception printed to the terminal. Generally this can be easily fixed by one of two things.

1) Delete the Sherlock database files, in windows these can be found in 

`AppData\\Roaming\\Sherlock`

All files in this folder will be regenerated upon a successful build, however removing these files will result in the loss of cross session data.

2) Delete the build folder, gradle sometimes does not remove files from it's temporary folders correctly on a rebuild. Regenerating this folder will take some time however it often solves compile issues and results in no data loss.

The build folder should be in the same directory as the gradle script.