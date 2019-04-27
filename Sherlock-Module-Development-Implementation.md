This is a continuation of [part 1](https://github.com/DCS-Sherlock/Sherlock/wiki/Sherlock-Module-Development-Environment), and assumes you have a function build and test environemnt.

## Main class
The core of any Sherlock module is the main class. This is a class annotated with the `@SherlockModule` annotation, which allows Sherlock to identify and load it. A skeleton of a main class is shown below. The three methods with the `EventHandler` annotation will be called during the pre-iniitilisation, initilisation and post-initilisation phases of the startup procedure. They should be used to register any implementations of API componenets using calls to `SherlockRegistry.register.....`. The exact content of each of the phases is covered the their corresponding sections.

```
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