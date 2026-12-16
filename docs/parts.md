# Parts (planned)

Nothing on this list has been ordered or tested through this repository. Prices and stock change; check before buying.

| Part | Qty | Link | Compatibility notes |
|---|---|---|---|
| STM32 NUCLEO-F446RE | 2 | [st.com](https://www.st.com/en/evaluation-tools/nucleo-f446re.html) | One logger, one bench sender. Built-in CAN controller, but no transceiver. Programs and talks to the laptop over USB Mini-B. Check that the pin headers are fitted. |
| Waveshare SN65HVD230 CAN board | 2 | [product](https://www.waveshare.com/sn65hvd230-can-board.htm), [wiki](https://www.waveshare.com/wiki/SN65HVD230_CAN_Board), [schematic](https://files.waveshare.com/upload/c/c5/SN65HVD230-CAN-Board-Schematic.pdf), [TI datasheet](https://www.ti.com/lit/ds/symlink/sn65hvd230.pdf) | Runs on 3.3 V, like the Nucleo. See the board details below. |
| USB CAN adapter (bench witness) | 1 | [CANable project](https://canable.io/) | Must run in **normal** mode on the bench, so it acknowledges frames, with its own termination **off**. Confirm it works with macOS before buying. canable.io would not load during the 2026-12-16 check. Bench only. |
| Logic analyzer, 8 channels | 1 | Any model supported by [PulseView](https://sigrok.org/wiki/PulseView) | Shows the logger's transmit input staying high, and the bit timing. |
| Diagnostic port breakout | 1 | See the options below | Vehicle step only, after the bench passes. |
| 10 kΩ resistor | 1 | Any | Holds the logger transceiver's transmit input high. |
| Twisted pair wire, about 30 cm | 1 | Any | Bench bus (CAN-H and CAN-L), plus one ground wire. |
| Jumper wires and breadboard | 1 set | Any | Nucleo headers to the transceiver's 4-pin header. |
| USB-C to USB Mini-B cable | 2 | Any | One per Nucleo. |
| USB hub | maybe | Any | Sender, logger, adapter and analyzer may all need the Mac at once. |

## Waveshare board details

Read from the Waveshare schematic on 2026-12-16. That schematic is dated 2011, so check the board you receive.
- **End resistor:** R2 is a fixed 120 Ω resistor across CAN-H and CAN-L, with no jumper. Keep it on both bench boards: two ends make about 60 Ω, like a real bus. **Remove it for any vehicle connection.**
- **Logic header (P1):** pin 1 CAN_TX (the transceiver's D input), pin 2 CAN_RX, pin 3 GND, pin 4 3.3 V. There is no pull-up on D: add the 10 kΩ resistor yourself on the logger.
- **Rs pin:** goes to ground through a 10 kΩ resistor (R1), which puts the chip in slope-control mode. Check the edges on the analyzer at 500 kbit/s.
- **Bus header:** 2 pins, CAN-H and CAN-L only. Signal ground goes to P1 pin 3 or the Nucleo's GND.

## Wiring (to confirm against ST's UM1724 board manual)

| Board | Transceiver P1-1 (D) | P1-2 (R) | P1-3 | P1-4 |
|---|---|---|---|---|
| Logger | 10 kΩ to 3.3 V only, **not** to the Nucleo | PB8 | GND | 3.3 V |
| Bench sender | PB9 | PB8 | GND | 3.3 V |

## Diagnostic port breakout: options

Not chosen yet. Whichever is chosen, check every pin with a multimeter before use.

1. **SparkFun OBD-II to DE9 cable** ([product page](https://www.sparkfun.com/products/10087)) plus a DE9 screw-terminal breakout. The pin map below comes from a summary of the product page and is unverified: OBD 6 → DE9 3 (CAN-H), OBD 14 → DE9 5 (CAN-L), OBD 5 → DE9 1 (signal ground), OBD 16 → DE9 9 (battery +12 V). Two cautions:
   - **DE9 pin 9 carries battery power:** leave its terminal empty and taped.
   - **This pin map is not the common CANopen DE9 layout:** never plug this cable into an adapter's DE9 socket.
2. **OBD-II breakout box with 4 mm banana sockets** (sold by many retailers). Take only pins 6, 14 and 5 with banana leads. Pin 16 stays inside the box. The LED and pin labelling differs by model: check the one you get.
