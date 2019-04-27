This is a continuation of [part 2](Sherlock-Module-Development-Implementation), and assumes you have an understanding of how to create a main class for your module and how to properly register components with the SherlockRegistry.

## Language
Sherlock supports any language that an Antlr v4 lexer can be provided for. Information on developing Antlr lexers can be found in the [Antlr documentation](https://github.com/antlr/antlr4/blob/master/doc/index.md). 

Each language can have an unlimited number of associated lexers, calling `SherlockRegistry.registerLanguage(String name, Class<? extends Lexer> lexer)` for an existing language name will add the lexer class to the lexers for that language. Sherlock will automatically choose the most appropriate lexer from those available. Language names are not case sensitive, so "Java" and "java" are the same language. Sherlock will determine which languages each detector supports automatically based on its pre-processing and lexer requirements. For more information see the pre-processing section

## Pre-processing

### General

### Advanced

## Detection

### Basic Structure:
As the detectors employ threads the "main" function should be written inside the `YourDetectorWorker` execute method. This class should extend `PairWiseDetectorWorker<YourRawResult>`, and exist as a subclass to the detector class which should also extend `PairwiseDetector<YourDetectorWorker>`.
The detectors constructor should reference the super constructor with a display name, description, the Worker object reference, and the list of the preprocesssor objects you want to use. The folder containing the default preprocessors can be found in `src/main/java.uk.ac.warwick.dcs.sherlock/module/model.base/preprocessing`. The worker object is referenced in the form `YourDetectorWorker.class`, and the preProcessing Strategies are referred to by a set of arguments each of the form `PreProcessingStrategy.of("reference string", PreProcessorName.class)`.

### Getting Input:
Currently the input comes as a Java List of IndexedStrings, being in the form of each line as a single string with an attached line number. This list can be acquired from the `file1` or `file2.getPreProcessedLines` function (`file1` and `file2` are stored in the detector worker and are defined in the extended worker class). This function takes a single argument, a string defining the type of preprocessor to be used. The used string is user defined during initialisation as explained in "Basic Structure" Above.

### Returning Output:
The output should be returned by setting `this.result` where appropriate in the execute method. The type of the output can be any Type that extends `AbstractModelTaskResult`, this allows the passing of custom output data if desired, and data can be added to it using the put method. By default the output object will be a set of pairs, the object informs the files and each pair will contain the start and end lines of the two matched sections of code.

## Post-processing