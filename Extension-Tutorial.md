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

The Command Availability Indicator tells the Spring Shell when this command can be used by the user. The method must be public and return a boolean. You can name it whatever you like.

> `public boolean isFilterDuplicatesAvailable()`

We need to annotate it as a `CliAvailabilityIndicator` for the command we specified earlier.

> `@CliAvailabilityIndicator("filter-player-names")`

####Step 4 - Implement the Command Availability Indicator

We only want this command to be available when some games have been imported. We can therefore implement it simply with this line of code.

> `return this.commandContext.getChessIO().isPGNImported();`

Put simply, this checks if any games have been imported. As a good learning exercise, follow the call chain in the source. Note our use of the auto-wired `CommandContext`.

Our final Command Availability Indicator looks like this:

> `@CliAvailabilityIndicator("filter-player-names")`  
> `public boolean isFilterDuplicatesAvailable()`  
> `{`  
> 	`return this.commandContext.getChessIO().isPGNImported();`  
> `}`  

For now, we're finished with `NameFilterCommands.java`. We will finish the `filterPlayerNames` method in a little while.

####Step 5 - Add a New Filter Class

Go to `src/main/java/com/bigtobster/pgnextractalt/filters` and create a new class called `PlayerNameFilter.java`.

Reference the package:

`package com.bigtobster.pgnextractalt.filters;`

Import the libraries that we need:

> `import chesspresso.game.Game;`  
> `import java.util.ArrayList;`

Now simply mark that this class implements the `Filter` interface:

> `public class PlayerNameFilter implements Filter`

The `Filter` interface is in the `filters` package. Now is a good time to take a quick look at it.

In order to satisfy the `Filter` interface, we have to implement a method with the following signature:

> `public ArrayList<Game> filter(final ArrayList<Game> games)`

Insert a method with this signature. This method will remove the games from the parameter `games` and return the result.

####Step 6 - Implement the Filter

We need to be able to pass in our parameters to the filter. Let's create a field for both our substring and our case sensitivity parameters within the filter.

> `private String substring;`  
> `private boolean isCaseSensitiveMode;`  

Now just create simple public setters for both fields.

> `public void setSubstring(final String newSubstring)`  
> `{`  
> 	`this.substring = newSubstring;`  
> `}`  
> 
> `public void setCaseSensitiveMode(final boolean newMode)`  
> `{`  
> 	`this.isCaseSensitiveMode = newMode;`  
> `}`  

Now we get to the core of what we're trying to do. A good exercise for the ambitious reader is to stop the tutorial here, have a go by reading the documentation and come back once you have implemented this method.

First, we will create an empty list of games which all games that pass the test will be added to.

> `final ArrayList<Game> newGames = new ArrayList<Game>(games.size());`

Then, for every game, we want to get the name for both the white and black player. We will add that game if and only if the game contains the substring that we're interested in. Note that only ignore the case when `isCaseSensitiveMode` is disabled.

> `for(final Game game : games)`  
> `{`  
> `  String whitePlayer; `  
> `  String blackPlayer;`  
> `  String nameSubstring;`  
> `  if(isCaseSensitiveMode)`  
> `  {`  
> `  whitePlayer = game.getWhite();`  
> `  blackPlayer = game.getBlack();`  
> `  nameSubstring = substring;`  
> `  }`  
> `  else`  
> `  {`  
> `  whitePlayer = game.getWhite.toLower();`  
> `  blackPlayer = game.getBlack().toLower();`  
> `  nameSubstring = substring.toLower();`  
> `  }`  
> `  if(whitePlayer.contains(nameSubstring) || blackPlayer.contains(nameSubstring))`  
> `  {`  
> `    newGames.add(game);`  
> `  }`  
> `}`  

####Step 7 - Implement the Command

Nearly done! No we just have to go back to our new command in `NameFilterCommands` and implement it.

Let's start by creating a new instance of our filter in `filterPlayerNames`.

> `final PlayerNameFilter playerNameFilter = new PlayerNameFilter();`

Set the parameters using our setters.

> `playerNameFilter.setCaseSensitiveMode(isCaseSensitive);`  
> `playerNameFilter.setSubstring(nameSubstring);`

Now load the filter into our auto-wired `ChessFilterer`.

> `this.chessFilterer.loadFilter(playerNameFilter);`

Run the `ChessFilterer` and capture the amount of removed games (calculated for you by `ChessFilterer`).

> `final int removedGames = chessFilterer.run();`

Now just return a message back to the user. Note the use of CommandContext to get a standardised response string.

> `return removedGames + " " + CommandContext.SUCCESSFULLY_FILTERED_GAMES;`

Done!

####Step 8 - Test the new Command


####Step 9 - Test the new Filter
####Step 10 - Run Tests and Rebuild

##Output

INSERT SCREENSHOT HERE