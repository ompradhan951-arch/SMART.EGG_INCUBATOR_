# Testing plan and available results

[Engineering record](README.md) · [Project website](https://ompradhan951-arch.github.io/SMART.EGG_INCUBATOR_/)

The tray capacity is reported as 20 eggs. The last trial update listed six eggs and two days elapsed; it did not include a start date, temperature log or hatch outcome. Those are historical updates, not a live counter.

**What is not known:** Timestamped, calibrated temperature/RH readings at tray level, chamber uniformity, overshoot, power use, fertility observations and final hatch counts. Six eggs placed does not mean six fertile or hatched. No hatch rate is reported.

| Check | Method / record | Useful output |
| --- | --- | --- |
| Sensor comparison | Place an independent thermometer and hygrometer near the DHT22. Record paired values, time and position. | An offset estimate with units, not a single photograph. |
| Switching and fault | Under qualified supervision, use a safe test load to observe the two threshold transitions and an invalid reading. | Separate the software request from the observed relay and buzzer states. |
| Tray uniformity | Log at the centre and edges of the empty chamber under the same conditions. Note fan, lid and water-tray state. | Temperature range by position and a trace through warm-up and steady operation. |
| Trial outcome | Use a separate record for dates, eggs set, fertility observations if available, manual turns, and hatch counts. | Only calculate a rate when the trial is complete and its denominator is stated. |

Use the website’s **Chamber log** for timestamped readings and events. Use the separate **Trial summary** for counts and dates. Keep an unknown observation blank rather than entering zero. Maintain an unchanged copy of raw logs and identify edits in the report.

### Distinguish the display from trial data

The opening frame shows 49.3 °C, 21% RH and “Heat:OFF” on the LCD. The camera then pans to the wired breadboard and lit indicators. These are display values from a bench demonstration, not a calibrated measurement at egg level, an incubation setpoint or a hatch result.

[Demonstration Video](demonstration-video.md).
