This is a continuation of [part 2](Sherlock-Module-Development-Implementation), and assumes you have an understanding of how to create a main class for your module and how to properly register components with the SherlockRegistry.

## Language
Sherlock supports any language that an Antlr v4 lexer can be provided for. Information on developing Antlr lexers can be found in the [Antlr documentation](https://github.com/antlr/antlr4/blob/master/doc/index.md). 

Each language can have an unlimited number of associated lexers, calling `SherlockRegistry.registerLanguage(String name, Class<? extends Lexer> lexer)` for an existing language name will add the lexer class to the lexers for that language. Sherlock will automatically choose the most appropriate lexer from those available. Language names are not case sensitive, so "Java" and "java" are the same language. Sherlock will determine which languages each detector supports automatically based on its preprocessing and lexer requirements. For more information see the preprocessing section

## Preprocessing
Preprocessors format the raw source files so that they can be used by a detector. General preprocessors perform tokenise the file, and can perform simple functions including removing blank lines, whitespace and comments. More complex advanced preprocessors can parse the source files, which could be used for many different functions, including extracting variable, method and field names.

### General
General preprocessors are written using the `IGeneralPreProcessor` interface. They are registered to Sherlock using `SherlockRegistry.registerGeneralPreProcessor(Class<? extends IGeneralPreProcessor> preProcessor)`. Multiple general preprocessors can be chained together, and tokens will be passed along the chain. They define a required specification for lexer channels, and all lexers, and by extension languages, which conform to this specification are supported. See the Antlr documentation for details on lexer channels.

### Advanced
Advanced preprocessors implement the `IAdvancedPreProcessor` interface, and registered using the `SherlockRegistry.registerAdvancedPreProcessorImplementation(String groupClassPath, Class<? extends IAdvancedPreProcessor> preProcessor)`. Advanced preprocessors are implemented for a specific lexer, and only work with that lexer. They are therefore limited to a single language. Advanced preprocessor groups are used to group implementations which perform the same function on different lexers together, giving them multiple language support. Modules can add advanced preprocessors to groups defined in other modules. The `IAdvancedPreProcessorGroup` interface has no content, and acts as a label for organisational purposes. Advanced preprocessors must be assigned to a group, as shown by the registration method, the string is the classpath for the group class. Groups are registered using `SherlockRegistry.registerAdvancedPreProcessorGroup(Class<? extends IAdvancedPreProcessorGroup> preProcessorGroup)`. If a group does not exist then the preprocessor is not registered. Groups can be checked during the setup process, and where possible suitable existing groups should be used, if non are available then a new group should be added.

## Detection
Detectors are the core algorithmic implementation of plagarism detection, they group suspected plagarised lines from source files. To register a detector use `SherlockRegistry.registerDetector(Class<? extends IDetector> detector)`. The registered detector will become available in the UI to add to templates, see the [User guide](https://github.com/DCS-Sherlock/Sherlock/wiki/User-Guide#job-templates) for more information on using detectors. 

### Basic Structure:
As the detectors employ threads the "main" function should be written inside the `YourDetectorWorker` execute method. This class should extend `PairWiseDetectorWorker<YourRawResult>`, and exist as a subclass to the detector class which should also extend `PairwiseDetector<YourDetectorWorker>`.
The detectors constructor should reference the super constructor with a display name, description, the Worker object reference, and the list of the preprocesssor objects you want to use. The folder containing the default preprocessors can be found in `uk.ac.warwick.dcs.sherlock.module.model.base.preprocessing`. The worker object is referenced in the form `YourDetectorWorker.class`, and the preProcessing Strategies are referred to by a set of arguments each of the form `PreProcessingStrategy.of("reference string", PreProcessorName.class)`. The chosen preprocessor objects determine the languages that each detector supports.

More advanced detectors can be written by extending the `Detector<YourDetectorWorker>` and `DetectorWorker<YourRawResult>` classes. This gives more freedom to control the exact scope and functionaily of each worker. Use the implementation of `PairwiseDetector` and `PairWiseDetectorWorker` as examples of how to extend these classes.

### Getting Input:
Currently the input comes as a Java List of IndexedStrings in the form of each line as a single string with an attached line number. This list can be acquired from the `file1` or `file2.getPreProcessedLines` function (`file1` and `file2` are stored in the detector worker and are defined in the extended worker class). This function takes a single argument, a string defining the type of preprocessor to be used. The used string is user defined during initialisation as explained in "Basic Structure" Above.

### Returning Output:
The output should be returned by setting `this.result` where appropriate in the execute method. The type of the output can be any Type that extends `AbstractModelTaskResult`, this allows the passing of custom output data if desired, and data can be added to it using the put method. By default the output object will be a set of pairs. The object informs the files and each pair will contain the start and end lines of the two matched sections of code.

## Postprocessing

The postprocessor turns the results from the detector workers into a format which can be stored by the Sherlock back-end database. They are registered using the `SherlockRegistry.registerPostProcessor(Class<? extends IPostProcessor> postProcessor, Class<? extends AbstractModelTaskRawResult> handledResultTypes)` method call, and are explicitly mapped to an `AbstractModelTaskRawResult` implementation. Postprocessors must tag its output with detection types. Several default detection types are included in the API, but more can be added using the 

All postprocessors must implement `IPostProcessor<YourRawResult>` and implement the `processResults` function, which will take in a list of files and a list of all raw result objects generated by detection.
Currently these pairs must be processed into a set of groups, first a new `ModelTaskProcessedResults` object should be made, then for each group a new group object can be requested using `addGroup()`.
Each group must have a comment (`setComment("my comment")`) and a detection type (`setDetectionType("Detection type")`) set by the postprocessor. The default detection types can be found in `uk.ac.warwick.dcs.sherlock.api.model.detection.DetectionType` under `addDefaultDetectionTypes()`, more types can be added using `SherlockRegistry.registerDetectionType(DetectionType detectionType)` and the `DetectionType` constructor. See the `addDefaultDetectionTypes()` for examples. 
To add code blocks to each of these groups use `addCodeBlock()` which takes the file, a score, and the line locations of a code block.
Once all groups have been constructed the `ModelTaskProcessedResults` object can be returned.