# Testing and validation

## In the simulator, on the EFBs
| Test | Result |
|---|---|
| Seven views on the captain's EFB | Pass |
| Seven views on the First Officer's EFB | Pass |
| View buttons and BRT- clicked in the cockpit | Pass on both. BRT+ not clicked |
| Label always visible | Failed first (dimmed with the picture); fixed, then passed |
| Taxi with left and right turns, to 13 kt | Pass on both |
| Simulator data withheld | Pass: NO FEED with the reason, then recovers |
| Server stopped and restarted | Pass: reconnects by itself |
| Simulator restarted | Pass: both reconnect |
| Package removed and restored | Pass: identical files, twice |
| Aircraft and other add-on files | Unchanged: 4035 by size and time, 329 also by content |

![All seven views on both EFBs](../screenshots/efb/synthetic-all-views.jpg)

![Label at minimum brightness, and during data loss](../screenshots/efb/label-and-data-loss.jpg)

![Both EFBs during the taxi test](../screenshots/efb/synthetic-taxi.jpg)

## Fail-safe cases
Normal, no data, data 1.5 s old, airborne, no airport nearby. **5 of 5 passed**, repeated on 23 December 2026.

## Other results
- Continuous run: 3 minutes, 4618 pictures, memory steady at 107-109 MB.
- Position error between simulator samples while taxiing: median 5 cm, 95th percentile 25 cm.

## Not tested
Other airports, aircraft or liveries, night, rain or fog, sloping ground, flights longer than the runs above, other PCs. There are no automated tests that run without the simulator.
