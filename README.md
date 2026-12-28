# TEAC RC-204 Remote Control Recreation

This is a project aimed at recreating the **TEAC RC-204** wired remote control unit. It was compatible with the **TEAC** **X-2000**, **X-2000R**, **X-2000M** and related models like the **TASCAM 3030**.

## Method of Operation

The RC-204 is completely passive and just contains buttons with a resistor ladder. The resistor ladder creates a voltage divider between a reference voltage and ground. When no button is pressed, the output is open, so the input pin (REMOTE SIG inside [Schematics/TEAC X-2000 Input PCB Schematic.pdf](Schematics/TEAC%20X-2000%20Input%20PCB%20Schematic.pdf)) sits at `V_RO` (~6.3 V). Each button (except **RECORD**) shorts a specific step of the resistor ladder to ground. Inside the tape deck, voltage levels are decoded by **`U61`**, a Sanyo **LB1475M** wired remote controller IC. The LB1475M contains a multi-level comparator with 13 outputs. TEAC's circuit follows **Sample Application Circuit 2** from the LB1475M datasheet, including the same **4.7 kΩ (±2%, 1/4 W)** series resistor between the internal resistor ladder reference and the remote control line. 
   $$V_{\text{IN}} = V_{\text{RO}} \cdot \frac{R_{\text{sum}}}{4.7\text{ k}\Omega + R_{\text{sum}}}$$

The **RECORD** button is not connected to the LB1475M. It replicates the RECORD function on the front of the machine and simply shorts the deck's `REC SW` line to `GND`.

## Connector Pinout

The remote uses a 4-pin connector with the following pinout (see [Diagrams/teac-rc204-connector.svg](Diagrams/teac-rc204-connector.svg)):

![TEAC RC-204 Connector Pinout](Diagrams/teac-rc204-connector.svg)

Looking at connector on the front of the machine. 

| Position (as drawn) | Signal       | Description                                                  |
| ------------------- | ------------ | ------------------------------------------------------------ |
| Top-left            | `Remote sig` | LB1475M voltage-divider input line (~6.3 V open circuit)     |
| Top-right           | `Ground`     | Signal return / common ground                                |
| Bottom-left         | `Record`     | Wired to `REC SW` on Keyboard PCB (momentary short to `GND`) |
| Bottom-right        | `NC`         | Not connected                                                |

## Button Numbering

![TEAC RC-204 Button Layout](Diagrams/teac-rc204-remote.svg)

The button on the top is **RECORD**. The remaining 13 buttons map to the LB1475M resistor ladder (`SW1`–`SW13`).

## RC-204 Design

The resistor ladder below follows **LB1475M Sample Application Circuit 2** (with `R1 = 4.7 kΩ` on the deck side) and the function mapping in [Schematics/RC-204 Schematic.cir](Schematics/RC-204%20Schematic.cir) and [Diagrams/teac-rc204-remote.svg](Diagrams/teac-rc204-remote.svg).

All series resistors are standard E24 values. The LB1475M datasheet specifies ±2% tolerance or better, 1% metal film resistors are recommended. The RECORD button is wired separately. 

| Switch | Function             |       Resistor Value |
| ------ | -------------------- | -------------------: |
| `SW1`  | Stop                 |          0 Ω (short) |
| `SW2`  | Play (`>`)           |        `R2` = 1.5 kΩ |
| `SW3`  | Play Reverse (`<`)   |         `R3` = 430 Ω |
| `SW4`  | Pause                |         `R4` = 510 Ω |
| `SW5`  | Fast Forward (`>>`)  |         `R5` = 620 Ω |
| `SW6`  | Rewind (`<<`)        |         `R6` = 750 Ω |
| `SW7`  | REC Mute             |         `R7` = 910 Ω |
| `SW8`  | Dupli Sync           |        `R8` = 1.1 kΩ |
| `SW9`  | STZ (Search to Zero) |        `R9` = 1.3 kΩ |
| `SW10` | STC (Search to Cue)  |       `R10` = 2.0 kΩ |
| `SW11` | Counter Clear        |       `R11` = 2.4 kΩ |
| `SW12` | Cue                  |       `R12` = 3.6 kΩ |
| `SW13` | Repeat               |       `R13` = 5.6 kΩ |

