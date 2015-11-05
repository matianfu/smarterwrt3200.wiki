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

The config and build sequence is:

1. config ti_rtos_config
2. config & build simplelink
3. build ti_rtos_config


## config ti_rtos_config

`Properties -> General -> Main (tab) -> Advanced Settings (group) -> Compiler version.`

Change Compiler version to the latest in your CCS installation, for me, it's `TI v5.2.2` instead of `TI v5.1.6`.

`Properties -> General -> RTSC (tab)`

Change XDCTools version to the latest.

In `Products and Repositories -> TI-RTOS for SimpleLink Wireless MCUs`, check the one with the latest version. The originally selected version is displayed as `2.1.0.03 [2.13.1.09]`, which means in project settings, this is set to `2.1.0.03` but the installed latest version for TI-RTOS is `2.13.1.09`. CCS will use the latest version instead.

In `Products and Repositoreis -> Other Repositories`, there are two important external repository paths. These two paths are usually wrong since they hard-coded the package version in path names.

They are TI-RTOS's bios and uia (Unified Instrumentation Architecture) packages respectively. For further understanding the architecture of TI-RTOS, visit:

http://processors.wiki.ti.com/index.php/TI-RTOS

TI-RTOS packages are not located in SDK folder. It depends where you installed the TI-ROTS packages. The installation is performed when you install TI-RTOS plug-in in TI's App Center inside CCS.

For me, they are located at `C:\ti\tirtos_simplelink_2_13_01_09`. The version number in path name may be different for you. Navigating into this folder you will find the `products` sub-folder there.

Select the paths in the list and press `edit` button, change the path names with the correct version number. For me they are:

* `C:\ti\tirtos_simplelink_2_13_01_09\products\bios_6_42_00_08\packages`
* `C:\ti\tirtos_simplelink_2_13_01_09\products\uia_2_00_02_39\packages`

Using absolute path names works. If you prefer to preserve the original format, which using relative path to environment variable, they should be:

* `${COM_TI_RTSC_TIRTOSSIMPLELINK_INSTALL_DIR}/products/bios_6_42_00_08/packages`
* `${COM_TI_RTSC_TIRTOSSIMPLELINK_INSTALL_DIR}/products/uia_2_00_02_39/packages`

Now press OK to update the project settings. If you open it again, you will found all entries mentioned above looks fine now. There are no blue circled `i` or yellow triangle `!` on this entry's icons.

## config and build simplelink

In `Properties -> General -> Main (tab)`, change `Compiler version` to appropriate value, as we have done previously.

Build this project. The build should be successful and `clean`. By `clean` we mean no warnings or errors are issued and the yellow `!` mark on project name in project explorer should be cleared.

## build ti_rtos_config

Now build the `ti_rtos_config` project. The build should be successful and clean.

## config and build driverlib

Correct the `Compiler version` as before, then build this project cleanly.

## config and build oslib

For some version of SDK, oslib target is set to free rtos rather than ti rtos by default. This should be changed if you are working on a project required ti rtos.

`Properties -> General -> Configuration`, press `Manage Configurations` button, select `ti_rtos` and click on `Set Active` button, press `OK` to close the dialog.

Also, don't forget to change the `Compiler version` to latest version installed.

Build the project cleanly.

# The Dependencies

Now, all prerequisite projects are built.

## ti_rtos_config project output

This project does NOT generate binaries (libs). It merely generate a compiler option file and a, which will be concatenated to the compile command line for the project that depends on ti_rtos.

This 

```
--endian=little -mv7M4 --float_support=vfplib --abi=eabi 
-I"C:/ti/ccsv6/ccs_base" 
-I"C:/ti/tirtos_simplelink_2_13_01_09/packages" 
-I"C:/ti/tirtos_simplelink_2_13_01_09/products/bios_6_42_00_08/packages" 
-I"C:/ti/tirtos_simplelink_2_13_01_09/products/uia_2_00_02_39/packages" 
-I"C:/ti/xdctools_3_31_01_33_core/packages" 
-I"C:/ti/CC3200SDK_1.1.0/cc3200-sdk/ti_rtos/ti_rtos_config/ccs/Default/configPkg/.." 
-IC:/ti/ccsv6/tools/compiler/ti-cgt-arm_5.2.2/include/rts 
-IC:/ti/ccsv6/tools/compiler/ti-cgt-arm_5.2.2/include  
-Dxdc_target_types__="ti/targets/arm/elf/std.h" 
-Dxdc_target_name__=M4 
-Dxdc_cfg__xheader__="\"C:/ti/CC3200SDK_1.1.0/cc3200-sdk/ti_rtos/ti_rtos_config/ccs/Default/configPkg/package/cfg/app_pem4.h\""
```

