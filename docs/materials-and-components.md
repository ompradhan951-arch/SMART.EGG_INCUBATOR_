# Materials and component register

[Engineering record](README.md) · [Project website](https://saisinare0099-abs.github.io/SMART.EGG_INCUBATOR_/)

This is a record of component roles, not a purchase specification or wiring guide. Quantities and costs are intentionally left open until the team can check them.

| Item | Function / signal | Basis | Still to verify |
| --- | --- | --- | --- |
| Arduino Nano | Controller | Team-confirmed board family. | Exact variant, board revision and firmware actually flashed. |
| DHT22 | Temperature and RH · D2 | Declared sensor type and data pin in the published code excerpt. | Installed module, position and comparison with an independent reference. |
| Relay module | Heat request · D9 | Software assumes active LOW. The journal reports a case marked SRD-05VDC-SL-C. | Actual polarity and suitability of the complete switching module for its load. |
| Heating element | Chamber heat source | The journal reports a 12 V / 100 W label; earlier notes describe a PTC heater. | Exact model, measured power, guarded mounting and independent thermal cutoff. |
| 16 × 2 I²C LCD | Readings and heater state | Configured in the documented logic. The demonstration video shows a temperature, RH and heater-state readout on the bench. | Backpack, bus connections and a timestamped comparison at tray level. |
| Buzzer | Alarm request · D10 | Documented request: 2 kHz tone at the upper threshold. | Type, driver requirements and observed alarm response. |
| Circulation fan | Distribute air | A side-mounted fan is reported; a separate axial-fan CAD screenshot is documented. The control sketch has no fan output. | Nameplate, direction, duty and temperature distribution at the tray. |
| Water tray | Passive moisture source | Reported by the team. Relative humidity is displayed, not actively regulated. | Location, refill record and separation from electrical parts. |
| Supply and converter | Power distribution | An adapter and adjustable DC–DC converter are reported. The heater label is not the supply rating. | Adapter OUTPUT label, converter settings, loads and protection. |
| Enclosure and egg tray | Chamber and support | Workshop and interior photos; 20-egg capacity reported, six eggs in the reported trial. | As-built dimensions, materials, quantities and purchase costs. |
