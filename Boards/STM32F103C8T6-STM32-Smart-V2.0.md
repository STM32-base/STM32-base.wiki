![STM32 Smart V2.0](assets/boards/STM32F103C8T6_STM32_Smart_V2.0-1.jpg)

The **STM32 Smart V2.0** is a compact Chinese development board featuring an `STM32F103C8T6` microcontroller. This board can be bougth from Ebay and Aliexpress.

_Warning: The +5V pins on this board are directly connected to the +5V pin of the USB connector. There is no protection in place. Do not power this board through USB and an external power supply at the same time._

_Note: The VDDA and VBAT pins are connected together._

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
        <td>2x 1x20 male dupont (2.54mm)</td>
    </tr>
    <tr>
        <td>Specific</td>
        <td>OLED (8x1 female dupont (2.54mm))</td>
    </tr>
    <tr>
        <td>Debug</td>
        <td>JTAG (20-pin IDC)</td>
    </tr>
    <tr>
        <td>USB</td>
        <td>Mini</td>
    </tr>
    <tr>
        <td rowspan="3>"><b>I/O</b></td>
        <td>LEDs</td>
        <td>2x Power LED (+3.3V, <code>VDDA</code> & <code>VBAT</code>)</td>
    </tr>
    <tr>
        <td>Buttons, switches and jumpers</td>
        <td>1x Reset button (<code>NRST</code>)<br>1x User button (<code>PA0</code>)<br>1x 2-way jumper (<code>BOOT0</code>)</td>
    </tr>
    <tr>
        <td>Other devices</td>
        <td><a href="http://ww1.microchip.com/downloads/en/DeviceDoc/doc0180.pdf">Atmel AT24C04 (4K EEPROM)</a></td>
    </tr>
    <tr>
        <td rowspan="3"><b>PCB</b></td>
        <td>Colour</td>
        <td>Black</td>
    </tr>
    <tr>
        <td>Size</td>
        <td>54mm x 42mm</td>
    </tr>
    <tr>
        <td>Mounting</td>
        <td>None</td>
    </tr>
</table>

# Pictures

![STM32 Smart V2.0](assets/boards/STM32F103C8T6_STM32_Smart_V2.0-1.jpg)

![STM32 Smart V2.0 Top view](assets/boards/STM32F103C8T6_STM32_Smart_V2.0-2.jpg)

![STM32 Smart V2.0 Bottom view](assets/boards/STM32F103C8T6_STM32_Smart_V2.0-3.jpg)

# Header 1

| Pin   | Connected to |
| ----: | ------------ |
| GND   | Ground plane |
| BT0   | BOOT0        |
| 3V3   | +3.3V rail   |
| PB9   | PB9          |
| PB8   | PB8          |
| PB7   | PB7          |
| PB6   | PB6          |
| PB5   | PB5          |
| PB4   | PB4          |
| PB3   | PB3          |
| PA15  | PA15         |
| PA12  | PA12         |
| PA11  | PA11         |
| PA10  | PA10         |
| PA9   | PA9          |
| PA8   | PA8          |
| PB15  | PB15         |
| PB14  | PB14         |
| PB13  | PB13         |
| PB12  | PB12         |

# Header 2

| Pin   | Connected to |
| ----: | ------------ |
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
| VDDA  | VDDA         |
| PC15  | PC15         |
| PC14  | PC14         |
| PC13  | PC13         |
| VBAT  | VBAT         |
| GND   | Ground plane |
| 3V3   | +3.3V rail   |

# USB

| Pin   | Connected to |
| ----: | ------------ |
| VCC   | +5V rail     |
| D-    | PA11         |
| D+    | PA12         |
| ID    | N.C.         |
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
| 10    | N.C.         | N.C.  | -     |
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

# OLED

| Pin   | Connected to |
| ----: | ------------ |
| NC    | N.C.         |
| A0    | PB1          |
| RST   | NRST         |
| CS    | PB12         |
| SC    | PB13         |
| -     | PB14         |
| -     | PB15         |
| GND   | Ground plane |
| 3V3   | +3.3V rail   |

# Power

| Pin   | Connected to |
| ----: | ------------ |
| GND   | Ground plane |
| GND   | Ground plane |
| 3V3   | +3.3V rail   |
| 3V3   | +3.3V rail   |
| 5V    | +5V rail     |
| 5V    | +5V rail     |

# I/O

| Name   | Type         | Use   | Direction | Connected to |
| ------ | ------------ | ----- | --------- | ------------ |
| D1     | LED          | Power | -         | +5V          |
| D2     | LED          | Power | -         | VBAT & VDDA  |
| S1     | Push button  | Reset | Low       | NRST         |
| S2     | Push button  | User  | Low       | PA0          |
| -      | 2-way-jumper | Boot  | -         | BOOT0        |

# IC - Atmel AT24C04 (4K EEPROM)

| Pin   | Connected to |
| ----: | ------------ |
| A0    | Ground plane |
| A1    | Ground plane |
| A2    | Ground plane |
| GND   | Ground plane |
| SDA   | PB7          |
| SCL   | PB6          |
| WP    | Ground plane |
| VCC   | +3.3V rail   |
