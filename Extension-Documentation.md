# How To Extend PGN-Extract-Alt

This document aims to supply developers for general information on how to extend PGN-Extract-Alt as well as information on how it works overall. If you just want to get started, scan this document and then take a look at the [tutorial](https://github.com/bigtobster/pgn-extract-alt/wiki/Extension-Tutorial).

####Pre-requisites

If you want to extend PGN-Extract-Alt, you will need to download and/or install and have a basic working understanding of the following things.

* [Git](https://git-scm.com/)
* [Maven](https://maven.apache.org/)
* [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html] + Java Programmin)
* An IDE or text editor that supports Java
* A terminal application such as Command Prompt, Terminator, etc.
* [PGN-Extract-Alt API documentation](https://github.com/bigtobster/pgn-extract-alt/tree/master/target/site)

####Recommended Reading

* [Stockfish](https://stockfishchess.org/)
* [Theory of Chess Engine Correlation](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=914AC1CB505F92041B782D84BA69E956?doi=10.1.1.696.6622&rep=rep1&type=pdf)
* [Spring Framework](https://en.wikipedia.org/wiki/Spring_Framework)
* [Spring Shell](http://docs.spring.io/spring-shell/docs/current/reference/pdf/spring-shell-reference.pdf)
* [Chesspresso](http://www.chesspresso.org/)
* [UCI Interface](http://download.shredderchess.com/div/uci.zip)

####PGN-Extract-Alt API Documentation

Extensive technical documentation is available [here](https://github.com/bigtobster/pgn-extract-alt/tree/master/target/site). Open `index.html` in a web browser. The following artefacts are available:

* Technical Summary
* Dependencies
* Licence
* Maven Plugin Info
* Project Team
* JavaDocs
* ChangeLogs
* Unit Test Reports

It is strongly recommended that you make yourself familiar with at least the JavaDocs before proceeding with development.

####Maven

PGN-Extract-Alt is built using Maven. The POM can be found [here](https://github.com/bigtobster/pgn-extract-alt/blob/master/pom.xml). Identified below are the key, non-standard parts of the POM.

######`maven-shade-plugin`

This plugin transfers the dependencies into the JAR. PGN-Extract-Alt is designed to be totally self-contained and this plugin maintains this for all future dependencies that are handled by Maven. Documentation for this can be found [here](https://maven.apache.org/plugins/maven-shade-plugin/). Chesspresso includes security keys in its code which must be excluded in the repackaging to avoid security errors on invocation.

######`maven-surefire-plugin`

This plugin handles concurrent testing. In the future, it is hoped that all testing will be concurrent which will significantly improve the build performance. However, [this bug](https://github.com/bigtobster/pgn-extract-alt/issues/2) is currently preventing this from happening. The configuration of the plugin is now such that it forces sequential testing.

####Project Structure

The core of PGN-extract-alt is based on Chesspresso (http://www.chesspresso.org/). The interface is built on Spring Shell (http://docs.spring.io/spring-shell/docs/current/reference/htmlsingle/).

![Dependency Structure](http://i65.tinypic.com/28hmtmd.jpg)

![Machine Correlation Structure](http://i64.tinypic.com/2dipwnp.png)

The source code is divided into 4 distinct packages:

* `chess` - For chess logic
* `commands` - For Spring Shell Commands logic
* `filters` - For logic that removes chess games
* `core` - For project dependent classes
* `uciEngine` - For engine classes

In the vast majority of cases, the final 2 packages will be irrelevant and can be ignored.

####Contexts

PGN-Extract-Alt makes use of Context classes. Context classes such as [ChessContext](https://github.com/bigtobster/pgn-extract-alt/blob/master/src/main/java/com/bigtobster/pgnextractalt/chess/ChessContext.java) and [TestCommandContext](https://github.com/bigtobster/pgn-extract-alt/blob/master/src/test/java/com/bigtobster/pgnextractalt/commands/TestCommandContext.java) hold core bits of data and functionality for a package that are then shared across the classes. This increases code reuse and reduces the mental burden of having to remember which particular utility belongs in a certain class. It is recommended that developers make good use of the Context classes and extend them as appropriate.

####Engine Interaction

PGN-Extract-Alt has a copy of the strong, open-source [Stockfish](https://stockfishchess.org/) chess engine bundled with it. This is hoped to be abstracted away [in the future](https://github.com/bigtobster/pgn-extract-alt/issues/8). Stockfish uses the [UCI interface](http://download.shredderchess.com/div/uci.zip). The `uciEngine` class interacts with the Stockfish engine through UCI commands. Developers should run a local copy of Stockfish. There are versions available for all popular operating systems. 

####Exporting, Committing and Pushes

Developers should ensure that all pushes contain the following:

* The latest version of the JAR
* Updates to the site including the SureFire reports
* Updates to the documentation
* Tests for all the changes
* The new code

Maven makes this process very, very easy! Simply run `mvn clean`, `mvn site`, `mvn package`, add all generated files to the Git changelist and the commit and push. No excuses! :)

####Testing

Considerable effort has been made to ensure that testing is a quick, simple and easy process in PGN-Extract-Alt. As a rule, you need to test 2 things for new functionality:

1. The CLI interface for the function (see the Commands package)
2. The new function logic (see the Chess/Filters packages)

PGN-Extract-Alt uses the popular and well documented JUnit testing framework. Whilst all testing is currently sequential, note that this will hopefully be made concurrent in the future. Therefore, ensure that all JUnit test methods are thread/concurrency safe.

Testing a Spring Shell command follows this pattern:

> `//Create a new instance of PGN-Extract-Alt`  
> `final TestCommandContext testCommandContext = new TestCommandContext();`

> `//Import test game(s)`  
> `testCommandContext.loadPGN(TestContext.SINGLE_PGN);`

> `//Construct a command (which may or may not be valid)`  
> `String finalCommand = EvaluateCommandsTest.buildEvaluateMachineCorrelationCommand(- 25, 10, true);`

> `//Run the command`  
> `String actualOutput = testCommandContext.executeValidCommand(finalCommand);`

> `//Predict the output`  
> `String predictedOutput = EvaluateCommands.FAILED_EVALUATION + EvaluateCommandsTest.SPACE + EvaluateCommands.DEPTH_OPTION + EvaluateCommandsTest.SPACE + EvaluateCommand.PARAMETER_MUST_BE_GREATER_THAN_0;`

> `//Test the output`  
> `TestCommandContext.assertOutputMatchesPredicted(actualOutput, predictedOutput);`

####Test Games

The test suites use a range of different PGN files as test games. The full collection of PGN games can be found [here](https://github.com/bigtobster/pgn-extract-alt/tree/master/src/test/resources/imports).

Each PGN in the list of test games above is defined in the [TestContext](https://github.com/bigtobster/pgn-extract-alt/blob/master/src/test/java/com/bigtobster/pgnextractalt/misc/TestContext.java) class simply as an immutable static String. If you need to add further games, do remember to populate this class to maintain this development pattern. However, the existing range of games is fairly comprehensive and care should be taken to avoid duplication.

To import a game in the Commands package, use the following structure:

> `final TestCommandContext testCommandContext = new TestCommandContext();`  
> `testCommandContext.loadPGN(TestContext.<INSERT_PGN_FILENAME_REF>);`

Note that it is recommended to simply build and modify empty games to test the Chess package. The below is a good example of this practice:

> `final Game testGame = new Game();`  
> `testGame.setTag(ChessTagModderTest.TEST_KEY, ChessTagModderTest.OLD_TEST_VALUE);`  
> `Assert.assertTrue(ChessTagModderTest.TAG_FAILED_TO_INSERT, testGame.getTags().length > 0);`

####Filter Development Pattern

A "Filter" is a feature of PGN-Extract-Alt which removes loaded 0-or-more loaded games but does not modify games. It is **HIGHLY** recommended that for purposes of functionality purity, a function should not be able to both modify **AND** filter a game. It either does one or the other. Duplicate Isolation and Result Filtering are examples of features which are Filters.

A full tutorial for developing a filter can be found [here](https://github.com/bigtobster/pgn-extract-alt/wiki/Extension-Tutorial). Below is a somewhat abbreviated and simplified series of signposts to guide the experienced developer:

1. Add a new Spring Shell Command class in commands package. Ensure the class is annotated with `@Component` and that it implements `CommandMarker`. Note that an existing class may already exist which is suitable for your functionality!  
2. Add a new command to the class. It must be public and return a String. It must also be annotated with `@CliCommand(value=<command>, help=<help_message>)`.  
3. Add a new command availability indicator to the class. It must be public, return a boolean and be annotated with `@CliAvailabilityIndicator(<command>)`.  
4. Implement the command availability indicator method with the conditions of when your new command will be available to the user user. Typically, this is simply `return this.commandContext.getChessIO().isPGNImported();`.  
5. Add a new class to the filters package. It must implement the filter interface.  
6. Implement the `public ArrayList<Game> filter` method with whatever functionality you desire. The returned `ArrayList<Game>` will be the list of games that remain in the application after filtering.  
7. Go back and implement the CLI Command method using your new filter. To execute it, use the ChessFilterer class.  
8. Test your command class in commands package
9. Test your filter class in filter package
10. Rebuild (and run the tests) with `mvn clean` followed by `mvn install`

####Game Modifier Development Pattern

A "Game Modifier" is a feature of PGN-Extract-Alt which modifies a game but does not filter a game. It is **HIGHLY** recommended that for purposes of functionality purity, a function should not be able to both modify **AND** filter a game. It either does one or the other. Machine Correlation and Tag Insertion are examples of features which are Game Modifiers.

1. Add a new Spring Shell Command class in commands package. Ensure the class is annotated with `@Component` and that it implements `CommandMarker`. Note that an existing class may already exist which is suitable for your functionality!  
2. Add a new command to the class. It must be public and return a String. It must also be annotated with `@CliCommand(value=<command>, help=<help_message>)`.  
3. Add a new command availability indicator to the class. It must be public, return a boolean and be annotated with `@CliAvailabilityIndicator(<command>)`.  
4. Implement the command availability indicator method with the conditions of when your new command will be available to the user user. Typically, this is simply `return this.commandContext.getChessIO().isPGNImported();`.
5. Add and define a new chess class in chess package. Implementation of this class is highly dependent on the functionality.
6. Add your chess class as a Spring Bean. See the "`spring-shell-plugin.xml`" subsection below for a description of how to do this.
7. Test your command class in commands package
8. Test your chess class in chess package
9. Rebuild (and run the tests) with `mvn clean` followed by `mvn install`

####`spring-shell-plugin.xml`
This [document](https://github.com/bigtobster/pgn-extract-alt/blob/master/src/main/resources/META-INF/spring/spring-shell-plugin.xml) defines the beans used in the Spring Shell. Components are parts of the Spring Shell and are unlikely to require extension beyond what has already been created. However, any new classes added to the `chess` package should be registered as a bean in this document. Note the syntax:

`<bean id="variableName" class="BeanClass"/>` i.e. `<bean id="chessEvaluator" class="com.bigtobster.pgnextractalt.chess.ChessEvaluator"/>`