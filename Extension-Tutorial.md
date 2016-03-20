# Creating a Filter Tutorial

This tutorial will walk you through the process on how to add a filter to PGN-Extract-Alt. You'll experience building the interface as well as the logic. Testing will also briefly be mentioned. Note that this tutorial follows the signposting highlighted in the "Filter Development Pattern" subsection of the [Extension Documentation](https://github.com/bigtobster/pgn-extract-alt/wiki/Extension-Documentation). This tutorial takes the lowest common denominator of using a terminal for the maven commands. However, it is likely that your IDE provides a graphical interaction method which you should feel free to use instead.

####The Filter Specification

The filter will only allow players with names that contain a parameterised substring. There will also be a second optional parameter which will control whether the filter honours case sensitivity.

####Code Standards

This tutorial is intended as a learning exercise. The resultant code will not be of a Check-In standard but it will work. See the existing code base as a guide for code standards.

####Pre-requisites
* Read (or at least scan) the [Extension Documentation](https://github.com/bigtobster/pgn-extract-alt/wiki/Extension-Documentation)
* Download and scan the [API documentation](https://github.com/bigtobster/pgn-extract-alt/tree/master/target/site)
* Install, Configure and have a working understanding of Maven 3.2 or later
* Install, Configure and have a working understanding of Git
* Clone and Import the PGN-Extract-Alt project into your favourite IDE
* JDK 1.7 or later
* A Terminal Application
* A working understanding of Java

##Let's Do It

####Step 1 - Add a New Spring Shell Command Class

Go to `src/main/java/com/bigtobster/pgnextractalt/commands` and create a new class called `NameFilterCommands.java`.

Add the reference to the package:

> `package com.bigtobster.pgnextractalt.commands;`

Then import the required Chesspresso and Spring libraries

> `import com.bigtobster.pgnextractalt.chess.ChessFilterer;`  
> `import org.springframework.beans.factory.annotation.Autowired;`  
> `import org.springframework.shell.core.CommandMarker;`  
> `import org.springframework.shell.core.annotation.CliAvailabilityIndicator;`  
> `import org.springframework.shell.core.annotation.CliCommand;`  
> `import org.springframework.stereotype.Component;`  

Declare the class, annotate it as a Spring Shell component and have it implement the Spring Shell interface `CommandMarker`.

> `@Component`  
> `public class NameFilterCommands implements CommandMarker`  
> `{`  
>     `...`  
> `}`

Add a CommandContext which is autowired as a class field. The CommandContext just holds some basic data about general commands and their options. The auto-wiring process pre-initialises variables. If you want to know more about how this works, read the Spring documentation. Note that the exact spelling of the variable names is important on auto-wired objects.

> `@Autowired`  
> `private CommandContext commandContext;`

Now do the same with ChessFilterer. A ChessFilterer executes filters.

> `@Autowired`  
> `private ChessFilterer chessFilter;`

####Step 2 - Add a New Spring Shell Command Method

Firstly, add a new public method which returns a string. You can call it whatever you like.

> `public String filterPlayerNames()`  
> `{`  
> `//TODO - Complete Me`  
> `}`  

This is the command which the user will eventually inadvertently call.

We have to annotate it as a CLI Command. The "value" refers to the command that calls the functionality. The "help" is the description of the command that is displayed to the user.

> `@CliCommand(value = "filter-player-names", help = "Filter games by player name. Name must contain the given text. Available on import")`

Now all we have to do is add the parameters. Each parameter is annotated as a `CliOption`. The first parameter is the substring.

> `@CliOption(key = "Substring", help = "The text which the player's name must contain.", mandatory = true) final String nameSubstring`

The second parameter is the case sensitivity switch. This is an optional switch. The default value is `false`.

> `@CliOption(key = CaseSensitivity, help = "Whether case sensitivity is enabled.", mandatory = false, unspecifiedDefaultValue = "false") final boolean isCaseSensitive`

Note that the Spring Shell interface will suggest inputs to the user (i.e. `false` or `true` for `isCaseSensitive`).

The method interface should now look like this:

> `@CliCommand(value = "filter-player-names", help = "Filter games by player name. Name must contain the given text. Available on import")`  
> `public String filterPlayerNames(`  
> 	`@CliOption(key = "Substring", help = "The text which the player's name must contain.", mandatory = true) final String nameSubstring,`  
> 	`@CliOption(key = CaseSensitivity, help = "Whether case sensitivity is enabled.", mandatory = false, unspecifiedDefaultValue = "false") final boolean isCaseSensitive`  
> 	`)`  
> `{`  
>     `//TODO - Complete Me`  
> `}`  


####Step 3 - Add a New Spring Shell Command Availability Indicator
####Step 4 - Implement the Command Availability Indicator
####Step 5 - Add a New Filter Class
####Step 6 - Implement the Filter
####Step 7 - Implement the Command
####Step 8 - Test the New Command Interface
####Step 9 - Test the New Filter
####Step 10 - Run Tests and Rebuild
***