# Gradle
[Gradle](http://gradle.org/) is a build assistant which has the ability to streamline the build process by running multiple tasks on build (e.g. Compiling the Code, Creating JavaDoc, Pushing Jars to Download Page. All in one command) as well as interfacing with maven to easily download dependencies.

## Gradle info
All Gradle commands are in the format of 'gradlew' on Windows and './gradle ' on Mac. Use the appropiate choice when executing these commands. Run 'gradlew tasks' for information on the possible tasks to run with gradle.  
To access a directory through the command line on Windows open directory in explorer and 'Shift+Right-Click' and select 'Open command window here.' and on mac run the Application Terminal and cd into the directory.

## Setup
Clone it using [Github Desktop](https://desktop.github.com/).  
Open the directory from the command line and run 'gradlew eclipse' for the Eclipse environment or 'gradlew idea' for the Intellij Idea environment, to open the eclipse environment open eclipse and import the project, for the Intellij Idea environment open the file called 'RobotCode2017.ipr'.

## Build
Open the directory from the command line and run 'gradlew build'

## Build & Deploy
Open the directory from the command line and run 'gradlew deploy'