# Performance evaluation

## Conditions
Ryzen 5 3550H, GTX 1050 3 GB (runs MSFS), Radeon Vega 8 (runs GroundView), 22 GB RAM. MSFS 2020 1.40.4.0, Captain Sim 777-300ER, Riga (EVRA), clear daylight. Most samples 10-15 s. **Figures apply to this PC and these conditions only.** Compare only within a table row or session; the baseline changes between sessions.

![Simulator frame rate](../screenshots/performance/simulator-fps.svg)

## Synthetic view on both EFBs (measured)
| | Off | On |
|---|---|---|
| Sim FPS, parked, first session | 16.7, 16.9, 16.5, 17.8 | 16.6, 16.7, 16.7 |
| Sim FPS, parked, after a restart | 17.5, 17.5 | 16.6, 16.2 |
| Sim FPS, taxiing | 15.0, 15.9 | 13.3, 15.3, 15.1, 14.1 |
| GTX 1050 memory, highest | 2686 MB | 2689 MB |
| EFB pictures per second, each | - | 8-11 parked, 7-10 taxiing |
| Delay, drawing to EFB, median | - | 105-125 ms parked, 110-135 taxiing |
| Delay, 95th percentile | - | 145-220 ms |
| Server CPU and RAM | - | about 3.5%, 110 MB |
| Drawing time on the GPU | - | about 2 ms |

A later 40-second check, parked, gave 6.8-7.7 pictures per second on each EFB with a median delay of 127-139 ms. The headline range of 6-11 and 105-140 ms covers all sessions, including the 6 shown in one screenshot.

## Extra MSFS render window (measured, earlier session)
| | Sim FPS | GPU | VRAM of 3072 MB | Sim CPU |
|---|---|---|---|---|
| Off (two runs) | 16.0, 17.0 | 80%, 89% | 2761, 2759 MB | 34%, 35% |
| 640 x 480 window | 9.7 | 80% | 2761 MB | 26% |
| 640 x 480 window, with capture | 9.7 | 83% | 2715 MB | 37% |

## How fast the EFB can go (measured)
Sending changing pictures as fast as possible gave about 8-12 per second on each EFB, whatever rate was sent, with the simulator at 16-17 FPS ([data](data/rate_test.txt)). A faster picture source would not help on this PC.

## Estimates, not measurements
- A 5 FPS independent camera costing as much per picture as the extra window would take the simulator from about 16.5 to about 13 FPS.
- The saving from 320 x 180 is unknown: scene preparation is repeated for each view whatever its size.

## Raw data
[Synthetic view](data/synthetic-performance.csv) · [Window capture](data/capture-performance.csv) · [EFB rate](data/rate_test.txt) · [Camera switching](data/slice_test.txt) · [Later baseline](data/baseline.txt)

In the first file, the rows `restart_on_1` and `restart_on_2` show 0 for companion CPU and RAM because the server was not counted there, not because it used none. Taxi and delay figures were read from test output and are recorded in the tables above, not in the files.
