![Euse Board](assets/boards/STM32F103RCT6_Euse_Board-1.jpg)

The **Euse Board** is a Chinese development board featuring an `STM32F103RCT6` microcontroller. It can be bought from Ebay and Aliexpress.

_Warning: The +5V pins on this board are directly connected to the +5V pin of the USB connector. There is no protection in place. Do not power this board through USB and an external power supply at the same time._

<table>
    <tr>
        <td rowspan="6"><b>Microcontroller</b></td>
        <td>Part</td>
        <td>STM32F103RCT6</td>
    </tr>
    <tr>
        <td>Package</td>
        <td>LQFP64</td>
    </tr>
    <tr>
        <td>Core</td>
        <td>Cortex-M3</td>
    </tr>
    <tr>
        <td>FLASH</td>
        <td>256KB</td>
    </tr>
    <tr>
        <td>SRAM</td>
        <td>48KB</td>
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
        <td><a href="http://www.e-ele.net/DataSheet/HT75XX-1.pdf">HT7533-1</a></td>
    </tr>
    <tr>
        <td>Output</td>
        <td>+3.3V @ 100mA</td>
    </tr>
    <tr>
        <td>Battery holder</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td rowspan="4"><b>Connectivity</b></td>
        <td>Headers</td>
        <td>2x 2x14 male dupont (2.54mm)</td>
    </tr>
    <tr>
        <td>Specific</td>
        <td>Serial (Unpopulated)</td>
    </tr>
    <tr>
        <td>Debug</td>
        <td>SWD (1x4 female dupont (2.54))<br>JTAG (20-pin IDC))</td>
    </tr>
    <tr>
        <td>USB</td>
        <td>Mini</td>
    </tr>
    <tr>
        <td rowspan="3>"><b>I/O</b></td>
        <td>LEDs</td>
        <td>1x Power LED (+5V)<br>1x User LED (<code>PB10</code>)</td>
    </tr>
    <tr>
        <td>Buttons, switches and jumpers</td>
        <td>1x Reset button (<code>NRST</code>)<br>1x DIP-Switch (<code>BOOT0</code>, <code>BOOT1</code>)<br>1x 2-way jumper (<code>VBAT</code> +3.3V or battery)<br>7x 1-way enable jumper (User led, USB D-, USB D+, OSC_32_IN, OSC_32_OUT, OSC_IN, OSC_OUT)</td>
    </tr>
    <tr>
        <td>Other devices</td>
        <td>None</td>
    </tr>
    <tr>
        <td rowspan="3"><b>PCB</b></td>
        <td>Colour</td>
        <td>Black</td>
    </tr>
    <tr>
        <td>Size</td>
        <td>68mm x 54mm</td>
    </tr>
    <tr>
        <td>Mounting</td>
        <td>4x mounting hole (M2)</td>
    </tr>
</table>

# Pictures

![Euse Board](assets/boards/STM32F103RCT6_Euse_Board-1.jpg)

![Euse Board Top view](assets/boards/STM32F103RCT6_Euse_Board-2.jpg)

![Euse Board Bottom view](assets/boards/STM32F103RCT6_Euse_Board-3.jpg)

# Header 1

The right main header as seen on the top view. Pins listed in a clock-wise order, alternating the outer pin with the inner pin.

| Pin   | Connected to |
| ----: | ------------ |
| PA6   | PA6          |
| PA7   | PA7          |
| PA5   | PA5          |
| PA4   | PA4          |
| PC14  | PC14         |
| PC15  | PC15         |
| PA15  | PA15         |
| PD2   | PD2          |
| PB7   | PB7          |
| PB6   | PB6          |
| PB3   | PB3          |
| PB4   | PB4          |
| PA0   | PA0          |
| PA1   | PA1          |
| PA2   | PA2          |
| PA3   | PA3          |
| PA13  | PA13         |
| PA14  | PA14         |
| PB0   | PB0          |
| PB5   | PB5          |
| PA11  | PA11         |
| PA12  | PA12         |
| PA9   | PA9          |
| PA10  | PA10         |
| PB1   | PB1          |
| PC13  | PC13         |
| 5V    | +5V rail     |
| GND   | Ground plane |

# Header 2

The left main header as seen on the top view. Pins listed in a clock-wise order, alternating the outer pin with the inner pin.

| Pin   | Connected to |
| ----: | ------------ |
| GND   | Ground plane |
| 3V3   | +3.3V rail   |
| NC    | N.C.         |
| PD1   | PD1          |
| PD0   | PD0          |
| PB2   | PB2          |
| PA8   | PA8          |
| PC12  | PC12         |
| PC11  | PC11         |
| PC10  | PC10         |
| PC9   | PC9          |
| PC8   | PC8          |
| PC7   | PC7          |
| PC6   | PC6          |
| PC5   | PC5          |
| PC4   | PC4          |
| PC3   | PC3          |
| PC2   | PC2          |
| PC1   | PC1          |
| PC0   | PC0          |
| PB15  | PB15         |
| PB14  | PB14         |
| PB13  | PB13         |
| PB12  | PB12         |
| PB11  | PB11         |
| PB10  | PB10         |
| PB9   | PB9          |
| PB8   | PB8          |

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

# SWD

| Pin   | Connected to |
| ----: | ------------ |
| 3V3   | +3.3V rail   |
| SWDIO | PA13         |
| SWCLK | PA14         |
| GND   | Ground plane |

# Serial

| Pin   | Connected to |
| ----: | ------------ |
| 3V3   | +3.3V rail   |
| TX    | PA9          |
| RX    | PA10         |
| GND   | Ground plane |

# I/O

| Name   | Type         | Use   | Direction | Connected to |
| ------ | ------------ | ----- | --------- | ------------ |
| PD1    | LED          | Power | -         | +3.3V rail   |
| LD1    | LED          | User  | Sink      | PB10         |
| RESET  | Push button  | Reset | Low       | NRST         |
| BOOT0  | DIP-Switch   | Boot  | -         | BOOT0        |
| BOOT1  | DIP-Switch   | Boot  | -         | BOOT1        |
| J7     | 2-way jumper | Power | -         | Selects power on VBAT to +3.3V or battery |
| LS1    | 1-way jumper | -     | -         | Enables the user (LD1) LED |
| US2    | 1-way jumper | -     | -         | Enables USB D- pin |
| US1    | 1-way jumper | -     | -         | Enables USB D+ pin |
| MS1    | 1-way jumper | -     | -         | Enables OSC_32_IN |
| MS2    | 1-way jumper | -     | -         | Enables OSC_32_OUT |
| MS3    | 1-way jumper | -     | -         | Enables OSC_IN |
| MS4    | 1-way jumper | -     | -         | Enables OSC_OUT |

