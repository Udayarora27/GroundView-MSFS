# System architecture

![System architecture](../diagrams/system-architecture.svg)

## Data flow
![Data flow](../diagrams/data-flow.svg)

| Part | Role |
|---|---|
| SimConnect client | Reads aircraft state through the simulator's documented interface |
| Airport reader | Runways, taxi routes, stands and hold points from SimConnect facilities data |
| Ground mesh | Turns that data into a flat, marked surface |
| Aircraft model | Reads shape, animations and textures from the user's installed aircraft at run time. Nothing is copied or saved |
| Renderer | Camera placement, pose and sun position; Direct3D 11 drawing (C++, HLSL) |
| Picture server | Safety checks, labelling, JPEG encoding, WebSocket (Python) |
| EFB display | HTML/JS cockpit instrument |
| Package generator | Builds the add-on on the user's PC from their own aircraft configuration |
| Window capture | Earlier version that streams an MSFS window |

## Design decisions
- **Separate process, separate GPU.** The simulator already used about 2.7 of 3 GB on the main graphics card, so drawing runs on the integrated Vega 8.
- **Coordinate frames.** Each camera has an offset and angles in the aircraft's frame. These are combined with the aircraft's attitude and position to give the view matrix.
- **Latency compensation.** The last known position is moved forward by its own velocity to the moment of drawing, by at most 0.25 s.
- **Back-pressure.** Each display acknowledges a picture once shown, and the next is sent only then, so delay cannot build up. This also gives a measured delay.
- **Labels in two places.** The label is burned into the picture and drawn by the display, so dimming or an old display cannot hide it.
- **Refuse rather than mislead.** Missing data, data older than 1 s, airborne, or no nearby airport: the display shows the reason.

## EFB integration
![EFB integration](../diagrams/efb-integration.svg)

The aircraft's two EFB screens were present but had no instrument assigned. The generated package supplies its own `panel.cfg` and `cameras.cfg`, which the simulator uses in place of the aircraft's. Removing the package restores the aircraft. The original files are never edited.
