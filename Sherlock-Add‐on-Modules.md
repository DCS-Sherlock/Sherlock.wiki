Sherlock is built around modular components, and allows extension modules to be easliy added to an installation by a user. Additional modules are distributed as compiled .jar files. Installed modules are loaded by Sherlock on each startup. Add-on modules can be used to add support for new languages, implement new detection methodologies or replace select existing Sherlock modules.

## Installing Modules
To install a module place the .jar file in the `{Sherlock_Data_Path}/Modules/` directory. Using the default data path the modules directory is located in:

```
Windows:   C:/Users/{username}/AppData/Roaming/Sherlock/Modules/
OSX/Linux: ~/.Sherlock/Modules/
```
If a module has any extra dependecies, place them in the `{Sherlock_Data_Path}/Modules/libs` directory

The `-Dmodules=%path%` JVM argument can be set to load modules from a custom location
