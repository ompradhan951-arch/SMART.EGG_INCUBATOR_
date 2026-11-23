# Electronics and control logic

[Engineering record](README.md) · [Project website](https://saisinare0099-abs.github.io/SMART.EGG_INCUBATOR_/)

The signal map is D2 for DHT22 data, D9 for the assumed active-LOW relay, D10 for the buzzer, and SDA/SCL for the I²C LCD. Check the actual board pinout and module polarity. The reported logic uses a nominal two-second loop delay; the browser lab instead responds immediately to input.

| Input condition | Heater request | Buzzer request | Meaning |
| --- | --- | --- | --- |
| Valid temperature at or below 36.5 °C | ON | OFF | Request heat. |
| Valid temperature between 36.5 and 37.5 °C, exclusive | Keep previous state | OFF | Hysteresis: no new switching decision. |
| Valid temperature at or above 37.5 °C | OFF | ON | Upper threshold also requests the alarm. |
| Invalid temperature or humidity reading | OFF | OFF in this demo | Show a sensor error. The cleaned reference explicitly silences the tone; verify flashed behavior. |

In the band, history matters: after a low reading, a simulated 37.0 °C keeps the heater on; after a high reading, the same 37.0 °C keeps it off. The website starts with heat off. Relative humidity is displayed only. None of these numbers is a measured chamber result or a recommended incubation schedule.

The old journal describes a reconstructed reference sketch. Its invalid-reading branch explicitly stops the tone, whereas the earlier report is described as using a digital pin write. The exact program flashed to the prototype was not available; this report documents the decision rule, not a board-tested firmware release.

## Workshop electronics

![A breadboard, jumper leads, lit indicators, a blue display and a round sounder on the incubator enclosure.](../media/prototype-electronics.jpeg)

*Fig. 07 — Electronics on the top panel. The LCD, breadboard, jumper leads and round sounder are visible during the workshop setup. This is a photograph of the arrangement, not a pin-by-pin schematic.*

[Watch the Demonstration Video](demonstration-video.md).
