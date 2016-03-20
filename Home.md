# Welcome to the PGN-Extract-Alt Wiki!

##About PGN-Extract-Alt
PGN-Extract-Alt is an application which processes games of chess stored in PGN format. It is highly modular and extensible. It is written in Java and works in Windows, Mac and Linux. It is intended to be a modern, open-source and modular rewrite of David Barnes' original [PGN-Extract](https://www.cs.kent.ac.uk/people/staff/djb/pgn-extract/) application.

This project has started as a research project from the University of Kent, UK. However, it is hoped that the chess community will enjoy extending and improving this PGN-Extract-Alt over time.

## Functionality
Currently, PGN-Extract-Alt offers significantly less functionality than the original PGN-Extract application. as it is very much a work in progress. Some effort has been put into making the user experience more interactive and generally friendlier for new users. The interface has command completion, help, tips, command history, etc - all of the things you would expect in a modern command line application.

Currently, the following functionality is offered:
* Engine Correlation Evaluation
* Tag Insertion and Editing
* Result Evaluation
* Duplicate Game Purging, Filtering and Isolation
* Plycount Filtering
* Result Filtering

For more information, see the Usage Documentation.

##Getting Started

####Pre-requisites

You should have the [Java Runtime Environment](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) installed. If you want to build from source, you should also install both [Git](https://git-scm.com/) and [Maven](https://maven.apache.org/).

####Installation

Simply go [here](https://github.com/bigtobster/pgn-extract-alt/tree/master/target) and download the JAR file. The JAR is entirely self contained. No further installation is necessary.

Note that currently only 64-bit systems are supported.

####Running

Open a Terminal window/Command Prompt. Navigate to the directory where the JAR has been download to then simply type the following command:

`java -jar <INSERT FILENAME>.jar`

####Building

If you just want to use PGN-Extract-Alt, you won't need to build it.

The recommended way of building PGN-Extract-Alt is as follows:

From a Terminal screen, navigate to the directory where you want to download and build PGN-Extract-Alt. Then run `git clone https://github.com/bigtobster/pgn-extract-alt.git`. The application will download (including the pre-built JAR in the target directory). Once this is finished, you'll need to navigate to the project directory with `cd pgn-extract-alt`. The POM.xml file should be in this directory. Firstly, run `mvn clean` followed by `mvn package`. This is likely to take a good 5 minutes or even more. Windows users may find that the build fails due to test failure. This is a known issue. Instead, try `mvn package -DskipTests` which will skip the problematic part of the build process.

Once you have successfully built the application, simplify navigate to `target` to find the JAR.

## Help and Guides

[Usage Documentation](https://github.com/bigtobster/pgn-extract-alt/wiki/Usage-Documentation)

[Extension Tutorial](https://github.com/bigtobster/pgn-extract-alt/wiki/Extension-Tutorial)

[Extension Documentation](https://github.com/bigtobster/pgn-extract-alt/wiki/Extension-Documentation)


## FAQs
**What is Engine Correlation Evaluation?**

_A full explanation can be found [here](https://github.com/bigtobster/pgn-extract-alt/wiki/Machine-Correlation-Functionality)_

***

**Can I contribute?**

_Yes! Just create a pull request._

***

**I'm stuck. Where can I get help?**

_If PGN-Extract-Alt is missing a piece of functionality that you need, consider extending it. Alternatively, do check out the original [PGN-Extract](https://www.cs.kent.ac.uk/people/staff/djb/pgn-extract/). If you've having difficulties extending PGN-Extract-Alt, contact the developers. The contact information is on the [README](https://github.com/bigtobster/pgn-extract-alt/blob/master/README.md)._