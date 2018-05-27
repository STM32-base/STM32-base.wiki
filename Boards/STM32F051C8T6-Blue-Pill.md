![F0 Blue Pill](assets/boards/STM32F051C8T6_Blue_Pill-1.jpg)

The **F0 Blue Pill** is a small Chinese development board featuring a `STM32F051C8T6` microcontroller. This board can be bought from Ebay and Aliexpress. It is very similar to the "original" Blue Pill board.

# Microcontroller

This board features a `STM32F051C8T6` microcontroller in a LQFP48 package. Refer to the table below for more information on this device.

| Device           | STM32F051C8T6 |
| ---------------- | ------------- |
| Package          |        LQFP48 |
| Core             |     Cortex-M0 |
| FLASH            |          16KB |
| SRAM             |           8KB |
| Max. Clock Speed |         48MHz |

## Crystals

This board features a HSE (High Speed External) crystal and a LSE (Low Speed External) crystal. The HSE oscillates at a frequency of 8MHz. The LSE crystal oscillates at a frequency of 32.768kHz.

# Power

This board has a XC6204 voltage regulator capable of providing +3.3V at 150mA. It can be powered through USB via the Micro-USB connector or via one of the +5V pins. Alternatively, this board can be powered directly via a +3.3V power source.

_Warning: The +5V pins on this board are directly connected to the +5V pin of the USB connector. There are no protection diodes in place. This means you can not power the board through USB and a 5 volt power supply at the same time._

# Features

## Connectivity

### Header 1

The upper main header as seen on the top view. Pins listed in a clock-wise order.

| Pin   | Connected to | Remarks |
| ----: | ------------ | ------- |
| G     | Ground plane |         |
| G     | Ground plane |         |
| 3.3   |   +3.3V rail |         |
| B2    |          PB2 |         |
| B11   |         PB11 |         |
| B10   |         PB10 |         |
| B1    |          PB1 |         |
| B0    |          PB0 |         |
| A7    |          PA7 |         |
| A6    |          PA6 |         |
| A5    |          PA5 |         |
| A4    |          PA4 |         |
| A3    |          PA3 |         |
| A2    |          PA2 |         |
| A1    |          PA1 |         |
| A0    |          PA0 |         |
| C15   |         PC15 |         |
| C14   |         PC14 |         |
| C13   |         PC13 |         |
| VB    |         VBAT |         |

### Header 2

The lower main header as seen on the top view. Pins listed in a clock wise order.

| Pin   | Connected to | Remarks |
| ----: | ------------ | ------- |
| 3.3   |   +3.3V rail |         |
| G     | Ground plane |         |
| 5V    |     +5V rail | Directly connected to the micro USB VCC pin. |
| B9    |          PB9 |         |
| B8    |          PB8 |         |
| B7    |          PB7 |         |
| B6    |          PB6 |         |
| B5    |          PB5 |         |
| B4    |          PB4 |         |
| B3    |          PB3 |         |
| A15   |         PA15 |         |
| A12   |         PA12 |         |
| A11   |         PA11 |         |
| A10   |         PA10 |         |
| A9    |          PA9 |         |
| A8    |          PA8 |         |
| B15   |         PB15 |         |
| B14   |         PB14 |         |
| B13   |         PB13 |         |
| B12   |         PB12 |         |

### Micro-USB

This board has a Micro-USB connector. Only the +5V and GND pins of this connector are connected since the `STM32F051C8T6` does not support USB connectivity.

| Pin   | Connected to | Remarks |
| ----: | ------------ | ------- |
| VCC   |     +5V rail | Warning: This pin is directly connected to the 5V pins on the headers. Do not use USB while connected to an external power supply. |
| D-    |         N.C. |         |
| D+    |         N.C. |         |
| ID    |         N.C. |         |
| GND   | Ground plane |         |

### SWD Header

| Pin   | Connected to | Remarks |
| ----: | ------------ | ------- |
| GND   | Ground plane |         |
| CLK   |         PA14 | Clock, connect to SWCLK on debugger. |
| DIO   |         PA13 | Data In/Out, connect to SWDIO on debugger. |
| 3.3   |   +3.3V rail |         |

## LEDs

| Name | Use   | Remarks |
| ---- | ----: | ------- |
|  PWR | Power | Indicates power on the +3.3V rail. |
| PC13 | USER1 | User controlable, connected to PA4. |

## Buttons, switches and jumpers

| Name  | Device       | Type         | Use |
| ----- | ------------ | ------------ | --- |
| REST  | Reset button |  Push button | Resets the device by pulling the NRST low. |
| BOOT0 | BOOT0 jumper | 1-way Jumper | Used to select boot mode. Put jumper in place to pull BOOT0 up. |

# PCB

The PCB has a blue solder mask. Its size is 53mm by 23mm, excluding headers and connectors. The PCB has no mounting holes. However, it fits in a breadboard.

# Pictures

![F0 Blue Pill](assets/boards/STM32F051C8T6_Blue_Pill-1.jpg)

![F0 Blue Pill Top view](assets/boards/STM32F051C8T6_Blue_Pill-2.jpg)

![F0 Blue Pill Bottom view](assets/boards/STM32F051C8T6_Blue_Pill-3.jpg)
