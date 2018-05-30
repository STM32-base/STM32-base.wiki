![RobotDyn Black Pill](assets/boards/STM32F103C8T6_RobotDyn_Black_Pill-1.jpg)

The **RobotDyn Black Pill** is a variation on the better known [Blue Pill](STM32F103C8T6-Blue-Pill). It features a `STM32F103C8T6` microcontroller. This board can be bought from Ebay and Aliexpress. Its name is a variation on the Blue Pill board.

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

This board has an unknown voltage regulator (designator: S20A) capable of providing +3.3V at 180mA. This limit is noted on the underside of the board. It can be powered through USB via the Micro-USB connector or via one of the +5V pins. Alternatively, this board can be powered directly via a +3.3V power source.

# Features

## Connectivity

### Header 1

The upper main header as seen on the top view. Pins are listed in a clock-wise order.

| Pin   | Connected to |
| ----: | ------------ |
| GND   | Ground plane |
| GND   | Ground plane |
| 3V3   | +3.3V rail   |
| RST   | NRST         |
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
| VBT   | VBAT         |

# Header 2

The lower main header as seen on the top view. Pins are listed in a clock-wise order.

| Pin   | Connected to |
| ----: | ------------ |
| 3V3   | +3.3 rail    |
| GND   | Ground plane |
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
| ON   | Power | Indicates power on the +3.3V rail. |
| L    | USER1 | User controlable, connected to PC13. |

## Buttons, switches and jumpers

| Name  | Device       | Type         | Use |
| ----- | ------------ | ------------ | --- |
| RST   | Reset button | Push button  | Resets the device by pulling NRST low. |
|     - | BOOT0 jumper | 3-way jumper | Used to select boot mode. |
|     - | BOOT1 jumper | 3-way jumper | Used to select boot mode. |

# PCB

The PCB has a black solder mask. Its size is 53mm by 18mm, excluding headers and connectors. The PCB has no mounting holes. However, it fits in a breadboard.

# Pictures

![RobotDyn Black Pill](assets/boards/STM32F103C8T6_RobotDyn_Black_Pill-1.jpg)

![RobotDyn Black Pill Top view](assets/boards/STM32F103C8T6_RobotDyn_Black_Pill-2.jpg)

![RobotDyn Black Pill Bottom view](assets/boards/STM32F103C8T6_RobotDyn_Black_Pill-3.jpg)
