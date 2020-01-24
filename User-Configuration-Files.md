User Configuration files are at the center of the Minsicope DAQ Software. These files define how the software constructs its GUI, connects to data streams, and processes and saves data. User Configuration files are written in the human-readable JSON format and can (and should) be edited by the user using their favorite text editor (suggested editors: VS Code, Sublime, Notepad++). A quick JSON tutorial can be found [here](https://www.w3resource.com/JSON/introduction.php) but you likely can learn all the formatting/syntax you need by just looking at an [included example User Configuration file](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software/tree/master/userConfigs).

# Structure of User Configuration Files
Below will outline the layout and construction of these files. While you can write one from scratch, we suggest building off of an included example User Configuration file.

## General Configuration Information

## experiment

This is currently a work in progress and not implemented with software

## behaviorTracker

This is currently a work in progress and not fully implemented yet. When finished, it will define specific experiment protocols so that the software can control a behavior experiment while recording neural and behavioral activity.

## devices

### miniscopes

### cameras