# Gradle is looking in the JRE folder for the JDK installation:
In the same folder as the grade scripts (The top level folder as of writing this) create a file called gradle.properties, which directs gradle to your JDK path. The contents should look like this:

`org.gradle.java.home=C:\\Program Files\\Java\\jdk-11.0.2`

Where the file path is the path to your JDK installation and every \ is escaped.
Now run gradlew as instructed and it should correctly find the JDK for compilation.