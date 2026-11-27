# Project overview

[Engineering record](README.md) · [Project website](https://ompradhan951-arch.github.io/SMART.EGG_INCUBATOR_/)

Team No. 12 at Sanjivani University built a chamber for chicken eggs around an Arduino Nano. The controller reads a DHT22, requests heat through a relay and displays temperature and relative humidity. The people operating the prototype supply moisture and turn the eggs by hand. The project therefore automates the heater decision, not the whole incubation cycle.

**Problem.** A person checking the chamber occasionally sees only a snapshot. A temperature excursion can happen between visits. To reduce this burden, the project makes the heater decision from sensor readings and displays the chamber conditions locally.

**Question to test.** Does the air at tray level stay consistent across the chamber? Compare logged readings at several positions with an independent instrument.

**Scope.** “Automatic Egg Incubator” is the name in the team’s earlier report. Here, “automatic” applies to the heater request. Motorized turning, active humidification and internet monitoring are not features of the documented build.

**Trial record.** The tray capacity is reported as 20 eggs. The last trial update listed six eggs and two days elapsed; it did not include a start date, temperature log or hatch outcome. Those are historical updates, not a live counter.
