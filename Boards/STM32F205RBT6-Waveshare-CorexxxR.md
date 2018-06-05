![STM32F205RBT6 Waveshare CorexxxR](assets/boards/STM32F205RBT6_Waveshare_CorexxxR-1.jpg)

The **Waveshare CorexxxR** board is a development board made by [Waveshare](https://www.waveshare.com/). This board features an `STM32F205RBT6`.

<table>
    <tr>
        <td rowspan="6"><b>Microcontroller</b></td>
        <td>Part</td>
        <td>STM32F205RBT6</td>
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
        <td>128KB</td>
    </tr>
    <tr>
        <td>SRAM</td>
        <td>64KB</td>
    </tr>
    <tr>
        <td>Max. Clock Speed</td>
        <td>120MHz</td>
    </tr>
    <tr>
        <td rowspan="2"><b>Crystals</b></td>
        <td>HSE (High Speed External)</td>
        <td>25MHz</td>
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
        <td>2x 2x33 male dupont (2.54mm)</td>
    </tr>
    <tr>
        <td>Specific</td>
        <td>None</td>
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
        <td>2x Power LED (+5V, +3.3V)</td>
    </tr>
    <tr>
        <td>Buttons, switches and jumpers</td>
        <td>1x Reset button (<code>NRST</code>)<br>1x 2-way slide switch (<code>BOOT0</code>)<br>1x 1-way jumper for VBAT<br> 3x 1-way jumper for USB OTG</td>
    </tr>
    <tr>
        <td>Other devices</td>
        <td>None</td>
    </tr>
    <tr>
        <td rowspan="3"><b>PCB</b></td>
        <td>Colour</td>
        <td>Green</td>
    </tr>
    <tr>
        <td>Size</td>
        <td>64mm x 48mm</td>
    </tr>
    <tr>
        <td>Mounting</td>
        <td>None</td>
    </tr>
</table>

| VBUS LED | LED        | Power | -         | +5V rail     |
| PWR LED | LED         | Power | -         | +3.3V rail   |
| RESET  | Push button  | Reset | Low       | NRST         |
| BOOT CONFIG | 2-way slide switch | Boot | -     | BOOT0        |
| -      | 3-way slide switch | Power | -   | Selects which power source to use (USB, 5VIN or +3.3V directly) |
| VBAT 3.3 | 1-way jumper | Power | - | Jumper to connect VBAT to the +3.3V rail |
| OTG JMP | 1-way jumper | USB | - | Connects PC1 to PWR OUT |
| OTG JMP | 1-way jumper | USB | - | Connects PC2 to FLG |
| OTG JMP | 1-way jumper | USB | - | Connects PA9 to VBUS |

# Pictures

![STM32F205RBT6 Waveshare CorexxxR](assets/boards/STM32F205RBT6_Waveshare_CorexxxR-1.jpg)

![STM32F205RBT6 Waveshare CorexxxR Top view](assets/boards/STM32F205RBT6_Waveshare_CorexxxR-2.jpg)

![STM32F205RBT6 Waveshare CorexxxR Bottom view](assets/boards/STM32F205RBT6_Waveshare_CorexxxR-3.jpg)

# Header 1

The upper main header as seen on the top view. Pins listed in a clock-wise order, alternating the outer pin with the inner pin.

| Pin   | Connected to |
| ----: | ------------ |
| GND   | Ground plane |
| 3.3V  | +3.3V rail   |
| PB8   | PB8          |
| PB9   | PB9          |
| PB7   | PB7          |
| BOOT0 | BOOT0        |
| BP5   | BP5          |
| PB6   | PB6          |
| PB3   | PB3          |
| PB4   | PB4          |
| PC12  | PC12         |
| PB2   | PB2          |
| PC10  | PC10         |
| PC11  | PC11         |
| PA14  | PA14         |
| PA15  | PA15         |
| PA12  | PA12         |
| PA13  | PA13         |
| PA10  | PA10         |
| PA11  | PA11         |
| PA8   | PA8          |
| PA9   | PA9          |
| PC8   | PC8          |
| PC9   | PC9          |
| PC6   | PC6          |
| PC7   | PC7          |
| PB14  | PB14         |
| PB15  | PB15         |
| PB12  | PB12         |
| PB13  | PB13         |
| GND   | Ground plane |
| 5V OUT| +5V out      |

# Header 2

The right main header as seen on the top view. Pins listed in a clock-wise order, alternating the outer pin with the inner pin.

| Pin   | Connected to |
| ----: | ------------ |
| 5VIN  | +5V in       |
| GND   | Ground plane |
| PB10  | PB10         |
| PB11  | PB11         |
| PB1   | PB1          |
| PB2   | PB2          |
| PC5   | PC5          |
| PB0   | PB0          |
| PA7   | PA7          |
| PC4   | PC4          |
| PA5   | PA5          |
| PA6   | PA6          |
| 3.3V  | +3.3V rail   |
| GND   | Ground plane |
| PA3   | PA3          |
| PA4   | PA4          |
| PA1   | PA1          |
| PA2   | PA2          |
| PC3   | PC3          |
| PA0   | PA0          |
| PC1   | PC1          |
| PC2   | PC2          |
| RST   | NRST         |
| PC0   | PC0          |
| OSCIN | OSC_IN       |
| OSCOUT| OSC_OUT      |
| PC14  | PC14         |
| PC15  | PC15         |
| VBAT  | VBAT         |
| PC13  | PC13         |
| 3.3V  | +3.3V rail   |
| GND   | Ground plane |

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

# I/O

| Name   | Type         | Use   | Direction | Connected to |
| ------ | ------------ | ----- | --------- | ------------ |
| VBUS LED | LED        | Power | -         | +5V rail     |
| PWR LED | LED         | Power | -         | +3.3V rail   |
| RESET  | Push button  | Reset | Low       | NRST         |
| BOOT CONFIG | 2-way slide switch | Boot | -     | BOOT0        |
| -      | 3-way slide switch | Power | -   | Selects which power source to use (USB, 5VIN or +3.3V directly) |
| VBAT 3.3 | 1-way jumper | Power | - | Jumper to connect VBAT to the +3.3V rail |
| OTG JMP | 1-way jumper | USB | - | Connects PC1 to PWR OUT |
| OTG JMP | 1-way jumper | USB | - | Connects PC2 to FLG |
| OTG JMP | 1-way jumper | USB | - | Connects PA9 to VBUS |
