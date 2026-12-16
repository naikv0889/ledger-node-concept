# Plan

This is the planned design and its checks. Each milestone has a "done when" check, so progress can be shown with evidence (logs, analyzer captures, numbers) as it is added here.

## Bench

| Milestone | Done when |
|---|---|
| 1. Bring-up | The logger board blinks its LED and sends health records (frames seen, buffer overflows) to the laptop over USB. |
| 2. Controller self-test | The CAN controller starts in loopback mode with nothing wired. A logic analyzer confirms 500 kbit/s bit timing. |
| 3. Two boards talking | The bench sender, the logger and the witness adapter share a short bus. Frames are decoded on the laptop. |
| 4. Listen-only shown | The logic analyzer shows the logger's transmit input staying high (idle) for a whole run. |
| 5. Loss test | Frames sent, frames logged and frames lost are published with the run settings. The sender's running number makes the lost count exact. |
| 6. RTOS | Logger, serial and health tasks run on FreeRTOS. After moving to the RTOS, repeat milestones 4 and 5 before any vehicle check. |

## Vehicle

| Milestone | Done when |
|---|---|
| 7. Port check | Parked, ignition on, listen-only, following [vehicle notes](vehicle-notes.md): the result (frames, silence or errors) is recorded. |
| 8. Decode | Raw frames are turned into named signals such as speed. |

## Bench design notes

- **Witness required.** A CAN frame that no node acknowledges counts as an error and is resent. The silent logger never acknowledges, so a third node is required: the USB adapter in normal mode.
- **Termination.** Each Waveshare transceiver board has a fixed 120 Ω resistor. With two boards they form the two bus ends, about 60 Ω across the pair. The witness adapter's own terminator stays off.
- **Running numbers.** The bench sender puts a 32-bit running number in each test frame, so a gap in the numbers is an exact count of lost frames.
