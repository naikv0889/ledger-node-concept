# Vehicle notes: 2023 Toyota 4Runner (tentative)

Everything here is a **proposal** for a first, parked, listen-only check. No vehicle connection or measurement is documented in this repository. Confirm each point with Toyota's own service information (Toyota TIS) and a multimeter before touching the truck.

| Point | Status | Basis |
|---|---|---|
| The diagnostic port (Toyota calls it DLC3) carries CAN-H on pin 6, CAN-L on pin 14 and signal ground on pin 5. Pin 16 is battery power. | Tentative: per Toyota service information, not independently verified | Toyota service information for this model year. It was read through a third-party copy that is not linked here. The pinout matches the OBD-II standard layout. |
| About 54 to 69 Ω between pins 6 and 14 with ignition off, so the bus is already terminated | Tentative: per Toyota service information, not independently verified | Same Toyota source. This is why the transceiver's 120 Ω resistor must come off. |
| A central gateway sits between the vehicle's networks and the port | Tentative: per Toyota service information, not independently verified | Same Toyota source (parts location and CAN troubleshooting pages). Its position in the diagram is schematic. |
| The port is under the dash, driver side, left of the steering column | Likely | Owner guides, not a Toyota drawing. Look before planning cable routing. |
| Broadcast frames (speed, wheel speeds and so on) are visible at the port without asking | **Unknown** | No public capture from a 2023 truck was found. Many 2018 and newer vehicles filter the port. Requests for data would need transmitting, which this logger never does. |
| Bus speed of 500 kbit/s with 11-bit identifiers | Assumed | Common for Toyota diagnostics. The Toyota pages read did not state it. If the logger sees only errors, the speed is the first thing to question. |

## First check (proposed)

1. Bench milestones 1 to 5 pass with the same firmware build that will be connected. See the [plan](plan.md).
2. Ignition off: measure the resistance across pins 6 and 14 through the breakout. Expect roughly 60 Ω.
3. Connect only pins 6, 14 and 5. The node is powered from the laptop on battery.
4. Ignition on, engine off, truck parked. Record for a few minutes.
5. The result is one of three:
   - frames appear (broadcast traffic reaches the port)
   - nothing appears (likely filtered)
   - errors appear (check the bit rate and wiring)

All three are useful outcomes.
