![Blue Header](assets/boards/STM32F103C8T6_Blue_Header-1.jpg)

This board has no particular name, but because wiki pages need a name, I nicknamed it **Blue Header** due to its large JTAG header at the end of the board. This board features an `STM32F103C8T6` microcontroller. This board can be bought from Ebay and Aliexpress.

_Warning: The +5V pins on this board are directly connected to the +5V pin of the USB connector. There is no protection in place. Do not power this board through USB and an external power supply at the same time._

<table>
    <tr>
        <td rowspan="6"><b>Microcontroller</b></td>
        <td>Part</td>
        <td>STM32F103C8T6</td>
    </tr>
    <tr>
        <td>Package</td>
        <td>LQFP48</td>
    </tr>
    <tr>
        <td>Core</td>
        <td>Cortex-M3</td>
    </tr>
    <tr>
        <td>FLASH</td>
        <td>64KB</td>
    </tr>
    <tr>
        <td>SRAM</td>
        <td>20KB</td>
    </tr>
    <tr>
        <td>Max. Clock Speed</td>
        <td>72MHz</td>
    </tr>
    <tr>
        <td rowspan="2"><b>Crystals</b></td>
        <td>HSE (High Speed External)</td>
        <td>8MHz</td>
    </tr>
    <tr>
        <td>LSE (Low Speed External)</td>
        <td>32.768kHz</td>
    </tr>
    <tr>
        <td rowspan="4"><b>Power</b></td>
        <td>Sources</td>
        <td><code>3V3</code> pin (+3.3V) <br> USB connector (+5V) <br> <code>5V</code> pin (+5V)</td>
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
        <td>2x 1x14 male dupont (2.54mm)<br>1x 1x8 male dupont (2.54mm)</td>
    </tr>
    <tr>
        <td>Specific</td>
        <td>Serial (1x4 male dupont (2.54mm))<br>Power (2x3 male dupont (2.54mm))</td>
    </tr>
    <tr>
        <td>Debug</td>
        <td>SWD (1x4 male dupont (2.54mm))<br>JTAG (20-pin IDC)</td>
    </tr>
    <tr>
        <td>USB</td>
        <td>Mini</td>
    </tr>
    <tr>
        <td rowspan="3"><b>I/O</b></td>
        <td>LEDs</td>
        <td>1x Power LED (+3.3V)<br>1x User controllable LED (<code>PB8</code>)</td>
    </tr>
    <tr>
        <td>Buttons, switches and jumpers</td>
        <td>1x Reset button (<code>NRST</code>)<br>1x 1-way jumper (<code>BOOT0</code>)</td>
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
        <td>60mm x 34mm</td>
    </tr>
    <tr>
        <td>Mounting</td>
        <td>None</td>
    </tr>
</table>

# Pictures

![Blue Header](assets/boards/STM32F103C8T6_Blue_Header-1.jpg)

![Blue Header Top view](assets/boards/STM32F103C8T6_Blue_Header-2.jpg)

![Blue Header Bottom view](assets/boards/STM32F103C8T6_Blue_Header-3.jpg)

# Header 1

The upper main header as seen on the top view. Pins are listed in a clock-wise order.

| Pin   | Connected to |
| ----: | ------------ |
| PA1   | PA1          |
| PA0   | PA0          |
| PC15  | PC15         |
| PC14  | PC14         |
| PC13  | PC13         |
| BAT   | VBAT         |
| PB7   | PB7          |
| PB6   | PB6          |
| PB5   | PB5          |
| PB4   | PB4          |
| PB3   | PB3          |
| PB2   | PB2          |
| PB1   | PB1          |
| PB0   | PB0          |

# Header 2

The middle header as seen on the top view. Pins are listed in a clock-wise order.

| Pin   | Connected to |
| ----: | ------------ |
| PA15  | PA15         |
| PA14  | PA14         |
| PA13  | PA13         |
| PA12  | PA12         |
| PA11  | PA11         |
| PA10  | PA10         |
| PA9   | PA9          |
| PA8   | PA8          |

# Header 3

The lower main header as seen on the top view. Pins are listed in a clock-wise order.

| Pin   | Connected to |
| ----: | ------------ |
| PB15  | PB15         |
| PB14  | PB14         |
| PB13  | PB13         |
| PB12  | PB12         |
| PB11  | PB11         |
| PB10  | PB10         |
| PB9   | PB9          |
| PB8   | PB8          |
| PA7   | PA7          |
| PA6   | PA6          |
| PA5   | PA5          |
| PA4   | PA4          |
| PA3   | PA3          |
| PA2   | PA2          |

# USB

| Pin   | Connected to |
| ----: | ------------ |
| VCC   | +5V rail     |
| D-    | PA11         |
| D+    | PA12         |
| ID    | N.C.         |
| GND   | Ground plane |

# SWD

| Pin   | Connected to |
| ----: | ------------ |
| 3V3   | +3.3V rail   |
| DIO   | PA13         |
| CLK   | PA14         |
| GND   | Ground plane |

# JTAG

| Pin   | Connected to | JTAG  | SWD   |
| ----: | ------------ | ----- | ----- |
| 1     | +3.3V rail   | VCC   | -     |
| 2     | PB4          | TRST  | -     |
| 3     | PA15         | TDI   | -     |
| 4     | PA13         | TMS   | SWDIO |
| 5     | PA14         | TCLK  | SWCLK |
| 6     | N.C.         | RTCK  | -     |
| 7     | PB3          | TDO   | SWO   |
| 8     | NRST         | RESET | -     |
| 9     | N.C.         | N.C.  | -     |
| 10    | +5V rail     | N.C.  | -     |
| 11    | Ground plane | GND   | -     |
| 12    | Ground plane | GND   | -     |
| 13    | Ground plane | GND   | -     |
| 14    | Ground plane | GND   | -     |
| 15    | Ground plane | GND   | -     |
| 16    | Ground plane | GND   | -     |
| 17    | Ground plane | GND   | -     |
| 18    | Ground plane | GND   | -     |
| 19    | Ground plane | GND   | -     |
| 20    | +3.3V rail   | VCC   | -     |

# Serial

| Pin   | Connected to |
| ----: | ------------ |
| +5V   | +5V rail     |
| GND   | Ground plane |
| RXD   | PA10         |
| TXD   | PA9          |

# Power

| Pin   | Connected to |
| ----: | ------------ |
| 5V    | +5V rail     |
| 5V    | +5V rail     |
| GND   | Ground plane |
| GND   | Ground plane |
| 3V3   | +3.3V rail   |
| 3V3   | +3.3V rail   |

# I/O

| Name   | Type         | Use   | Direction | Connected to |
| ------ | ------------ | ----- | --------- | ------------ |
| POW    | LED          | Power | -         | +3.3V rail   |
| LED    | LED          | User  | Sink      | PB8          |
| RST    | Push button  | Reset | Low       | NRST         |
| J6     | 1-way jumper | Boot  | Low       | BOOT0 (via 1kΩ resistor) |
