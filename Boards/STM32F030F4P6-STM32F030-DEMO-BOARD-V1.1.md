![STM32F030 DEMO BOARD V1.1](assets/boards/STM32F030F4P6_STM32F030_DEMO_BOARD_V1.1-4.jpg)

The **STM32F030 DEMO BOARD V1.1** is a small Chinese development board featuring an `STM32F030F4P6` microcontroller. The `STM32F030F4P6` is the smallest device available in the STM32 family when it comes to pin count.

_Warning: The +5V pins on this board are directly connected to the +5V pin of the USB connector. There is no protection in place. Do not power this board through USB and an external power supply at the same time._

_Note: Because the `STM32F030F4P6` does not support USB, only the power pins on the USB connector are connected._

<table>
    <tr>
        <td rowspan="6"><b>Microcontroller</b></td>
        <td>Part</td>
        <td>STM32F030F4P6</td>
    </tr>
    <tr>
        <td>Package</td>
        <td>TSSOP20</td>
    </tr>
    <tr>
        <td>Core</td>
        <td>Cortex-M0</td>
    </tr>
    <tr>
        <td>FLASH</td>
        <td>16KB</td>
    </tr>
    <tr>
        <td>SRAM</td>
        <td>4KB</td>
    </tr>
    <tr>
        <td>Max. Clock Speed</td>
        <td>48MHz</td>
    </tr>
    <tr>
        <td rowspan="2"><b>Crystals</b></td>
        <td>HSE (High Speed External)</td>
        <td>8MHz</td>
    </tr>
    <tr>
        <td>LSE (Low Speed External)</td>
        <td>None</td>
    </tr>
    <tr>
        <td rowspan="4"><b>Power</b></td>
        <td>Sources</td>
        <td><code>3V3</code> pin (+3.3V)<br>USB connector (+5V)<br><code>5V</code> pin (+5V)</td>
    </tr>
    <tr>
        <td>Regulator</td>
        <td><a href="http://www.advanced-monolithic.com/pdf/ds1117.pdf">AMS1117</a></td>
    </tr>
    <tr>
        <td>Output</td>
        <td>+3.3V @ 1000mA</td>
    </tr>
    <tr>
        <td>Battery holder</td>
        <td>No</td>
    </tr>
    <tr>
        <td rowspan="4"><b>Connectivity</b></td>
        <td>Headers</td>
        <td>2x 1x11 male dupont (2.54mm)</td>
    </tr>
    <tr>
        <td>Specific</td>
        <td>Serial (1x4 male dupont (2.54mm))</td>
    </tr>
    <tr>
        <td>Debug</td>
        <td>SWD (1x4 male dupont (2.54mm))</td>
    </tr>
    <tr>
        <td>USB</td>
        <td>Micro (power only)</td>
    </tr>
    <tr>
        <td rowspan="3"><b>I/O</b></td>
        <td>LEDs</td>
        <td>1x Power LED (+3.3V)<br>1x User controllable LED (<code>PA4</code>)</td>
    </tr>
    <tr>
        <td>Buttons, switches and jumpers</td>
        <td>1x Reset button (<code>NRST</code>)<br>1x 2-way jumper (<code>BOOT0</code>)</td>
    </tr>
    <tr>
        <td>Other devices</td>
        <td>None</td>
    </tr>
    <tr>
        <td rowspan="3"><b>PCB</b></td>
        <td>Colour</td>
        <td>Blue</td>
    </tr>
    <tr>
        <td>Size</td>
        <td>45mm x 30mm</td>
    </tr>
    <tr>
        <td>Mounting</td>
        <td>4 mounting holes (M3)</td>
    </tr>
</table>

# Pictures

![STM32F030 DEMO BOARD V1.1](assets/boards/STM32F030F4P6_STM32F030_DEMO_BOARD_V1.1-1.jpg)

![STM32F030 DEMO BOARD V1.1 Top view](assets/boards/STM32F030F4P6_STM32F030_DEMO_BOARD_V1.1-2.jpg)

![STM32F030 DEMO BOARD V1.1 Bottom view](assets/boards/STM32F030F4P6_STM32F030_DEMO_BOARD_V1.1-3.jpg)

# Header 1

The upper main header as seen on the top view. Pins listed in a clock-wise order.

| Pin   | Connected to |
| ----- | ------------ |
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

# Header 2

The lower main header as seen on the top view. Pins listed in a clock-wise order.

| Pin   | Connected to |
| ----- | ------------ |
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

# USB

| Pin   | Connected to |
| ----- | ------------ |
| VCC   | +5V rail     |
| D-    | N.C.         |
| D+    | N.C.         |
| ID    | N.C.         |
| GND   | Ground plane |

# Serial

| Pin   | Connected to |
| ----- | ------------ |
| 3V3   | +3.3V rail   |
| GND   | Ground plane |
| TXD   | PA9          |
| RXD   | PA10         |

# SWD

| Pin   | Connected to |
| ----- | ------------ |
| 3V3   | +3.3V rail   |
| DIO   | PA13         |
| CLK   | PA14         |
| GND   | Ground plane |

# I/O

| Name   | Type         | Use   | Direction | Connected to |
| ------ | ------------ | ----- | --------- | ------------ |
| -      | LED          | Power | -         | +3.3V rail   |
| -      | LED          | User  | Sink      | PA4          |
| -      | Push button  | Reset | Low       | NRST         |
| -      | 2-way jumper | BOOT0 | -         | BOOT0        |

