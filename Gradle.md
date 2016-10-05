# Gradle
[Gradle](http://gradle.org/) is a build assistant which has the ability to streamline the build process by running multiple tasks on build (e.g. Compiling the Code, Creating JavaDoc, Pushing Jars to Download Page. All in one command) as well as interfacing with maven to easily download dependencies.

## Gradle info
If you have not [Setup Java](https://github.com/Team-2502/RobotCode2017/wiki/Java) do that now.  
All Gradle commands are in the format of `gradlew` on Windows and `./gradlew` or `bash gradlew` on Mac and Linux. Use the appropiate choice when executing these commands. Run `gradlew tasks` for information on the possible tasks to run with gradle.  
To access a directory through the command line on Windows open directory in explorer and `Shift+Right-Click` and select `Open command window here.` and on mac run `/Applications/Utilities/Terminal.app` and `cd` into the directory or in `System Preferences` goto `Keyboard->Shortcuts->Services` and check the box for `New Terminal at Folder`, then `Right-Click` the folder in finder and `Services->New Terminal at Folder`. If you get the error while running `Unsupported major.minor version 52.0` add `-Dorg.gradle.java.home=/Users/%USER%/Library/Java/jdk%JAVA_VERSION%/Contents/Home/` - where `%VERSION_NUMBER%` is a variable number and `%USER%` is your username (Student ID), you can also replace `/User/%USER%/` with `~/` but absolute paths may be more reliable - to the command. If you get the error `No Java runtime present, requesting install.` run `export /Users/%USER%/Library/Java/jdk%JAVA_VERSION%/Contents/Home/` - where `%VERSION_NUMBER%` is a variable number and `%USER%` is your username (Student ID), you can also replace `/User/%USER%/` with `~/` but absolute paths may be more reliable - before running any other gradle commands.

## Setup
Clone this project using [Github Desktop](https://desktop.github.com/).  
Open the directory from the command line and run 'gradlew eclipse' for the Eclipse environment or 'gradlew idea' for the Intellij Idea environment, to open the eclipse environment open eclipse and import the project, for the Intellij Idea environment open the file called 'RobotCode2017.ipr'.

## Build
Open the directory from the command line and run 'gradlew build'

## Build & Deploy
Open the directory from the command line and run 'gradlew deploy'