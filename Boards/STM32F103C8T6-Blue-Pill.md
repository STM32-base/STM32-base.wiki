![Blue Pill Variations](assets/boards/STM32F103C8T6_Blue_Pill-4.jpg)

The **Blue Pill** might be one of the most populair Chines development boards featuring an `STM32F103C8T6` microcontroller. This board is an improved clone of the Maple Mini board. It is also a [version](STM32F051C8T6-Blue-Pill) available with an `STM32F051C8T6` microcontroller. It got its name from a [forum post](http://www.stm32duino.com/viewtopic.php?f=28&t=117&hilit=blue+pill) at the STM32duino forums and is a reference to the movie [The Matrix](https://www.imdb.com/title/tt0133093/). This board can be bought from Ebay and Aliexpress.

_Warning: The +5V pins on this board are directly connected to the +5V pin of the USB connector. There is no protection in place. Do not power this board through USB and an external power supply at the same time._

_Warning: This board may have a wrong value of resistor on the USB D+ pin. Instead of a 1.5kΩ it has either a 10kΩ or 4.7kΩ resistor. This can be solved by replacing the resistor with the right value._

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
        <td><a href="http://www.txsemi.com/Upload/TX6211B_V12-11264794020.pdf">TX6211B (designator: DE=A1D)</a></td>
    </tr>
    <tr>
        <td>Output</td>
        <td>+3.3V @ 300mA</td>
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
        <td>None</td>
    </tr>
    <tr>
        <td>Debug</td>
        <td>SWD (1x4 male dupont (2.54mm))</td>
    </tr>
    <tr>
        <td>USB</td>
        <td>Micro</td>
    </tr>
    <tr>
        <td rowspan="3"><b>I/O</b></td>
        <td>LEDs</td>
        <td>1x Power LED (+3.3V)<br>1x User controllable LED (<code>PC13</code>)</td>
    </tr>
    <tr>
        <td>Buttons, switches and jumpers</td>
        <td>1x Reset button (<code>NRST</code>)<br>2x 2-way jumper (<code>BOOT0</code>, <code>BOOT1</code>)</td>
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
        <td>53mm x 23mm</td>
    </tr>
    <tr>
        <td>Mounting</td>
        <td>Breadboard</td>
    </tr>
</table>

# Pictures

![Blue Pill](assets/boards/STM32F103C8T6_Blue_Pill-1.jpg)

![Blue Pill Top view](assets/boards/STM32F103C8T6_Blue_Pill-2.jpg)

![Blue Pill Bottom view](assets/boards/STM32F103C8T6_Blue_Pill-3.jpg)

# Header 1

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

# Header 2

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
| GND   | Ground plane |
| CLK   | PA14         |
| DIO   | PA13         |
| 3V3   | +3.3V rail   |

# I/O

| Name   | Type         | Use   | Direction | Connected to |
| ------ | ------------ | ----- | --------- | ------------ |
| PWR    | LED          | Power | -         | +3.3V        |
| PC13   | LED          | User  | Sink      | PC13         |
| RESET  | Push button  | Reset | Low       | NRST         |
| -      | 2-way jumper | Boot  | -         | BOOT0        |
| -      | 2-way jumper | Boot  | -         | BOOT1        |
