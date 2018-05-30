![LC Technology](assets/boards/STM32F051C8T6_LC_Technology-1.jpg)

The **LC Technology** is a small Chinese development board featuring a `STM32F051C8T6` microcontroller. This board can be bought from Ebay and Aliexpress.

# Microcontroller

This board features a `STM32F051C8T6` microcontroller in a LQFP48 package. Refer to the table below for more information on this specific device.

| Device           | STM32F051C8T6 |
| ---------------- | ------------- |
| Package          | LQFP48        |
| Core             | Cortex-M0     |
| FLASH            | 16KB          |
| SRAM             | 8KB           |
| Max. Clock Speed | 48MHz         |

## Crystals

This board features a HSE (High Speed External) crystal and a LSE (Low Speed External) crystal. The HSE oscillates at a frequency of 8MHz. The LSE crystal oscillates at a frequency of 32.768kHz.

# Power

This board has an [Advanced Monolithic AMS1117](http://www.advanced-monolithic.com/pdf/ds1117.pdf) voltage regulator capable of providing +3.3V at 1000mA. It can be powered through USB via the Micro-USB connector. Alternatively, this board can be powered directly via a +3.3V power source.

_Warning: The +5V pins on this board are directly connected to the +5V pin of the USB connector. There are no protection diodes in place. This means you can not power the board through USB and a 5 volt power supply at the same time._

# Features

## Connectivity

### Header 1

The upper main header as seen on the top view. Pins listed in a clock-wise order, alternating the outer pin with the inner pin.

| Pin   | Connected to |
| ----: | ------------ |
| GND   | Ground plane |
| VCC   | +3.3V rail   |
| PB9   | PB9          |
| PB8   | PB8          |
| PB7   | PB7          |
| PB6   | PB6          |
| PB5   | PB5          |
| PB4   | PB4          |
| PB3   | PB3          |
| PA15  | PA15         |
| CLK   | PA14         |
| PF7   | PF7          |
| PF6   | PF6          |
| DAT   | PA13         |
| PA12  | PA12         |
| PA11  | PA11         |
| PA8   | PA8          |
| PB15  | PB15         |
| PB14  | PB14         |
| PB13  | PB13         |
| PB12  | PB12         |

### Header 2

The lower main header as seen on the top view. Pins listed in a clock-wise order, alternating the outer pin with the inner pin.

| Pin   | Connected to |
| ----: | ------------ |
| VCC   | +3.3V rail   |
| GND   | Ground plane |
| PB11  | PB11         |
| PB10  | PB10         |
| PB2   | PB2          |
| PB1   | PB1          |
| PB0   | PB0          |
| PA7   | PA7          |
| PA6   | PA6          |
| PA5   | PA5          |
| PA4   | PA4          |
| PA3   | PA3          |
| PA2   | PA2          |
| PA1   | PA1          |
| PA0   | PA0          |
| NRST  | NRST         |
| PF1   | PF1          |
| PF0   | PF0          |
| PC15  | PC15         |
| PC14  | PC14         |
| PC13  | PC13         |
| VBAT  | VBAT         |

### Mini-USB

This board has a Mini-USB connector. Only the +5V and GND pins of this connector are connected since the `STM32F051C8T6` does not support USB connectivity.

_Warning: The +5V pin is directly connected to the +5V pins on the headers. Do not use USB power while connected to an external power supply._

| Pin   | Connected to |
| ----: | ------------ |
| VCC   |     +5V rail |
| D-    |         N.C. |
| D+    |         N.C. |
| ID    |         N.C. |
| GND   | Ground plane |

### SWD Header

| Pin   | Connected to |
| ----: | ------------ |
| 3.3V  |   +3.3V rail |
| DAT   |         PA13 |
| CLK   |         PA14 |
| GND   | Ground plane |

### Serial Header

| Pin   | Connected to |
| ----: | ------------ |
| 5V    | +5V rail     |
| TX    | PA9          |
| RX    | PA8          |
| GND   | Ground plane |

## LEDs

| Name | Use   | Remarks |
| ---- | ----- | ------- |
| D1   | Power | Indicates power on the +3.3V rail. |
| D2   | USER1 | User controlable, connected to PC13 |

## Buttons, switches and jumpers

| Name  | Device       | Type         | Use |
| ----- | ------------ | ------------ | --- |
|     - | Reset button | Push button  | Resets the device by pulling NRST low. |
|     - | BOOT0 jumper | 3-way jumper | Used to select boot mode. |
|     - | BOOT1 jumper | 3-way jumper | Used to select boot mode. |

# PCB

The PCB has a blue solder mask. Its size is 53mm by 32.5mm, excluding headers and connectors. The PCB has two mounting holes.

# Pictures

![LC Technology](assets/boards/STM32F051C8T6_LC_Technology-1.jpg)

![LC Technology Top view](assets/boards/STM32F051C8T6_LC_Technology-2.jpg)

![LC Technology Bottom view](assets/boards/STM32F051C8T6_LC_Technology-3.jpg)

