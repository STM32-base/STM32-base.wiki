![RobotDyn Black Pill](assets/boards/STM32F103C8T6_RobotDyn_Black_Pill-1.jpg)

The **RobotDyn Black Pill** is a variation on the better known [Blue Pill](STM32F103C8T6-Blue-Pill). It also features an `STM32F103C8T6` microcontroller. This board can be bought from Ebay and Aliexpress.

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
        <td>Unknown (designator: S20A)</td>
    </tr>
    <tr>
        <td>Output</td>
        <td>+3.3V @ 180mA</td>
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
        <td>Black</td>
    </tr>
    <tr>
        <td>Size</td>
        <td>53mm x 18mm</td>
    </tr>
    <tr>
        <td>Mounting</td>
        <td>Breadboard</td>
    </tr>
</table>

# Pictures

![RobotDyn Black Pill](assets/boards/STM32F103C8T6_RobotDyn_Black_Pill-1.jpg)

![RobotDyn Black Pill Top view](assets/boards/STM32F103C8T6_RobotDyn_Black_Pill-2.jpg)

![RobotDyn Black Pill Bottom view](assets/boards/STM32F103C8T6_RobotDyn_Black_Pill-3.jpg)

# Header 1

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
| ON     | LED          | Power | -         | +3.3V        |
| L      | LED          | User  | Sink      | PC13         |
| RST    | Push button  | Reset | Low       | NRST         |
| -      | 2-way jumper | Boot  | -         | BOOT0        |
| -      | 2-way jumper | Boot  | -         | BOOT1        |
