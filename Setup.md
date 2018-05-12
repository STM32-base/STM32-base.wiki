Before you can start using the STM32-base project, you will need to install some additional software on your system. This setup guide assumes you are using a machine running a Linux Debian derivative (Debian, Ubuntu, Mint, to name a few). There is a good chance this guide can also be used for any other Unix-based system. Some of the steps in this guide may be a bit different on another system, though.

## Step 0: Create a workspace folder

This step is optional, but recommended, especially for unexperienced users. Create a folder which will contain the STM32-base project and some other stuff.

Create a folder named `STM32` anywhere on your system. Then move into this folder and create the following folders: `libraries`, `projects`, `templates`, `tools`. It should look something like this:

```
─┬ STM32
 ├─ libraries
 ├─ projects
 ├─ templates
 └─ tools
```

## Step 1: Install required software

The second step is installing any missing software on your system. You can skip any of the substeps if you already have that piece of software installed on your system.

### Install `git`

See [this guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) for installation instructions.

### Install `make`

For Debian based systems you can use the following command:

```
> sudo apt-get install make
```

**Note**: `make` is also part of the `build-essentials` package on Debian based systems.

### Install the GNU ARM Embedded Toolchain

> The GNU Arm Embedded toolchains are integrated and validated packages featuring the Arm Embedded GCC compiler, libraries and other GNU tools necessary for bare-metal software development on devices based on the Arm Cortex-M and Cortex-R processors.

_- [ARM](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm)_

The GNU ARM Embedded Toolchain can be installed through `apt-get`, however, this version seems to be outdated as it does not support Cortex-M7 processors. Therefore it is recommended to use download the GNU ARM Embedded Toolchain [directly from ARM, here](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads).

It is recommended to extract the contents of the downloaded archive to the `tools` folder we created earlier. This results in the following folder structure:

```
─┬ STM32
 ├─ libraries
 ├─ projects
 ├─ templates
 └┬ tools
  ├─ arm-none-eabi
  ├─ bin
  ├─ lib
  └─ share
```

### Install the ARM standard C and C++ libraries

Install the standard C and C++ libraries for ARM microcontrollers. These can be installed using `apt-get` and are named `libnewlib-arm-none-eabi` and `libstdc++-arm-none-eabi-newlib`.

```
> sudo apt-get install libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib
```

### Install the open-source alternative for ST-link

Install the open-source alternative for ST-link. See [their Github page](https://github.com/texane/stlink#installation) for installation instructions. This tool will be used to flash the device with an ST-link, both clones and official ST-links. It also provides a way to debug your device using GDB.

## Step 2: Clone this repository

Move back to your workspace folder. Clone this repository to your workspace folder.

```
> git clone git@github.com:ThomasGravekamp/STM32-base.git
```

This results in the following folder structure:

```
─┬ STM32
 ├─ libraries
 ├─ projects
 ├─ STM32-base
 ├─ templates
 └┬ tools
  ├─ arm-none-eabi
  ├─ bin
  ├─ lib
  └─ share
```

## Step 3: Clone any of the template repositories

The fourth step is to clone a template project. This project can be used as starting point for using the STM32-base project. Currently, the following six templates are available:

 * [STM32-base-F0-template](https://github.com/ThomasGravekamp/STM32-base-F0-template)
 * [STM32-base-F1-template](https://github.com/ThomasGravekamp/STM32-base-F1-template)
 * [STM32-base-F2-template](https://github.com/ThomasGravekamp/STM32-base-F2-template)
 * [STM32-base-F3-template](https://github.com/ThomasGravekamp/STM32-base-F3-template)
 * [STM32-base-F4-template](https://github.com/ThomasGravekamp/STM32-base-F4-template)
 * [STM32-base-F7-template](https://github.com/ThomasGravekamp/STM32-base-F7-template)

Move into the `templates` folder and clone one or more applicable template(s).

```
> git clone git@github.com:ThomasGravekamp/STM32-base-F0-template.git
> git clone git@github.com:ThomasGravekamp/STM32-base-F1-template.git
> git clone git@github.com:ThomasGravekamp/STM32-base-F2-template.git
> git clone git@github.com:ThomasGravekamp/STM32-base-F3-template.git
> git clone git@github.com:ThomasGravekamp/STM32-base-F4-template.git
> git clone git@github.com:ThomasGravekamp/STM32-base-F7-template.git
```

This results in the following folder structure:

```
─┬ STM32
 ├─ libraries
 ├─ projects
 ├─ STM32-base
 ├┬ templates
 │├─ STM32-base-F0-template
 │├─ STM32-base-F1-template
 │├─ STM32-base-F2-template
 │├─ STM32-base-F3-template
 │├─ STM32-base-F4-template
 │└─ STM32-base-F7-template
 └┬ tools
  ├─ arm-none-eabi
  ├─ bin
  ├─ lib
  └─ share
```

## Step 4: Test your setup

Move into one of the template projects. Create a symbolic link to the STM32-base project in there.

```
ln -s ../../STM32-base
```

When you have done this, it should be possible to compile the code found in the template project. This can be done by running the following command:

```
make
```

If compilation comleted without any errors, you have successfully installed the STM32-base project and one or more of its templates.

## Step 5: Flasing

The next thing to do is flashing your compiled code to your STM32 device. All templates are made to "Blink" GPIO bank C pin 13 by default. This _should_ work on all devices in the supported series.

Before flashing, make sure to:

 * have changed the device name in your templates make file;
 * have changed the GPIO bank if your device does not support GPIO bank C;
 * and changed the GPIO pin number being "Blinked" to a pin connected to a LED

If you manually add a LED, connect:

 * the anode (+ side, long leg) to the 3.3V source of your development board;
 * the cathode (- side, short leg) to a resistor (100Ω should be fine);
 * the other side of the resistor to a GPIO port of your choice

If you've done al things listed above, you should be able to flash a LED, either one solderd on your development board or a external one.
