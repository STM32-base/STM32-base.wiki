![STM32F030 DEMO BOARD V1.1](assets/boards/STM32F030F4P6_STM32F030_DEMO_BOARD_V1.1-1.jpg)

The **STM32F030 DEMO BOARD V1.1** is a small Chinese development board featuring a `STM32F030F4P6` microcontroller. This board can be bought from Ebay and Aliexpress. Actual board design may vary.

# Microcontroller

This board features an `STM32F030F4P6` device in a TSSOP20 package. It is the smallest device available in the STM32 family. Refer to the table below for more information on this specific device.

| Device           | STM32F030F4P6 |
| ---------------- | ------------- |
| Package          | TSSOP20       |
| Core             | Cortex-M0     |
| FLASH            | 16KB          |
| SRAM             | 4KB           |
| Max. Clock Speed | 48MHz         |

## Crystals

This board features only an HSE (High Speed External) crystal. This crystal oscillates at a frequency of 8MHz.

# Power

This board has an [Advanced Monolithic AMS1117](http://www.advanced-monolithic.com/pdf/ds1117.pdf) voltage regulator capable of providing +3.3V at 1000mA. It can be powered through USB via the Micro-USB connector or via one of the +5V pins. Alternatively, this board can be powered directly via a +3.3V power source.

_Warning: The +5V pins on this board are directly connected to the +5V pin of the USB connector. There are no protection diodes in place. This means you can not power the board through USB and a 5 volt power supply at the same time._

# Features

## Connectivity

### Header 1

The upper main header as seen on the top view. Pins listed in a clock-wise order.

| Pin   | Connected to |
| ----: | ------------ |
| 5V    | +5V rail     |
| 5V    | +5V rail     |
| PA14  | PA14         |
| PA13  | PA13         |
| PA10  | PA10         |
| PA9   | PA9          |
| PB1   | PB1          |
| PA7   | PA7          |
| PA6   | PA6          |
| PA5   | PA5          |
| 3V3   | +3.3V rail   |

### Header 2

The lower main header as seen on the top view. Pins listed in a clock-wise order.

| Pin   | Connected to |
| ----: | ------------ |
| GND   | Ground plane |
| PA4   | PA4          |
| PA3   | PA3          |
| PA2   | PA2          |
| PA1   | PA1          |
| PA0   | PA0          |
| VDDA  | VDDA         |
| NRST  | NRST         |
| PF1   | PF1          |
| PF0   | PF0          |
| BOOT0 | BOOT0        |

### Micro-USB

This board has a Micro-USB connector. Only the +5V and GND pins of this connector are connected since the `STM32F030F4P6` does not support USB connectivity.

_Warning: The +5V pin is directly connected to the +5V pins on the headers. Do not use USB power while connected to an external power supply._

| Pin   | Connected to |
| ----: | ------------ |
| VCC   | +5V rail     |
| D-    | N.C.         |
| D+    | N.C.         |
| ID    | N.C.         |
| GND   | Ground plane |

### Serial Header

| Pin   | Connected to |
| ----: | ------------ |
| 3V3   | +3.3V rail   |
| GND   | Ground plane |
| TXD   | PA9          |
| RXD   | PA10         |

### SWD Header

| Pin   | Connected to |
| ----: | ------------ |
| 3V3   | +3.3V rail   |
| DIO   | PA13         |
| CLK   | PA14         |
| GND   | Ground plane |

## LEDs

| Name | Use   | Remarks |
| ---- | ----: | ------- |
|    - | Power | Indicates power on the +3.3V rail. |
|    - | USER1 | User controlable, connected to PA4. |


## Buttons, switches and jumpers

| Name  | Device       | Type         | Use |
| ----- | ------------ | ------------ | --- |
|     - | Reset button | Push button  | Resets the device by pulling NRST low. |
|     - | BOOT0 jumper | 2-way Jumper | Used to select boot mode. |

# PCB

The PCB has a blue solder mask. Its size is 45mm by 30mm, excluding headers and connectors. The PCB has four mounting holes.

# Pictures

![STM32F030 DEMO BOARD V1.1](assets/boards/STM32F030F4P6_STM32F030_DEMO_BOARD_V1.1-1.jpg)

![STM32F030 DEMO BOARD V1.1 Top view](assets/boards/STM32F030F4P6_STM32F030_DEMO_BOARD_V1.1-2.jpg)

![STM32F030 DEMO BOARD V1.1 Bottom view](assets/boards/STM32F030F4P6_STM32F030_DEMO_BOARD_V1.1-3.jpg)

![STM32F030 DEMO BOARD V1.1 Variations](assets/boards/STM32F030F4P6_STM32F030_DEMO_BOARD_V1.1-4.jpg)
