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

All options wrapped with `[...]` are optional

**`clear`/`cls`**

Clears the console of all content

**`date`**

Displays the current date

`evaluate-machine-correlation [--Depth <Positive_Integer>] [--Wait <Positive_Integer>] [--Force <true/false>]`

This function is described in great detail [here](https://github.com/bigtobster/pgn-extract-alt/wiki/Machine-Correlation-Functionality).


