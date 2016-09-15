# Java
We develop our code in java, to be able to do this on our macs we need java 1.8, this page will explain how to manually install JDK 1.8 onto a mac with restricted access.

## Pre-Setup
For this we are going to need to be able to view hidden files and folders, to enable this option open `/Applications/Utilities/Terminal.app` and run the command `defaults write com.apple.finder AppleShowAllFiles YES`, once you have run that command you can close Terminal (`Cmd + Q`), then hold the `Alt/Option` key and right click on finder, then select relaunch.

We will also need an application called `Pacifist` you can download the latest version [here](https://www.charlessoft.com/cgi-bin/pacifist_download.cgi?type=zip).

## Eclipse
First we need to have eclipse installed Eclipse, you can either use the (mildly outdated) version in Self-Service or manually download the latest version. If you choose to manually download the latest version go to the [Eclipse download page](http://www.eclipse.org/downloads/eclipse-packages/) and download the latest `Eclipse IDE for Java EE Developers`. Extract the archive with the default utility. We are going to put Eclipse in our applications folder, to do this open finder and press `Shift + Cmd + G` and enter `~`, this will take you to your user directory, inside this folder open the folder `Applications` if this folder does not exist create a new folder by selecting the gear at the top of the finder window and clicking `New Folder`. Move `Eclipse.app` from your downloads folder into `~/Applications/`.

## Java
To get the latest JDK go to the [JDK downloads page](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html), in the first box with downloads select the radio button `Agree License Agreement` and then download `jdk-%MAJOR%u%MINOR%-macosx-x64.dmg` where `%MAJOR%` and `%MINOR%` are variable version numbers.