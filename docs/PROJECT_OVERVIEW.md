# Project overview

**Objective:** selectable outside ground views on the EFB screens of a simulator airliner, with the pilot's main view unchanged.
**First aircraft:** Captain Sim Boeing 777-300ER, MSFS 2020 (tested on 1.40.4.0).
**Intended views:** nose gear, main gear, and a tail-mounted ground view.
**Intended product:** a genuine simulator-rendered picture. That part is unresolved.

## How the project developed
| Stage | Result |
|---|---|
| 1. EFB display | A custom instrument was added to both EFB screens, using a generated add-on package |
| 2. Video to the EFB | Captured MSFS pictures were streamed to it |
| 3. Independent camera | Failed: every camera or window route found follows the pilot's view |
| 4. Synthetic view | An external renderer draws the aircraft and airport from live data. Installed and tested on both EFBs |
| 5. SDK investigation | No supported independent camera found in MSFS 2020 or 2024. Genuine stills were shown on the EFB to prove the display step |
| 6. One-active-camera design | Proposed as a low-cost shape for a future supported feature |

## Current state
Implemented: EFB display, seven synthetic views, telemetry, fail-safe messages, reconnect, performance measurements.
Not implemented: a genuine independent live camera, the three-position one-active-camera system, any other aircraft.

It is not a commercial product.
