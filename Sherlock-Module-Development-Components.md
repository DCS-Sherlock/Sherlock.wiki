This is a continuation of [part 2](Sherlock-Module-Development-Implementation), and assumes you have an understanding of how to create a main class for your module and how to properly register components with the SherlockRegistry.

## Language
Sherlock supports any language that an Antlr v4 lexer can be provided for. Information on developing Antlr lexers can be found in the [Antlr documentation](https://github.com/antlr/antlr4/blob/master/doc/index.md). 

Each language can have an unlimited number of associated lexers, calling `SherlockRegistry.registerLanguage(String name, Class<? extends Lexer> lexer)` for an existing language name will add the lexer class to the lexers for that language. Sherlock will automatically choose the most appropriate lexer from those available. Language names are not case sensitive, so "Java" and "java" are the same language. Sherlock will determine which languages each detector supports automatically based on its pre-processing and lexer requirements. For more information see the pre-processing section

## Pre-processing

### General

### Advanced

## Detection

## Post-processing