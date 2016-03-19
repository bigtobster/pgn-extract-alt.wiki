# How To Extend PGN-Extract-Alt

This document aims to supply developers for general information on how to extend PGN-Extract-Alt as well as information on how it works overall. If you just want to develop a filter, scan this document and then take a look at the [tutorial](https://github.com/bigtobster/pgn-extract-alt/wiki/Extension-Tutorial).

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

####PGN-Extract-Alt API Documentation

Extensive technical documentation is available [here](https://github.com/bigtobster/pgn-extract-alt/tree/master/target/site). Open index.html in a web browser. The following artefacts are available:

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

####Contexts

####Engine Interaction

####Exporting JARs

####Testing