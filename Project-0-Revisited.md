Project 0 is the TI's first example tutorial.

It is literally described in document `swru376c.pdf`; the last character `c` in the file name is version number from TI's file naming convention. So it may be changed to `d`, `e`, etc in the future. This document is titled as `CC3200 SimpleLink Wi-Fi and IoT Solution With MCU LaunchPad Getting Started Guide - User's Guide`

TI provided a video training page for this tutorial:

https://training.ti.com/simplelink-wi-fi-cc3200-project-0-code-composer-studio-ide

And the video is also uploaded to youtube:

https://www.youtube.com/watch?v=xbh9I8waq5g

Why revisit this tutorial? A few reasons. 

First, the tutorial used an old version of CCS. After importing the project files, there are a few trivial glitches need to be cleaned. 

Second, Eclipse (CCS) is not very friendly with git. There are some knowledge about the folder and file locations you should know, otherwise you may be frustrated sometimes. 

Third, TI organized the SDK and project folders in a complex way, some sort of over-design. For TI this is reasonable since it has so many chips and platforms. It's better to organize the code in a sophisticated way to maximize the code reuse and make them all maintainable. But this puts extra burden to developers focusing on single platform. Many files required and used in single project, are distributed in different folders and other project, so it is necessary to illustrate the dependency clearly and find an appropriate way to manage them in version control system.

Let's begin.

# Import Project 0 Projects

Import the following project from SDK folder according to the tutorial:

* driverlib
* oslib
* simplelink
* ti_rtos_config
* wlan_station

The compilation sequence is:

1. ti_rtos_config
2. 


## ti_rtos_config

`project properties -> General -> Main (tab) -> Advanced Settings (group) -> Compiler version.`

Change Compiler version to the latest in your CCS installation, for me, it's `TI v5.2.2` instead of `TI v5.1.6`.

