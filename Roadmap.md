# STM32-base Roadmap

This roadmap contains a list of things still to be done. This list has no particular order or priority. If you want to contribute, great! Please see [CONTRIBUTING.md]() first!

## Documentation

 * Add pages for each development board owned.
 * Update devices wiki page.
 * Add guide on flashing and debugging devices using an ST-link, both clones and official devices.
 * Add guide on flashing devices using a serial port.

## Linker files

 * Get rid of the CCM SRAM definitions for devices not having this type of memory.
 * Add support for backup SRAM, DTCM, and ITCM, _if_ these types of memory should be separate entities in linker files.
 * Improve README.md.

## Make files

 * Add option to use the STM HAL.
 * Add option to flash over serial port.

## Startup

None at the moment.

## System

 * Find a way to include a recent verseion of the the [ARM CMSIS](https://developer.arm.com/embedded/cmsis), if useful.
 * Expand README.md of the system folder.

## Others

 * Develop and publish lib(s) for device peripherals.
 * Buy STM32F3 and STM32F7 development boards to actually test the files for these chips.

