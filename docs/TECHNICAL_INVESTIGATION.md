# Technical investigation

Question: can a genuine simulator picture from outside the aircraft reach the EFB while the pilot stays in the cockpit?

## Method
Read the SDK documentation, listed what the installed software really uses, then tested each open route in the running simulator. Only documented interfaces and ordinary simulator options were used.

## Results
| Route | Independent view? | Reaches the EFB? | Basis |
|---|---|---|---|
| Added cameras in `cameras.cfg` | No, main view only | As stills | Tested, 7 positions |
| SimConnect camera call | No, moves the main view | - | Tested |
| Extra render window | No, follows the main view | Yes, by capture | Tested |
| WASM gauges | No camera functions among 354 imports in 7 installed gauges | - | File scan |
| HTML/JS instruments | Only a map view found | Yes | Search of installed files |
| Alternating the main camera | No | As stills | Timed, 6 round trips |
| Second PC running MSFS | Expected yes | Expected yes | Not built |

## Genuine stills on the EFB
![MSFS still picture on the captain's EFB](../screenshots/cockpit/msfs-still-on-efb.jpg)

The main camera was moved outside briefly, pictures were taken, and the view returned to the cockpit. They were then sent to the EFB marked "MSFS CAMERA - STILL, NOT LIVE". This proves the display step only. **It is not an independent camera.**

Switch times: outside 1154-1295 ms, back 723-867 ms ([data](data/slice_test.txt)).

## Synthetic view against the simulator
The synthetic views were compared with MSFS pictures recorded while the main camera was outside. Aircraft shape agrees closely by eye; surfaces, lighting and surroundings do not. The comparison pictures are not published here because they show third-party aircraft artwork.

## Problems found and fixed
| Problem | Cause | Fix |
|---|---|---|
| Picture visible in only 43% of frames | Changing a visible image blanks it in the simulator's browser | Two images, swapped after loading |
| "LIVE" shown over a cockpit picture | The display trusted the selected view | The simulator's actual camera is checked before LIVE is allowed |
| Warning label dimmed with the picture | Brightness applied to everything | Label drawn separately by the display |
| "17 fps" reported per EFB | It was the total for both | Each display is counted separately |
| Wrong view name for one picture after switching | Selection changed during drawing | That picture is discarded |
