![Blue Pill](assets/boards/STM32F103C8T6_Blue_Pill-1.jpg)

The **Blue Pill** might be one of the most populair Chinese development boards featuring a `STM32F103C8T6` microcontroller. This board can be bought from Ebay and Aliexpress. It got its name from a [forum post](http://www.stm32duino.com/viewtopic.php?f=28&t=117&hilit=blue+pill) at the STM32duino forums.

# Microcontroller

This board features an `STM32F103C8T6` microcontroller in an LQFP48 package. Refer to the table below for more information on this specific device.

| Device           | STM32F103C8T6 |
| ---------------- | ------------- |
| Package          | LQFP48        |
| Core             | Cortex-M3     |
| FLASH            | 64KB          |
| SRAM             | 20KB          |
| Max. Clock Speed | 72MHz         |

## Crystals

This board features a HSE (High Speed External) crystal and a LSE (Low Speed External) crystal. The HSE oscillates at a frequency of 8MHz. The LSE crystal oscillates at a frequency of 32.768kHz.

# Power

This board has [TX Electronics TX6211B (designator: DE=A1D)](http://www.txsemi.com/Upload/TX6211B_V12-11264794020.pdf) voltage regulator capable of providing +3.3V at 300mA. It can be powered through USB via the Micro-USB connector or via one of the +5V pins. Alternatively, this board can be powered directly via a +3.3V power source.

_Warning: The +5V pins on this board are directly connected to the +5V pin of the USB connector. There are no protection diodes in place. This means you can not power the board through USB and a 5 volt power supply at the same time._

# Features

## Connectivity

### Header 1

The upper main header as seen on the top view. Pins are listed in a clock-wise order.

| Pin   | Connected to |
| ----: | ------------ |
| G     | Ground plane |
| G     | Ground plane |
| 3.3   | +3.3V rail   |
| R     | NRST         |
| B11   | PB11         |
| B10   | PB10         |
| B1    | PB1          |
| B0    | PB0          |
| A7    | PA7          |
| A6    | PA6          |
| A5    | PA5          |
| A4    | PA4          |
| A3    | PA3          |
| A2    | PA2          |
| A1    | PA1          |
| A0    | PA0          |
| C15   | PC15         |
| C14   | PC14         |
| C13   | PC13         |
| VB    | VBAT         |

### Header 2

The lower main header as seen on the top view. Pins are listed in a clock-wise order.

| Pin   | Connected to |
| ----: | ------------ |
| 3.3   | +3.3 rail    |
| G     | Ground plane |
| 5V    | +5V rail     |
| B9    | PB9          |
| B8    | PB8          |
| B7    | PB7          |
| B6    | PB6          |
| B5    | PB5          |
| B4    | PB4          |
| B3    | PB3          |
| A15   | PA15         |
| A12   | PA12         |
| A11   | PA11         |
| A10   | PA10         |
| A9    | PA9          |
| A8    | PA8          |
| B15   | PB15         |
| B14   | PB14         |
| B13   | PB13         |
| B12   | PB12         |

### Micro-USB

_Warning: The +5V pin is directly connected to the +5V pins on the headers. Do not use USB power while connected to an external power supply._

| Pin   | Connected to |
| ----: | ------------ |
| VCC   | +5V rail     |
| D-    | PA11         |
| D+    | PA12         |
| ID    | N.C.         |
| GND   | Ground plane |

### SWD Header

| Pin   | Connected to |
| ----: | ------------ |
| GND   | Ground plane |
| CLK   | PA14         |
| DIO   | PA13         |
| 3V3   | +3.3V rail   |

## LEDs

| Name | Use   | Remarks |
| ---- | ----: | ------- |
| PWR  | Power | Indicates power on the +3.3V rail. |
| PC13 | USER1 | User controlable, connected to PC13. |

## Buttons, switches and jumpers

| Name  | Device       | Type         | Use |
| ----- | ------------ | ------------ | --- |
| RESET | Reset button | Push button  | Resets the device by pulling NRST low. |
|     - | BOOT0 jumper | 3-way jumper | Used to select boot mode. |
|     - | BOOT1 jumper | 3-way jumper | Used to select boot mode. |

# PCB

The PCB has a blue solder mask. Its size is 53mm by 23mm, excluding headers and connectors. The PCB has no mounting holes. However, it fits in a breadboard.

# Pictures

![Blue Pill](assets/boards/STM32F103C8T6_Blue_Pill-1.jpg)

![Blue Pill Top view](assets/boards/STM32F103C8T6_Blue_Pill-2.jpg)

![Blue Pill Bottom view](assets/boards/STM32F103C8T6_Blue_Pill-3.jpg)

![Blue Pill Variations](assets/boards/STM32F103C8T6_Blue_Pill-4.jpg)
