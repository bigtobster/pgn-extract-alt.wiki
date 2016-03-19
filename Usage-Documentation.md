#How To Use PGN-Extract-Alt

A demonstration video can be found at <https://youtu.be/Vz-me97JJYw>.

When you have successfully loaded PGN-Extract-Alt, you should see a terminal screen like this:

![Opening Screen](http://s22.postimg.org/4brj1rjr5/Screenshot_2016_03_19_20_11_48.png)

##Help and Tips
* Use the `help` command to display a description of all of the possible commands in PGN-Extract-Alt.
* `TAB` is your friend. If ever you're not sure what to do next, hit tab and you'll get context-dependent completion and suggestions. The `TAB` button is particularly useful for completing and suggesting directories when finding PGN files.
* Some commands aren't available available until some games have been imported.
* Mandatory options will auto-complete with tab. To see optional command options, type the command followed by ` --` and then hit `TAB`.

##Command Syntax

The command syntax is PGN-Extract-Alt is:

`<command> [--Option OptionValue, ...]`

Examples:

`status`

`import --FilePath my_chess_games.pgn`

`evaluate-machine-correlation --Depth 20 --Wait 50 --Force false`

##Commands List

_All options wrapped with `[...]` are optional. The options are not order sensitive but must come after the command._

***

#####`clear`/`cls`

Clears the console of all content

***


#####`date`

Displays the current date

***


#####`evaluate-machine-correlation [--Depth <Positive_Integer>] [--Wait <Positive_Integer>] [--Force <true/false>]`

This function is described in great detail [here](https://github.com/bigtobster/pgn-extract-alt/wiki/Machine-Correlation-Functionality).

***


#####`exit`/`quit`

Quit the application


***


#####`export --FilePath <Path_To_File>`

Exports the current games to a new PGN file. The assumption is that the value for `FilePath` does not exist (it will be created for you). If it does exist, PGN-Extract-Alt will attempt to overwrite that file. It is recommended that you end the file with `.pgn` (i.e. `--FilePath output/myNewPgnFile.pgn`).

***

#####`filter-duplicates`

Removes any duplicate games from the currently loaded set of games. For example, the tuple \<a,a,b,c\> will become \<a,b,c\>.

***

#####`help`

Displays helpful information about all of the commands available in the application.

***

#####`import --FilePath <Path_To_PGN>`

Imports games from a PGN file. Note that the value for `FilePath` must be an existing and valid PGN file.

***

#####`insert-tag --TagKey <Tag_To_Insert_Or_Update> --TagValue <New_Value_For_Tag [--Force <true/false>]`

Will insert a value for a tag for all currently loaded games. The `Force` parameter will overwrite any existing values. The default value for `Force` is `false`. For example, to make all loaded games have the white player called "Chuck Norris", run the command `insert-tag --TagKey White --TagValue "Chuck Norris" --Force true`. Note that only certain tags are currently supported. To see the range of tags that can be edited, see `list-writable-tags`. If you are inserting a value for a tag and it is not appearing in your exported PGN, make sure that the tag you are inserting is in the `list-writable-tags` list.

***

#####`isolate-duplicates`

Removes any non-duplicated games leaving only the duplicated ones. The opposite to `purge-duplicates`. For example, the tuple \<a,a,b,c\> will become \<a,a\>.

***

#####`list-writable-tags`

Lists the tags that PGN-Extract-Alt currently supports inserting/editing. Currently, this range is limited and this is a known bug.

***

#####`plycount-filter --GreaterThan <Positive_Integer> --LessThan <Positive_Integer>`

Removes all games which have a plycount greater than the value for `GreaterThan` and less than the value for `LessThan`. For example, to remove all games with a plycount between 10 and 60 (not inclusive), run `plycount-filter --GreaterThan 10 --LessThan 60`.

***

#####`purge-duplicates`

Removes all games which have a duplicate leaving only the games that were never duplicated. The opposite to `isolate-duplicates`. For example, the tuple \<a,a,b,c\> will become \<b,c\>.

***

#####`reset`

Resets the application. All data/changes on games which have been imported but not exported will be lost.

***

#####`result-filter [--FilterBlackWins <true/false>] [--FilterDraws <true/false>] [--FilterUnresolved <true/false>] [--FilterWhiteWins <true/false>]`

Note that whilst all parameters are optional for this command, the absence of any parameter will not filter any games. Multiple filters can be used at the same time and they are combined with a logical `OR`. For example, the filter out all games which are either a draw or unresolved, run `result-filter --FilterDraws true --FilterUnresolved true`.

***

#####`status`

Displays the currently loaded games

***

#####`system properties`

Displays information about the current shell. Generally only useful for developers.

***

#####`version`

Displays the current version for PGN-Extract-Alt.

***