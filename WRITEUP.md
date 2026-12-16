# Ledger Node: Design of a Listen-Only CAN Bus Logger with Layered Transmit Locks

**Maintainer:** [naikv0889](https://github.com/naikv0889) (repository owner)<br>
**Document version:** 0.1 (working draft), last revised 2026-12-16<br>
**Keywords:** CAN bus, listen-only logging, embedded systems, STM32, bench testing, vehicle diagnostics

> **Status of this document.** This is a living design document kept in this repository and revised in place. It is not peer reviewed and has not been submitted to arXiv or any other venue. This repository contains design documents and diagrams only, **no firmware**, and documents **no bench or vehicle results**. Revisions are listed in [Appendix C](#appendix-c-revision-history).

## Abstract

This document describes the design of Ledger Node, a small recorder for a vehicle's CAN bus that is intended to be incapable of transmitting. Listen-only behavior is enforced by three independent locks: the microcontroller's CAN transmit pin is left unwired, the transceiver's transmit input is held at the idle level by a resistor, and the CAN controller runs in silent mode. A fourth rule, a firmware design with no transmit function, adds to these. We describe a two-board bench topology in which a separate sender numbers every frame, so that lost frames can be counted exactly. We also describe a proposed single, parked, listen-only check on a 2023 Toyota 4Runner, to find out whether its diagnostic port exposes broadcast traffic. We define the evaluation milestones and their acceptance criteria. No results are reported in this revision.

## 1. Introduction

### 1.1 Motivation

A device attached to a vehicle's network should not be able to disturb it. If listen-only operation depends on a software setting alone, a configuration error or a software defect could put bits on the bus. Ledger Node instead makes listen-only a property of the wiring and the controller mode, with software as one further layer. A logger is also only useful if its losses are known. The bench design therefore makes frame loss exactly measurable instead of estimated.

The project is also a deliberate exercise in embedded fundamentals: a bare-metal device driver, interrupt handling, a fixed-size buffer, a real-time operating system and a measured bench test. It is the first building block of a larger planned project, Smart 4Runner [9], but it stands on its own.

### 1.2 Scope

This repository is limited to description and diagrams. It does not contain firmware and makes no claim about whether firmware or bench results exist elsewhere. All vehicle facts are tentative (Section 5.2).

### 1.3 Contributions of this document

1. A layered transmit-lock design, in which any one lock is sufficient to keep the node off the bus (Section 3.2).
2. A bench topology with an acknowledging witness and numbered frames for exact loss measurement (Section 3.4).
3. An evaluation plan with eight milestones and acceptance criteria (Section 4).
4. A proposed, minimal vehicle check with three interpretable outcomes (Section 5).

## 2. Background

**CAN frames and acknowledgement.** A CAN bus is a two-wire differential network shared by a vehicle's computers. Each data frame carries an identifier and up to 8 bytes of data. A transmitted frame must be acknowledged by at least one other node. A frame that no node acknowledges is treated as an error and is retransmitted [1].

**Silent mode.** The STM32F446's CAN controller (bxCAN) provides a silent mode. In this mode the controller receives frames but drives only recessive (idle) bits onto the bus, so it neither transmits nor acknowledges [2].

**Transceiver.** A CAN transceiver converts between the bus's differential voltages and the controller's logic levels. The SN65HVD230 is a 3.3 V transceiver whose driver input (D) sets the bus state when the device transmits [5]. Holding D at the idle level keeps the driver from asserting a dominant bit.

**Diagnostic port access.** On many recent vehicles a gateway sits between the internal networks and the diagnostic port and may filter broadcast traffic. Whether this applies to the 2023 4Runner is unknown (Section 5.2).

## 3. Design

### 3.1 Overview

Figures 1 and 2 show the planned bench and the proposed vehicle setups.

<img src="docs/diagrams/overview-bench.svg" alt="Bench overview: sender, short CAN bus, witness adapter and silent logger, logic analyzer, Mac" width="420">

***Figure 1.** Planned bench setup ([detailed version](docs/diagrams/bench.svg)). A second board plays the vehicle, and a USB CAN adapter acknowledges each frame and keeps an independent record.*

<img src="docs/diagrams/overview-truck.svg" alt="Truck overview: truck computers, gateway, unknown link, diagnostic port, breakout, transceiver, Ledger Node, laptop" width="420">

***Figure 2.** Proposed vehicle connection ([detailed version](docs/diagrams/truck-2023-4runner.svg)). Whether broadcast traffic passes the gateway to the port is unknown.*

### 3.2 Transmit locks

***Table 1.** Transmit locks. Each lock alone is intended to keep the node off the bus.*

| Layer | Mechanism | What it prevents |
|---|---|---|
| Wiring | The microcontroller's CAN transmit pin is not connected | A firmware fault cannot reach the transceiver |
| Wiring | The transceiver's D input is tied to 3.3 V through a 10 kΩ resistor | The transceiver's driver stays at the idle level |
| Controller | bxCAN silent mode [2] | The controller outputs only idle bits and never acknowledges |
| Firmware design | No transmit function in the logger firmware | A design rule; only a separate bench sender transmits, and it never connects to a vehicle |

### 3.3 Data path

The logger runs on an STM32 NUCLEO-F446RE board [4]. In the design, a received frame passes through the transceiver and the CAN controller. A short interrupt routine then copies the frame into a fixed-size ring buffer and returns, because the controller holds only a few frames. A logger task time-stamps and packs records from the buffer, and a serial task sends them over USB to a laptop, which stores the log file. A health task reports frames seen and buffer overflows. The logger, serial and health tasks run under FreeRTOS from milestone 6 onward. If the buffer ever fills, a counter records how many frames were dropped.

### 3.4 Bench topology and termination

The bench bus is a short twisted pair connecting the bench sender, the logger and a USB CAN witness adapter. Because the logger is silent, it never acknowledges. The witness therefore runs in normal mode, so that every frame is acknowledged and none is retransmitted as an error [1]. Each Waveshare transceiver board carries a fixed 120 Ω resistor, R2 [6], so the two boards form the two bus ends. The witness adapter's own terminator stays off. The resistance across the pair is then

$$R_{\text{bus}} = \frac{120 \times 120}{120 + 120}\ \Omega = 60\ \Omega,$$

which matches the termination of a normal two-ended bus.

### 3.5 Loss measurement

The bench sender writes a 32-bit running number $s$ into every test frame. If the logger records numbers $s_1 \lt s_2 \lt \dots \lt s_n$ in one run, the number of lost frames between the first and last logged frames is

$$L = \sum_{i=1}^{n-1} \left( s_{i+1} - s_i - 1 \right) = (s_n - s_1 + 1) - n.$$

Milestone 5 reports frames sent, frames logged and $L$, together with the run settings. Loss at the USB serial link is also captured by this measure, because it counts only frames that reach the laptop.

## 4. Evaluation plan

No milestone has been reported as passed in this repository. Table 2 lists the planned milestones. Each moves from Proposed to Confirmed only with linked evidence (Appendix B).

***Table 2.** Milestones and acceptance criteria (from the [plan](docs/plan.md)).*

| # | Milestone | Acceptance criterion | Status |
|---|---|---|---|
| 1 | Bring-up | The logger board blinks its LED and sends health records to the laptop | Proposed |
| 2 | Controller self-test | The controller starts in loopback with nothing wired, and a logic analyzer confirms 500 kbit/s bit timing | Proposed |
| 3 | Two boards talking | Sender, logger and witness share a bus, and frames are decoded on the laptop | Proposed |
| 4 | Listen-only shown | A logic analyzer, read with PulseView [7], shows the logger's transceiver D input staying high for a whole run | Proposed |
| 5 | Loss test | Frames sent, logged and lost ($L$, Section 3.5) are published with the run settings | Proposed |
| 6 | RTOS | Tasks run on FreeRTOS, and milestones 4 and 5 are repeated afterwards | Proposed |
| 7 | Port check | The parked vehicle check of Section 5 records frames, silence or errors | Proposed |
| 8 | Decode | Raw frames are mapped to named signals such as speed | Proposed |

## 5. Proposed vehicle check

### 5.1 Procedure

The check is attempted only after milestones 1 to 5 pass with the same firmware build that will be connected.

1. Remove R2 from the logger's transceiver board, because the vehicle bus is already terminated.
2. With the ignition off, measure across pins 6 and 14 through the breakout. Expect roughly 60 Ω.
3. Connect only pins 6 (CAN-H), 14 (CAN-L) and 5 (signal ground). Pin 16 (battery) is never connected. The node is powered over USB from a laptop.
4. Ignition on, engine off, vehicle parked: record for a few minutes.

There are three possible outcomes. **Frames** means broadcast traffic reaches the port. **Silence** means it is likely filtered. **Errors** means the bit rate or the wiring needs checking. Each outcome answers the main open question.

### 5.2 Vehicle facts and their status

***Table 3.** Vehicle facts used by the procedure (from the [vehicle notes](docs/vehicle-notes.md)).*

| Fact | Status | Basis |
|---|---|---|
| CAN-H on pin 6, CAN-L on pin 14, signal ground on pin 5, battery on pin 16 | Tentative | Toyota service information [8], not independently verified |
| About 54 to 69 Ω across pins 6 and 14 with the ignition off | Tentative | Same source [8] |
| A central gateway sits between the vehicle networks and the port | Tentative | Same source [8] |
| Broadcast frames are visible at the port without requests | Unknown | No public capture from this model year was found |
| 500 kbit/s with 11-bit identifiers | Assumed | Not stated in the Toyota pages read |

## 6. Current status

***Table 4.** Status register. Confirmed: exists, with the evidence named. Proposed: part of the plan, not done. Unknown: not yet answerable; the row names what would answer it.*

| Status | Item | Evidence or next step |
|---|---|---|
| Confirmed | Design, transmit-lock scheme and wiring plan are documented | [README](README.md), [parts details](docs/parts.md) |
| Confirmed | Bench and vehicle diagrams | [docs/diagrams](docs/diagrams) |
| Confirmed | Milestone plan with acceptance criteria | [Plan](docs/plan.md) |
| Proposed | Milestones 1 to 8 | Table 2 |
| Unknown | Whether broadcast frames reach the diagnostic port | Milestone 7 |
| Unknown | The bus speed on this vehicle | Milestone 7. If the logger sees only errors, question the speed first. |
| Unknown | Whether the USB serial link keeps up with a busy bus | Milestone 5 measures it |
| Unknown | Which Nucleo header pins carry the CAN signals in the wiring table | ST's board manual [3] |
| Unknown | The pin map of the SparkFun diagnostic cable option | A multimeter check before use |
| Unknown | Whether the chosen USB CAN adapter works on a Mac | Confirm before buying |

## 7. Limitations and threats to validity

- **No results.** Every statement about behavior describes intent, not measurement.
- **Secondary vehicle source.** The vehicle facts come from Toyota service information read through a third-party copy that is not linked [8].
- **Silent-mode interaction.** A silent node cannot reveal bus problems that only an acknowledging node would notice. The witness covers this on the bench, but the vehicle check has no witness.
- **Price data.** The parts prices in the README come from one unverified price check on 2026-12-02, with one row rechecked on 2026-12-16.
- **Single vehicle.** The vehicle check targets one vehicle and one model year.

## 8. Safety and privacy

- Vehicle connection only when parked, never while driving.
- Three wires only: pins 6, 14 and 5. Pin 16 is never connected, and nothing that can transmit, including the bench witness, shares the vehicle wires.
- No VIN, plates, home location or keys in any file or capture published here.

## 9. Summary

Ledger Node is a listen-only CAN logger design in which transmission is blocked in wiring and in the controller, with a firmware design rule on top. Its bench plan makes frame loss exactly measurable, and its single proposed vehicle check answers whether the 2023 4Runner's diagnostic port exposes broadcast traffic. This document will be revised as milestones produce evidence.

## References

1. Robert Bosch GmbH. *CAN Specification, Version 2.0*. 1991.
2. STMicroelectronics. *RM0390: STM32F446xx advanced Arm-based 32-bit MCUs, reference manual*. https://www.st.com/resource/en/reference_manual/rm0390-stm32f446xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
3. STMicroelectronics. *UM1724: STM32 Nucleo-64 boards (MB1136), user manual*. https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf
4. STMicroelectronics. *NUCLEO-F446RE* product page. https://www.st.com/en/evaluation-tools/nucleo-f446re.html
5. Texas Instruments. *SN65HVD230 3.3-V CAN transceiver* datasheet. https://www.ti.com/lit/ds/symlink/sn65hvd230.pdf
6. Waveshare. *SN65HVD230 CAN Board* product page and schematic. https://www.waveshare.com/sn65hvd230-can-board.htm and https://files.waveshare.com/upload/c/c5/SN65HVD230-CAN-Board-Schematic.pdf
7. sigrok project. *PulseView*. https://sigrok.org/wiki/PulseView
8. Toyota. Service information for the 2023 4Runner. Read through a third-party copy that is not linked here.
9. naikv0889. *Smart 4Runner* (concept repository). GitHub, 2026. https://github.com/naikv0889/smart-4runner-concept

## Appendix A. Parts, tools and supplies

The maintained list is in the [README](README.md#parts-tools-and-supplies), with Candidate, Planned and Unknown labels, dated USD estimates and links. Wiring-level details are in [docs/parts.md](docs/parts.md). The list is kept there, not here, so that it has a single source of truth. Nothing on it has been ordered or tested through this repository.

## Appendix B. Maintaining this document

- A milestone moves from Proposed to Confirmed only with linked evidence: an analyzer capture, a log, a photo or a measurement. Results are added as a dated subsection under Section 4 or 5.
- Vehicle facts stay "tentative" until checked on the vehicle or against an official source.
- This repository stays description and diagrams only until code is ready to publish.
- Each revision increments the document version and adds a line to Appendix C.

## Appendix C. Revision history

- 0.1 (2026-12-16): first version. Design and planning only; no milestones reported.
