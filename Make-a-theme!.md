# How to make a Substratum theme

![Whoops](http://i.imgur.com/nEZf9r4.gif)

There are two types of Substratum as of this date (8/20/16)
* Substratum OMS
* Substratum Legacy (RRO)

## Getting started
In order to make a Substratum compatible theme, you will need to use the official Substratum theme template, which can be found in [this repository](https://github.com/TeamSubstratum/SubstratumThemeTemplate).

To start, fork that project on GitHub and open it up with Android Studio (I use Android Studio 2.1.2 and Android Studio 2.2 Preview Canary, although these versions don't matter, you should keep yourself up to date with the latest Google has to offer).

## Step 1: Package name

The FIRST thing you need to change is the package identifier (the name the app identifies as) to something more meaningful to you in [build.gradle](https://github.com/TeamSubstratum/SubstratumThemeTemplate/blob/master/app/build.gradle):

```applicationId "substratum.theme.template"```

Change this to:

```applicationId "com.yourname.themename"```

### Change project structure (optional)
* Look at the "Project" panel in Android Studio (the one on the left). 
* In the top right corner, you will see a little "gear icon". 
* Click on it.
* In the dialog that opens, click on "Compact Empty Middle Packages".
* Select the "substratum" folder (in JAVA/com) and right click it. 
* Choose "Refactor" and then "Rename".
* A warning window will pop up. Just click on "Rename package".
* Enter the desired first part of your package name (should be same as that in applicationId of build.gradle) and click refactor.
* At the bottom of the screen a refactoring preview will appear. Just click on "DO REFACTOR" at the left corner.
* Do the same with the theme and template folders, name it same as the name in applicationId of build.gradle.