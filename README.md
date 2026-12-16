# Ledger Node

A small recorder for a vehicle's CAN bus (the two-wire network the vehicle's computers share), designed so that it **cannot transmit**.

> **Status: design and planning.** This repository describes the design, a bench plan and a proposed first vehicle check. It contains no firmware.

**Project write-up:** [WRITEUP.md](WRITEUP.md) is a paper-style working draft: the design, the evaluation milestones, the proposed vehicle check, and a register of confirmed work, proposed work and unknowns. It is not peer reviewed or submitted anywhere, and it is revised in place as the work changes.

## How the pieces connect

**Bench (planned design).** A second board plays the vehicle. A USB CAN adapter acknowledges each frame and keeps its own record.

<img src="docs/diagrams/overview-bench.svg" alt="Bench overview: sender, short CAN bus, witness adapter and silent logger, logic analyzer, Mac" width="420">

[Detailed bench diagram](docs/diagrams/bench.svg)

**2023 4Runner (proposed).** The diagnostic port sits behind a gateway. Whether broadcast traffic reaches the port is **unknown**.

<img src="docs/diagrams/overview-truck.svg" alt="Truck overview: truck computers, gateway, unknown link, diagnostic port, breakout, transceiver, Ledger Node, laptop" width="420">

[Detailed truck diagram](docs/diagrams/truck-2023-4runner.svg)

In words: diagnostic port pins 6 (CAN-H), 14 (CAN-L) and 5 (signal ground) → breakout → transceiver (end resistor removed, transmit input held high) → Nucleo board in silent mode → USB → laptop. Pin 16 (battery) is never connected.

## Why it cannot transmit

| Lock | How |
|---|---|
| Wiring | The chip's CAN transmit pin is not wired. The transceiver's transmit input is held high (idle) by a 10 kΩ resistor. |
| Controller | Silent mode: the CAN controller only ever outputs idle bits. This also means it never acknowledges frames. |
| Firmware design | The logger firmware is designed with no transmit function. Only a separate bench sender transmits, and it never goes near a vehicle. |

## Documents

- [Plan](docs/plan.md): bench and vehicle milestones, each with a "done when" check
- [Parts details](docs/parts.md): transceiver board details, wiring and diagnostic port breakout options
- [Vehicle notes](docs/vehicle-notes.md): tentative notes on the 2023 4Runner

## Parts, tools and supplies

Nothing on this list has been ordered or tested through this repository.

- **Labels:** "Candidate" means a specific product the plan names, not yet chosen for good. "Planned" means the plan needs the item but no product is chosen.
- **Prices:** USD estimates from a single price check for this project on 2026-12-02, before tax and shipping. That check was not independently verified, and prices and stock change. The logic analyzer price was rechecked on 2026-12-16.

| Status | Item | Qty | Est. price | Where to find | Notes |
|---|---|---|---|---|---|
| Candidate | STM32 NUCLEO-F446RE board | 2 | $37.64 for both (DigiKey, 2026-12-02) | [st.com](https://www.st.com/en/evaluation-tools/nucleo-f446re.html) | One logger, one bench sender. Built-in CAN controller, but no transceiver. Programs and talks to the laptop over USB Mini-B. Check that the pin headers are fitted. |
| Candidate | Waveshare SN65HVD230 CAN board (3.3 V) | 2 | $9.38 for both | [waveshare.com](https://www.waveshare.com/sn65hvd230-can-board.htm), [wiki](https://www.waveshare.com/wiki/SN65HVD230_CAN_Board), [schematic](https://files.waveshare.com/upload/c/c5/SN65HVD230-CAN-Board-Schematic.pdf), [TI datasheet](https://www.ti.com/lit/ds/symlink/sn65hvd230.pdf) | Fixed 120 Ω end resistor (R2): keep it on the bench, remove it for any vehicle connection. See [parts details](docs/parts.md). |
| Candidate | USB CAN adapter (bench witness) | 1 | $15 to $35 | [canable.io](https://canable.io/) | CANable 2.0 ($35) says it works on a Mac but was sold out on 2026-12-02. A $15 Seeed version was in stock but does not promise Mac support. **Unverified:** Mac support; confirm before buying. Must run in **normal** mode on the bench, so it acknowledges frames, with its own termination **off**. Bench only. |
| Candidate | BitMagic Basic 8-channel logic analyzer | 1 | $34.95 (rechecked 2026-12-16) | [1bitsquared.com](https://1bitsquared.com/products/bitmagic-basic) | Shows the logger's transmit input staying high, and the bit timing. Used with the free [PulseView](https://sigrok.org/wiki/PulseView) app. |
| Planned | Breadboard and jumper wires | 1 set | $7.90 (Adafruit, 2026-12-02) | Any electronics store | Nucleo headers to the transceiver's 4-pin header. |
| Planned | USB-C to USB Mini-B cable | 2 | $15.98 for both | Any | The Nucleo boards use the older Mini-B plug. |
| Planned | USB-C to USB-C cable | 1 | $18.99 | Any | For the adapter. Not needed if one is already on hand. |
| Planned | 10 kΩ resistor | 1 | Under $1 | Any | Holds the logger transceiver's transmit input high. |
| Planned, not priced | Twisted pair wire, about 30 cm, plus a ground wire | 1 | Not priced | Any | Bench bus. |
| Planned, not priced | USB hub | Maybe | Not priced | Any | Sender, logger, adapter and analyzer may all need the laptop at once. |
| Planned, not priced | Diagnostic port breakout | 1 | Not priced | Options in [parts details](docs/parts.md) | Vehicle step only, after the bench passes. Not chosen yet. |
| Planned, not priced | Multimeter | 1 | Not priced | Any | Check every breakout pin before use. |
| Unknown | Tool and method for removing R2 from the logger's transceiver board | - | - | - | Needed before any vehicle connection. Not chosen yet. |

**Bench total, priced rows:** about $122 to $161, depending on the adapter and whether the USB-C cable is needed. The breakout, hub, wire and multimeter are extra.

## Rules for any vehicle connection

1. Bench milestones 1 to 5 pass with the same firmware build that will be connected. See the [plan](docs/plan.md).
2. Vehicle parked. Never while driving.
3. Transmit pin not wired, transmit input held high, silent mode on.
4. The transceiver board's 120 Ω end resistor (R2) is removed. The vehicle's bus already has its own.
5. Three wires only: diagnostic port pins 6, 14 and 5. Never pin 16.
6. The node is powered over USB from a laptop, not from the vehicle.
7. Nothing that can transmit, including the bench adapter, shares the wires.

## Related project

[Smart 4Runner](https://github.com/naikv0889/smart-4runner-concept) is a separate, planned project that may later read these logs. Ledger Node stands on its own.

## License

Not chosen yet.
