# Safety and limitations

**For simulation only.** GroundView is not a certified aviation system and must not be used for real-world flight, taxi or clearance decisions.

## The synthetic view
- Does not show other aircraft, vehicles, people, buildings, trees, terrain or weather.
- Grass, pavement texture and runway markings are invented to a standard layout.
- Taxiway widths come from navigation data and are often wider than the real pavement.
- The ground is always flat. There are no signs, lights or runway numbers.
- Works on the ground only.

## The system
- A genuine independent camera remains unresolved.
- One aircraft, one livery, one airport, daylight.
- 6-11 pictures per second with a typical delay above 100 ms: too slow for precise manoeuvring.
- After the server stops, old frame-rate text stays on screen until it reconnects.

## Safeguards
- "SYNTHETIC 3D - NOT A CAMERA" is always shown, in the picture and by the display.
- LIVE is never shown for a synthetic picture.
- Missing or old data removes the picture and gives the reason.
- The aircraft's own files are never edited; deleting one folder removes GroundView.
- Connections are accepted from the same PC only.
