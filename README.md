![GroundView banner: cockpit EFB showing the synthetic nose-gear view](screenshots/banner.jpg)

# GroundView: Cockpit-Integrated Ground Visibility Systems for Microsoft Flight Simulator

An experimental engineering project investigating aircraft-integrated ground camera displays, real-time simulator telemetry, cockpit EFB integration and performance-conscious external-view architectures.

> **Status: research prototype.** The working view is a **synthetic 3D drawing**, not a live simulator camera, and is labelled that way on screen. This investigation found no documented, supported interface for showing an independent simulator camera on a cockpit display. For simulation only; never for real-world flight decisions.

> **This is the public portfolio of the project:** reports, diagrams, screenshots and measurements. The source code is private.

## Why
On large aircraft, the flight deck has limited direct visibility of the landing gear during ground manoeuvring. Some airliners, such as the A350 and A380, offer external camera views to help while taxiing. GroundView asks whether a simulator aircraft can have the same: a selectable outside view on the cockpit's electronic flight bag (EFB) while the pilot's own view stays unchanged.

The test aircraft is the Captain Sim Boeing 777-300ER in Microsoft Flight Simulator (MSFS) 2020.

## What works today

| Captain's EFB, taxiing | First Officer's EFB |
|---|---|
| ![Captain's EFB with the synthetic nose view during a taxi turn](screenshots/cockpit/captain-efb-taxi.jpg) | ![First Officer's EFB with the synthetic right gear view](screenshots/cockpit/first-officer-efb.jpg) |

| Feature | Status |
|---|---|
| Display on both cockpit EFBs, with clickable view and brightness buttons | Working, tested in the simulator |
| Seven synthetic views: nose, left and right gear, left and right wing, rear, belly | Working |
| Gear, nose-wheel steering, wheels, flaps and slats follow the aircraft | Working |
| Reason shown instead of a picture when data is missing, old or not applicable | Working, 5 of 5 cases |
| Automatic reconnect after the server or simulator restarts | Working |
| **Genuine independent simulator camera on the EFB** | **No documented, supported interface found** |
| One active camera shared by three positions | [Design proposal](docs/CAMERA_API_LIMITATIONS.md#proposed-design-one-active-camera), not built |

## Architecture
![System architecture](diagrams/system-architecture.svg)

Aircraft state is read through SimConnect, drawn by a separate Direct3D 11 process, and sent to an HTML/JS cockpit instrument over a local WebSocket. Nothing is loaded into the simulator process. Details: [System architecture](docs/SYSTEM_ARCHITECTURE.md).

## The main finding
Four things are easy to confuse:

1. **Telemetry:** numbers describing the aircraft, such as position and steering angle.
2. **Synthetic view:** a new drawing made from those numbers. *This is what GroundView shows.*
3. **Independent simulator camera:** the simulator renders its real scene a second time from another position. *This is the goal, and it is unresolved.*
4. **A picture on the EFB:** only the last step. Any picture can be shown there, whatever its source.

![Synthetic and genuine views compared](diagrams/synthetic-vs-genuine.svg)

Evidence and sources: [Camera API limitations](docs/CAMERA_API_LIMITATIONS.md) and [Technical investigation](docs/TECHNICAL_INVESTIGATION.md).

## Performance
![Simulator frame rate with each approach on and off](screenshots/performance/simulator-fps.svg)

- Synthetic view on both EFBs: **about 1 simulator FPS**, close to run-to-run variation.
- EFB picture rate: **6-11 per second on each display**; median delay 105-140 ms from drawing to display.
- A second MSFS render window, on this PC and in this test: from 16-17 FPS down to **9.7**.

Measured on one PC at one airport in clear daylight, with short samples. Other systems will differ. Conditions and raw numbers: [Performance evaluation](docs/PERFORMANCE_EVALUATION.md).

## Limitations
- The synthetic view shows **no other aircraft, vehicles, buildings, weather or terrain**. Do not judge obstacle or pavement clearance from it.
- Tested only at Riga (EVRA) in daylight on flat ground, with one aircraft and one livery.
- Runs longer than 3 minutes were not measured.

Full list: [Safety and limitations](docs/SAFETY_AND_LIMITATIONS.md).

## Source code
The implementation is proprietary and is not in this repository. The documents describe how it works, how it was tested and what it cannot do. Questions and suggestions are welcome through GitHub Issues, especially about supported MSFS camera interfaces.

## Technologies
Python, C++17, Direct3D 11, HLSL, SimConnect, JavaScript/HTML/CSS (MSFS cockpit instrument), WebSocket, NumPy, OpenCV, Windows Graphics Capture.

## Documentation
[Overview](docs/PROJECT_OVERVIEW.md) · [Architecture](docs/SYSTEM_ARCHITECTURE.md) · [Investigation](docs/TECHNICAL_INVESTIGATION.md) · [Camera API limits](docs/CAMERA_API_LIMITATIONS.md) · [Performance](docs/PERFORMANCE_EVALUATION.md) · [Testing](docs/TESTING_AND_VALIDATION.md) · [Roadmap](docs/DEVELOPMENT_ROADMAP.md) · [Safety and limitations](docs/SAFETY_AND_LIMITATIONS.md)

## Author and license
Uday Arora ([@Udayarora27](https://github.com/Udayarora27)). Developed with AI assistance (Claude Code).

**Copyright © 2026 Uday Arora. All rights reserved.** This is not an open-source project: no use, copying, modification or distribution without prior written permission. See [LICENSE](LICENSE). Third-party material belongs to its owners; see [NOTICE](NOTICE.md). Independent project, not affiliated with or endorsed by Microsoft, Asobo Studio, Captain Sim, Boeing or Air India.
