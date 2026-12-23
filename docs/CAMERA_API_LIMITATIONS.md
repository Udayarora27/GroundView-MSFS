# Camera API limitations

**This investigation found no documented, supported interface, in MSFS 2020 or MSFS 2024, that renders an independent scene camera into a cockpit display while the pilot's view stays unchanged.** As of 23 December 2026.

## What is missing
| Needed | MSFS 2020 | Basis |
|---|---|---|
| Create a second scene camera | Not found. `cameras.cfg` adds positions for the one main camera | [SDK page][cfg]; tested |
| Send its picture to a texture, gauge or window | Not found in the camera page or 804 installed panel and camera files | File scan |
| Set its size and frame rate | Nothing to set them on | |
| Move it separately | Not found. The one camera function in `SimConnect.dll` moves the pilot's view | Export list; tested |

## Near misses
| Candidate | Why it is not enough |
|---|---|
| Extra render window (Experimental option) | A real second render, but it follows the pilot's camera |
| 3D map in an instrument | Only its angle can be set, not its position, and it is a map |
| Switching the main camera quickly | About 2 s per round trip; the pilot loses 16-17 frames |
| MSFS 2024 Camera API (beta) | One camera shared by add-ons; [no documented output to a screen][api24] |
| `CameraToTexture` (listed in an older 2024 page) | Users report black screens; a forum reply calls it ["a feature that was scrapped"][scrapped] |

## What the developers have said
- October 2022, Asobo: the engine ["is capable of RTT"][rtt] (render to texture), but performance must be considered before opening it to add-on developers.
- January 2026, Asobo: bringing the 2024 Camera API to MSFS 2020 is ["Not planned at the moment"][back].
- November 2026, developer forum, on this exact request for MSFS 2024: ["This is not supported at the moment."][nov] The author's role is not shown on the page.

No commitment to add the feature was found.

## Methods deliberately not used
Some MSFS 2024 add-ons do show live cameras in the cockpit. [Taxi Cam][taxi] does so by loading code into the simulator process. This project does not use injection, hooking or patching.

## Proposed design: one active camera
> Concept only. Not built, and not possible with the interfaces above.

![Camera positions](../diagrams/camera-positions.svg)

![One active camera](../diagrams/one-active-camera.svg)

- Three positions: nose gear, main gear, tail.
- One camera and one image buffer, moved to the selected position. The other positions cost nothing.
- Suggested starting point: 320 x 180 at 5 pictures per second.
- No rendering while the display is off.
- The pilot's camera is untouched.

It is meant to answer the stated performance concern. The saving has not been measured, because the camera cannot be created.

## Not checked
The MSFS 2020 `panel.cfg` reference and parts of the release notes could not be read. Nothing was tested inside MSFS 2024.

[cfg]: https://docs.flightsimulator.com/html/Content_Configuration/Cameras/Cameras_CFG/cameras_cfg.htm
[api24]: https://docs.flightsimulator.com/msfs2024/retail/programming-apis/simconnect/api-reference/camera/camera-api/
[scrapped]: https://devsupport.flightsimulator.com/t/camera-screens-and-mirros/18320
[rtt]: https://devsupport.flightsimulator.com/t/define-additional-virtual-cameras-which-can-be-rendered-to-a-gauge-for-aircraft-which-use-cameras-in-real-life-e-g-a380-a350-taxi-and-tail-camera/3089
[back]: https://devsupport.flightsimulator.com/t/camera-api-discussion/17193?page=2
[nov]: https://devsupport.flightsimulator.com/t/supported-independent-aircraft-camera-feed-into-cockpit-instrument/18789
[taxi]: https://github.com/rthoms334/taxi-cam
