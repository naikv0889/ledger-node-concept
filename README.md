# Ledger Node

A small recorder for a vehicle's CAN bus (the two-wire network the vehicle's computers share), designed so that it **cannot transmit**.

> **Status: design and planning.** This repository describes the design, a bench plan and a proposed first vehicle check. It contains no firmware.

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
- [Parts](docs/parts.md): planned parts, links and compatibility notes
- [Vehicle notes](docs/vehicle-notes.md): tentative notes on the 2023 4Runner

## Rules for any vehicle connection

1. Bench milestones 1 to 5 pass with the same firmware build that will be connected. See the [plan](docs/plan.md).
2. Vehicle parked. Never while driving.
3. Transmit pin not wired, transmit input held high, silent mode on.
4. The transceiver board's 120 Ω end resistor (R2) is removed. The vehicle's bus already has its own.
5. Three wires only: diagnostic port pins 6, 14 and 5. Never pin 16.
6. The node is powered over USB from a laptop, not from the vehicle.
7. Nothing that can transmit, including the bench adapter, shares the wires.

## Related project

Smart 4Runner is a separate, planned project that may later read these logs. Ledger Node stands on its own.

## License

Not chosen yet.
