This is a continuation of [part 1](https://github.com/DCS-Sherlock/Sherlock/wiki/Sherlock-Module-Development-Environment), and assumes you have a function build and test environment.

## Main class
The core of any Sherlock module is the main class. This is a class annotated with the `@SherlockModule` annotation, which allows Sherlock to identify and load it. A skeleton of a main class is shown below. The three methods with the `EventHandler` annotation will be called during the pre-initialisation, initialisation and post-initialisation phases of the startup procedure. They should be used to register any implementations of API components using calls to `SherlockRegistry.register...`. It is critical that calls to `SherlockRegistry` are executed in the correct phase, to avoid errors during the startup process and to ensure compatibility with other modules

The exact content of each of the phases is covered in their corresponding sections. For a detailed description of the individual components see [part 3](https://github.com/DCS-Sherlock/Sherlock/wiki/Sherlock-Module-Development-Components).

```java
@SherlockModule
public class YourModule {

	@EventHandler
	public void preInitialisation(EventPreInitialisation event) {

	}

	@EventHandler
	public void initialisation(EventInitialisation event) {
	
	}

	@EventHandler
	public void postInitialisation(EventPostInitialisation event) {
	
	}
}
```

## Pre-Initialisation Phase
The pre-initialisation phase is the first phase of preparing the modules. It should be used to register the components that the initialisation phase depends on. The three calls to SherlockRegistry which should be executed in the pre-initialisation phase are:
```java
SherlockRegistry.registerLanguage(String name, Class<? extends Lexer> lexer)

SherlockRegistry.registerDetectionType(DetectionType detectionType)

SherlockRegistry.registerAdvancedPreProcessorGroup(Class<? extends IAdvancedPreProcessorGroup> preProcessorGroup)
```

## Initialisation Phase
The initialisation phase registers the remaining components to the Sherlock engine. The four calls to SherlockRegistry which should be executed in the initialisation phase are:
```java
SherlockRegistry.registerAdvancedPreProcessorImplementation(String groupClassPath, Class<? extends IAdvancedPreProcessor> preProcessor)

SherlockRegistry.registerDetector(Class<? extends IDetector> detector)

SherlockRegistry.registerGeneralPreProcessor(Class<? extends IGeneralPreProcessor> preProcessor)

SherlockRegistry.registerPostProcessor(Class<? extends IPostProcessor> postProcessor, Class<? extends AbstractModelTaskRawResult> handledResultTypes)
```
## Post-Initialisation Phase
The post-initialisation phase has no specific registration functions. It is available for any final operations during the setup process if it is required.
***

This guide continues in [part 3](https://github.com/DCS-Sherlock/Sherlock/wiki/Sherlock-Module-Development-Components).