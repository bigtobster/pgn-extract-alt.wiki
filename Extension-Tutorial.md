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

####Code Samples
All of the code for this tutorial can be downloaded below:

* [NameFilterCommands.java](http://pastebin.com/download/yxFYMv3p)
* [NameFilterCommandsTest.java](http://pastebin.com/download/M53VpRPH)
* [PlayerNameFilter.java](http://pastebin.com/download/FffMZ42u)
* [PlayerNameFilterTest.java](http://pastebin.com/download/JdRAz5ie)

##Let's Do It

####Step 1 - Add a New Spring Shell Command Class

Go to `src/main/java/com/bigtobster/pgnextractalt/commands` and create a new class called `NameFilterCommands.java`.

Add the reference to the package:

```java
package com.bigtobster.pgnextractalt.commands;
```

Then import the required Chesspresso and Spring libraries

```java
import com.bigtobster.pgnextractalt.chess.ChessFilterer;
import com.bigtobster.pgnextractalt.filters.PlayerNameFilter;  
import org.springframework.beans.factory.annotation.Autowired; 
import org.springframework.shell.core.CommandMarker;
import org.springframework.shell.core.annotation.CliAvailabilityIndicator; 
import org.springframework.shell.core.annotation.CliCommand; 
import org.springframework.shell.core.annotation.CliOption; 
import org.springframework.stereotype.Component; 
```

Declare the class, annotate it as a Spring Shell component and have it implement the Spring Shell interface `CommandMarker`.

```java
@Component 
public class NameFilterCommands implements CommandMarker
{ 
    ...  
}
```

Add a CommandContext which is autowired as a class field. The CommandContext just holds some basic data about general commands and their options. The auto-wiring process pre-initialises variables. If you want to know more about how this works, read the Spring documentation. Note that the exact spelling of the variable names is important on auto-wired objects.

```java
@Autowired
private CommandContext commandContext;
```

Now do the same with ChessFilterer. A ChessFilterer executes filters.

```java
@Autowired  
private ChessFilterer chessFilter;
```

####Step 2 - Add a New Spring Shell Command Method

Firstly, add a new public method which returns a string. You can call it whatever you like.

```java
public String filterPlayerNames()
{
    //TODO - Complete Me
}
```

This is the command which the user will eventually inadvertently call.

We have to annotate it as a CLI Command. The "value" refers to the command that calls the functionality. The "help" is the description of the command that is displayed to the user.

```java
@CliCommand(value = "filter-player-names", help = "Filter games by player name. Name must contain the given text. Available on import")
```

Now all we have to do is add the parameters. Each parameter is annotated as a `CliOption`. The first parameter is the substring.

```java
@CliOption(key = "Substring", help = "The text which the player's name must contain.", mandatory = true) final String nameSubstring
```

The second parameter is the case sensitivity switch. This is an optional switch. The default value is `false`.

```java
@CliOption(key = "CaseSensitivity", help = "Whether case sensitivity is enabled.", mandatory = false, unspecifiedDefaultValue = "false") final boolean isCaseSensitive
```

Note that the Spring Shell interface will suggest inputs to the user (i.e. `false` or `true` for `isCaseSensitive`).

The method interface should now look like this:

```java
@CliCommand(value = "filter-player-names", help = "Filter games by player name. Name must contain the given text. Available on import")  
public String filterPlayerNames(
    @CliOption(key = "Substring", help = "The text which the player's name must contain.", mandatory = true) final String nameSubstring,
    @CliOption(key = CaseSensitivity, help = "Whether case sensitivity is enabled.", mandatory = false, unspecifiedDefaultValue = "false") final boolean isCaseSensitive
)  
{  
    //TODO - Complete Me
}
```

####Step 3 - Add a New Spring Shell Command Availability Indicator

The Command Availability Indicator tells the Spring Shell when this command can be used by the user. The method must be public and return a boolean. You can name it whatever you like.

```java
public boolean isFilterDuplicatesAvailable()
```

We need to annotate it as a `CliAvailabilityIndicator` for the command we specified earlier.

```java
@CliAvailabilityIndicator("filter-player-names")
```

####Step 4 - Implement the Command Availability Indicator

We only want this command to be available when some games have been imported. We can therefore implement it simply with this line of code.

```java
return this.commandContext.getChessIO().isPGNImported();
```

Put simply, this checks if any games have been imported. As a good learning exercise, follow the call chain in the source. Note our use of the auto-wired `CommandContext`.

Our final Command Availability Indicator looks like this:

```java
@CliAvailabilityIndicator("filter-player-names")
public boolean isFilterDuplicatesAvailable()  
{  
    return this.commandContext.getChessIO().isPGNImported();
}
```

For now, we're finished with `NameFilterCommands.java`. We will finish the `filterPlayerNames` method in a little while.

####Step 5 - Add a New Filter Class

Go to `src/main/java/com/bigtobster/pgnextractalt/filters` and create a new class called `PlayerNameFilter.java`.

Reference the package:

```java
package com.bigtobster.pgnextractalt.filters;
```

Import the libraries that we need:

```java
import chesspresso.game.Game;
import java.util.ArrayList;
```

Now simply mark that this class implements the `Filter` interface:

```java
public class PlayerNameFilter implements Filter
```

The `Filter` interface is in the `filters` package. Now is a good time to take a quick look at it.

In order to satisfy the `Filter` interface, we have to implement a method with the following signature:

```java
public ArrayList<Game> filter(final ArrayList<Game> games)
```

Insert a method with this signature. This method will remove the games from the parameter `games` and return the result.

####Step 6 - Implement the Filter

We need to be able to pass in our parameters to the filter. Let's create a field for both our substring and our case sensitivity parameters within the filter.

```java
private String substring;
private boolean isCaseSensitiveMode;
```

Now just create simple public setters for both fields.

```java
public void setSubstring(final String newSubstring)
{
    this.substring = newSubstring;
}
 
public void setCaseSensitiveMode(final boolean newMode)
{
    this.isCaseSensitiveMode = newMode;
}
```

Now we get to the core of what we're trying to do. A good exercise for the ambitious reader is to stop the tutorial here, have a go by reading the documentation and come back once you have implemented this method.

First, we will create an empty list of games which all games that pass the test will be added to.

```java
final ArrayList<Game> newGames = new ArrayList<Game>(games.size());
```

Then, for every game, we want to get the name for both the white and black player. We will add that game if and only if the game contains the substring that we're interested in. Note that only ignore the case when `isCaseSensitiveMode` is disabled.

```java
for(final Game game : games)
{
    String whitePlayer;
    String blackPlayer; 
    String nameSubstring;
    if(isCaseSensitiveMode)
    {
        whitePlayer = game.getWhite();
        blackPlayer = game.getBlack();
        nameSubstring = substring;
    } 
    else
    {
        whitePlayer = game.getWhite().toLowerCase();
        blackPlayer = game.getBlack().toLowerCase();
        nameSubstring = substring.toLowerCase();
    } 
    if(whitePlayer.contains(nameSubstring) || blackPlayer.contains(nameSubstring))
    {
        newGames.add(game);
    }
}
```

####Step 7 - Implement the Command

Nearly done! No we just have to go back to our new command in `NameFilterCommands` and implement it.

Let's start by creating a new instance of our filter in `filterPlayerNames`.

```java
final PlayerNameFilter playerNameFilter = new PlayerNameFilter();
```

Set the parameters using our setters.

```java
playerNameFilter.setCaseSensitiveMode(isCaseSensitive);
playerNameFilter.setSubstring(nameSubstring);
```

Now load the filter into our auto-wired `ChessFilterer`.

```java
this.chessFilter.loadFilter(playerNameFilter);
```

Run the `ChessFilterer` and capture the amount of removed games (calculated for you by `ChessFilterer`).

```java
final int removedGames = chessFilter.run();
```

Now just return a message back to the user. Note the use of CommandContext to get a standardised response string.

```java
return removedGames + " " + CommandContext.SUCCESSFULLY_FILTERED_GAMES;
```

Done!

####Step 8 - Test the new Command

Now onto testing. Let's start by testing the command. Normally, this is quite code intensive but we can make good use of `TestContext` to make things much easier. A detailed discussion of TestContexts can be found in the [Extension Documentation](https://github.com/bigtobster/pgn-extract-alt/wiki/Extension-Documentation). The point of testing the command is to ensure that the interaction between the interface and the user is as we expect it to be. Testing the actual filter logic is separate and comes later.

Start by going to `src/test/java/com/bigtobster/pgnextractalt/commands`. Create a new class and call it `NameFilterCommandsTest.java`.

Reference the package

```java
package com.bigtobster.pgnextractalt.commands;
```

Import the TestContext, JUnit and HashMap.

```java
import com.bigtobster.pgnextractalt.misc.TestContext;
import org.junit.Assert;
import org.junit.Test;
import java.util.HashMap;
```

Add the class signature

```java
public class NameFilterCommandsTest
{
    ...
}
```

We need to test two things - the Availability Indicator and the Command itself. Let's start with the Availability Indicator.

Create a public method which doesn't return anything. Call it whatever you like but ensure that it's annotated with `Test` so that JUnit picks it up on test execution.

```java
@Test
public void isFilterByPlayerNamesAvailableTest()
{
    ...
}
```

Each TestContext (which TestCommandContext is a subtype of) is an initialisation of a single PGN-Extract-Alt instance. To create one, simply type:

```java
final TestCommandContext testCommandContext = new TestCommandContext();
```

We need to create the command we want:

```java
final HashMap<String, String> options = new HashMap<String, String>(1);
options.put("Substring", "abc");
final String command = TestCommandContext.buildCommand("filter-player-names", options);
```

Don't worry about the HashMap for the minute. You might be able to guess what it does but all will be revealed later on.

We then want to make sure that executing that command fails as we haven't imported any games yet.

```java
testCommandContext.assertCommandFails(command);
```

Now let's import some games. Take a look in `src/test/resources/imports` for a collection of games. `multi.pgn` is the one that we'll be using. To import it, try the following.

```java
testCommandContext.loadPGN(TestContext.MULTI_PGN);
```

Now just execute it and make sure we get **something** back. Note that the shell environment returns a `null` string if you try to execute an unavailable command. Additionally, note that we don't care what we get back in this case as long as it's not `null`.

```java
Assert.assertNotNull(TestCommandContext.COMMAND_FAILS_UNEXPECTEDLY, testCommandContext.executeValidCommand(command));
```

That's the Availability Indicator tested. Let's move on to the command itself.

Create another method and annotate it as a `Test` as before.

```java
@Test
public void testFilterByPlayerName()
{
    ...
}
```

Create a `TestCommandContext` and import some games. Now is a good time to inspect `multi.pgn` and see what the player names are for each game.

```java
final TestCommandContext testCommandContext = new TestCommandContext();
testCommandContext.loadPGN(TestContext.MULTI_PGN);
```

One of the players in `multi.pgn` is called "Van Weersel, Arlette". If we do a search in this document, we can see that the substring "Van" uniquely identifies this player and therefore this game. This is true both with and without case sensitivity.

`TestCommandContext` can build commands for us. To do this, we need to pass a HashMap of options. The key to each entry in the HashMap is the Option Key. The value is the Option Value. Let's build the command that we need. Let's try it without CaseSensitivity for now.

```java
final HashMap<String, String> options = new HashMap<String, String>(2);
options.put("Substring", "Van");
```

Get and store the calculated final command.

```java
final String command = TestCommandContext.buildCommand("filter-player-names", options);
```

We know how many games **should** be filtered so we can easily predict an output message.

```java
final String expectedOutput = 4 + " " + CommandContext.SUCCESSFULLY_FILTERED_GAMES;
```

Now, execute the command and record the output.

```java
final String actualOutput = testCommandContext.executeValidCommand(command);
```

Now just make sure that `actualOutput` matches `expectedOutput`.

```java
TestCommandContext.assertOutputMatchesPredicted(actualOutput, expectedOutput);
```

As you can see, `TestCommandContext` is a very powerful class for testing. Now is a good time to take a look through it and get an idea of what it can do.

We should also test the CaseSensitive option. Implement that now before moving on to the next step.

####Step 9 - Test the new Filter

Go to `src/test/java/com/bigtobster/pgnextractalt/filters`. Create a new class called `PlayerNameFilterTest.java`.

Reference the package

```java
package com.bigtobster.pgnextractalt.filters;
```

Import the Chesspresso, JUnit and PGN-Extract-Alt classes that we need

```java
import chesspresso.game.Game;
import com.bigtobster.pgnextractalt.chess.ChessFilterer;
import com.bigtobster.pgnextractalt.misc.TestContext;
import org.junit.Assert;
import org.junit.Test;
```

Define the class signature

```java
public class NameFilterTest
{
    ...
}
```

There's a whole range of test cases we should do here including:

* Filtering all games
* Filtering some games
* Filtering no games
* CaseSensitivity on and off
* Weird substrings

For the sake of brevity, we will only test that we can filter out all of the games with a string that isn't in the names of the players in `multi.pgn`. Fulfilling the rest of the tests is left up to you.

Let's the define the test signature. Don't forget the annotation.

```java
@Test
public void filterPlayerNameNoGamesRemovedTest()
```

All the packages have a `TestContext` and `Filters` is no different. Let's import some games.

```java
final TestFilterContext testFilterContext = new TestFilterContext();
testFilterContext.loadPGN(TestContext.MULTI_PGN);
```

Now we need to find a string that definitely isn't in the names of the players in `multi.pgn`. `abc` ought to do it. Let's build a filter for that.

```java
final PlayerNameFilter playerNameFilter = new PlayerNameFilter();
playerNameFilter.setSubstring("abc");
```

TestContexts carry live instances of the `Chess` objects around with them. Let's get the `ChessFilterer` out.

```java
final ChessFilterer chessFilterer = testFilterContext.getChessFilterer();
```

Now load our filter in.

```java
chessFilterer.loadFilter(playerNameFilter);
```

Now we can simply assert what the outcome should be

```java
Assert.assertEquals(TestFilterContext.GAMES_FILTERED_DIFFERENT_EXP, (long) testFilterContext.getChessIO().getGames().size(), (long) chessFilterer.run());
```

That's the first test done! Go ahead and finish the rest of the test suite before moving on.

####Step 10 - Run Tests and Rebuild

OK so now we have built a command, a filter and a test suite. Now we just need to run the tests and build the new JAR. Maven makes this really easy to do.

Open a terminal in the root of the cloned folder. A file called `pom.xml` should be there. Take a look through it if you're interested but there is no need to.

Firstly, let's get rid of the pre-compiled JAR and the documentation that we downloaded.

```bash
mvn clean
```

Now generate the package

```bash
mvn install
```

This might take a bit of time. The test suite is pretty comprehensive - and you've just added to it!

Finally, just regenerate the documentation.

```bash
mvn site
```

That's it! In the `target` folder, you should see a JAR file. Simply run the normal `java -jar <file>.jar` and use the new functionality. See the screenshot below for an example session with what you've just built.

Congratulations. You've created a module for PGN-Extract-Alt!

##Output

![filter-player-names session screenshot](http://i68.tinypic.com/2ds00gg.png)