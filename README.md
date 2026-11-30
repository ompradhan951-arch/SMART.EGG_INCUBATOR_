# Smart Egg Incubator

**Engineering journal · Team No. 12 · Sanjivani University · 2026–2027**

[Project website](https://ompradhan951-arch.github.io/SMART.EGG_INCUBATOR_/) · [Repository](https://github.com/ompradhan951-arch/SMART.EGG_INCUBATOR_) · Original: [saisinare0099-abs/SMART.EGG_INCUBATOR_](https://github.com/saisinare0099-abs/SMART.EGG_INCUBATOR_)

## Project overview

Team No. 12 at Sanjivani University built a chamber for chicken eggs around an Arduino Nano. The controller reads a DHT22, requests heat through a relay and displays temperature and relative humidity. The people operating the prototype supply moisture and turn the eggs by hand. The project therefore automates the heater decision, not the whole incubation cycle.

**Problem.** A person checking the chamber occasionally sees only a snapshot. A temperature excursion can happen between visits. To reduce this burden, the project makes the heater decision from sensor readings and displays the chamber conditions locally.

**Question to test.** Does the air at tray level stay consistent across the chamber? Compare logged readings at several positions with an independent instrument.

**Scope.** “Automatic Egg Incubator” is the name in the team’s earlier report. Here, “automatic” applies to the heater request. Motorized turning, active humidification and internet monitoring are not features of the documented build.

**Trial record.** The tray capacity is reported as 20 eggs. The last trial update listed six eggs and two days elapsed; it did not include a start date, temperature log or hatch outcome. Those are historical updates, not a live counter.

## Working principle

01. **Read.** The DHT22 supplies temperature and relative humidity to the Nano on D2.
02. **Decide.** Two temperature thresholds switch the heater request; between them the Nano remembers the last state.
03. **Act.** The relay signal on D9 requests heat. The LCD shows readings and state; D10 requests a buzzer tone at the upper threshold.
04. **Observe.** A fan is reported for circulation and a water tray for moisture. The operator records conditions and turns the eggs; humidity is not a control input.

**Logical—not electrical—connections:** DHT22 → Nano → relay request → heater; Nano → LCD and buzzer. A reported fan circulates air. There is no humidity-controlled output and no motorized turner in the published logic.

**Operator responsibility.** The team described manual turning as “twice over three days”; no event timestamps were supplied. That is below University of Missouri Extension guidance for the turning phase. Mississippi State Extension advises stopping turns during the final three days before hatch. Review the procedure with the guide and log actual events; the reported routine is not a recommendation. See the two extension sources under References.

## Engineering journey

1. **Frame the problem** — *Team record*. Separate the task of watching the chamber from the task of turning eggs. Choose temperature as the automatic control variable.

2. **Assemble the shell** — *Team record*. The team assembled the box panels on the workshop floor. This stage documents fabrication, not a completed powered installation.

3. **Raise the tray** — *Photographed*. In the interior view, the green tray sits on a white support with a lower space beneath it. The image does not show component mounting or wiring.

4. **Integrate control** — *Photos + bench video*. The new workshop photos show the LCD and breadboard on the enclosure. The demonstration follows the LCD readout to the wiring. The exact flashed Nano sketch is still not supplied.

5. **Evaluate the chamber** — *Trial reported*. The last account lists six chicken eggs. The next useful evidence is a timestamped chamber log and a separately recorded outcome, not a photograph of a control setting.

These are build stages, not dated milestones. The available photographs establish workshop assembly and the tray arrangement; they do not verify a safe energized installation.

## Mechanical design and dimensions

| Item | Available record | Drawing or measurement needed |
| --- | --- | --- |
| Enclosure envelope | Approx. 45 cm × 45 cm in earlier notes; axes unspecified. | Label external width, depth and height; record internal dimensions separately. |
| Tray and support | A raised tray and a lower space are visible. Capacity: 20 eggs, team-reported. | Measure tray size, support height and clearance above and below it. |
| Air and heat path | Circulation fan reported; a separate fan CAD view is available. Its installed position and the sensor and heater locations are not dimensioned. | Mark their actual positions and airflow direction on a drawing; record guarded clearances. |
| Fabrication record | Assembly and axial-fan screenshots are available. No dimensioned drawing or downloadable CAD model is included in this journal. | Add an annotated drawing with units, material, wall thickness and revision; include CAD or a neutral export if available. |

[View the supplied SOLIDWORKS assembly and axial-fan screenshots](https://ompradhan951-arch.github.io/SMART.EGG_INCUBATOR_/#design). The screenshots document model appearance; they do not verify installed dimensions or fan performance.

The website’s rotatable and exploded view is an explanatory cutaway of three groups: enclosure, support and tray. It uses no as-built CAD data. The lid and near walls are omitted for visibility. No heater position, cable routing, egg count or fabrication dimensions can be inferred from it.

## Materials and component register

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

## Electronics and control logic

The signal map is D2 for DHT22 data, D9 for the assumed active-LOW relay, D10 for the buzzer, and SDA/SCL for the I²C LCD. Check the actual board pinout and module polarity. The reported logic uses a nominal two-second loop delay; the browser lab instead responds immediately to input.

| Input condition | Heater request | Buzzer request | Meaning |
| --- | --- | --- | --- |
| Valid temperature at or below 36.5 °C | ON | OFF | Request heat. |
| Valid temperature between 36.5 and 37.5 °C, exclusive | Keep previous state | OFF | Hysteresis: no new switching decision. |
| Valid temperature at or above 37.5 °C | OFF | ON | Upper threshold also requests the alarm. |
| Invalid temperature or humidity reading | OFF | OFF in this demo | Show a sensor error. The cleaned reference explicitly silences the tone; verify flashed behavior. |

In the band, history matters: after a low reading, a simulated 37.0 °C keeps the heater on; after a high reading, the same 37.0 °C keeps it off. The website starts with heat off. Relative humidity is displayed only. None of these numbers is a measured chamber result or a recommended incubation schedule.

The old journal describes a reconstructed reference sketch. Its invalid-reading branch explicitly stops the tone, whereas the earlier report is described as using a digital pin write. The exact program flashed to the prototype was not available; this report documents the decision rule, not a board-tested firmware release.

## Demonstration Video

[Watch the original 4.7-second workshop clip](https://ompradhan951-arch.github.io/SMART.EGG_INCUBATOR_/#demonstration). The opening frame shows 49.3 °C, 21% RH and “Heat:OFF” on the LCD. The camera then pans to the wired breadboard and lit indicators.

These are display values from a bench demonstration, not a calibrated measurement at egg level, an incubation setpoint or a hatch result.

## Testing plan and available results

The tray capacity is reported as 20 eggs. The last trial update listed six eggs and two days elapsed; it did not include a start date, temperature log or hatch outcome. Those are historical updates, not a live counter.

**What is not known:** Timestamped, calibrated temperature/RH readings at tray level, chamber uniformity, overshoot, power use, fertility observations and final hatch counts. Six eggs placed does not mean six fertile or hatched. No hatch rate is reported.

| Check | Method / record | Useful output |
| --- | --- | --- |
| Sensor comparison | Place an independent thermometer and hygrometer near the DHT22. Record paired values, time and position. | An offset estimate with units, not a single photograph. |
| Switching and fault | Under qualified supervision, use a safe test load to observe the two threshold transitions and an invalid reading. | Separate the software request from the observed relay and buzzer states. |
| Tray uniformity | Log at the centre and edges of the empty chamber under the same conditions. Note fan, lid and water-tray state. | Temperature range by position and a trace through warm-up and steady operation. |
| Trial outcome | Use a separate record for dates, eggs set, fertility observations if available, manual turns, and hatch counts. | Only calculate a rate when the trial is complete and its denominator is stated. |

Use the website’s **Chamber log** for timestamped readings and events. Use the separate **Trial summary** for counts and dates. Keep an unknown observation blank rather than entering zero. Maintain an unchanged copy of raw logs and identify edits in the report.

## Safety and maintenance

- **Heat and enclosure.** The interior photograph shows corrugated board. It does not establish a safe heater clearance. Have a qualified supervisor review non-combustible mounting and shielding before powered trials.
- **Electrical and moisture separation.** Document the supply label, load path, fusing, insulation and strain relief. Keep water away from live parts; isolate power before refilling, cleaning or adjusting the build.
- **Independent protection.** A software OFF request cannot open a welded relay. Verify a separate over-temperature cutoff and a safe shutdown method before unattended operation.
- **Routine inspection.** With power disconnected, check the fan guard, wiring, tray supports and heater mounting. Record changes and repeat relevant checks before resuming a trial.

These are review items for the team and project guide, not an electrical-safety certification. Software alone is not independent thermal protection.

## Photo record, team and remaining work

- **Fig. 01 — The raised tray.** The white support holds the tray above the chamber floor. The photograph shows the arrangement, not a loaded trial or a measured clearance. [Original source](https://github.com/saisinare0099-abs/Smart-Egg-Incubator/blob/ba63c207a07839c61920969988b49e710a055440/Smart_Egg_Incubator_GitHub_Starter%20%284%29.zip).

- **Fig. 04 — Incubator assembly.** The green tray sits above the lower compartment in the assembly view. Two parts are shown on the roof; the screenshot gives no dimensions or wiring details.
- **Fig. 05 — Axial fan model.** A separate part view shows a square mounting flange, four corner holes and the fan blades. “120 mm” is in the CAD filename; this is not a measured size or a rating of the installed fan.
- **Fig. 06 — Tray and electronics together.** With the front open, the green tray can be seen below the electronics on the top panel. This view connects the chamber build to the control bench.
- **Fig. 07 — Electronics on the top panel.** The LCD, breadboard, jumper leads and round sounder are visible during the workshop setup. This is a photograph of the arrangement, not a pin-by-pin schematic.

The three earlier build views are retained. Team-supplied additions are two SOLIDWORKS screenshots, two integration photographs and the original MP4. Earlier close-up component-label photographs are distinct from these workshop views; those label details still come from the team’s text.

**Team No. 12 · Sanjivani University · 2026–2027.** Sainath Sinare, Sanket Gunjal, Tejas Wakchaure, Om Pradhan. Project guide: Dr. Kiran Wakchaure. No individual technical roles have been attributed without confirmation.

### What to add next

- [ ] **Dimensioned design.** A drawing with all three external dimensions, internal clearances, tray height and the actual heater, sensor and fan positions. A STEP/GLB export is useful for a real CAD explorer.
- [ ] **Installed electronics.** The flashed Arduino sketch and library versions, a labeled circuit diagram, and readable ratings for the heater, fan, relay and adapter OUTPUT. The photos show the layout, not these ratings.
- [ ] **Parts and cost.** Actual model numbers, ratings, quantities and prices paid. Identify which supply feeds each load; do not infer an adapter rating from a heater label.
- [ ] **Measurements and outcome.** Dated temperature/RH readings with position and reference instrument, relay observations, turning log, trial start/end dates, eggs set and actual hatch counts.
- [ ] **Final build evidence.** The integration photos and short LCD demonstration are now available. Add a guarded final-installation view and the supervisor’s heat/electrical protection review.

## Website interface

The journal is an interactive single-page site with eight views (Home, How it works, Simulator, 3D & CAD, Build story, Gallery, Testing & safety, Team & files), reached from the sidebar on desktop, the bottom tab bar on phones or the keys 1–8. Older links such as `#design` and `#demonstration` still open the matching view.

- **Control simulator.** An illustrative two-node thermal model (heater element and chamber air) runs the published logic: a reading every 2 s, heater ON at or below 36.5 °C, OFF at or above 37.5 °C, the buzzer requested at the upper threshold and heater OFF on an invalid reading. Visitors can drag the threshold lines, change room temperature, heater power, egg load and fan state, open the lid or inject a sensor fault. The model's parameters are assumptions, not measurements of this incubator.
- **System diagram and component register.** Clicking a block shows its documented basis and what still needs verifying; the register is searchable.
- **Hysteresis explorer, 3D cutaway, build stepper with the demonstration video and a gallery lightbox.**
- **Testing & safety.** Saved checklists and a trial tracker with a turning log (kept only in the visitor's browser, with CSV export). It uses Mississippi State University Extension guidance: about 21 days for chicken eggs, turning at least 4–6 times daily and no turning after day 18.
- Four colour themes (Aurora, Hatchery, Midnight, Daylight). The page remains a single self-contained file and still prints as a complete journal.

## Project poster

[`poster/smart-egg-incubator-poster.pdf`](poster/smart-egg-incubator-poster.pdf) is a print-ready A1 portrait poster with a QR code to the website. It summarises the problem, system, simulated controller response, two-threshold logic, build, status, safety and next steps. A [PNG copy](poster/smart-egg-incubator-poster.png) and a web preview sit beside it; [`poster/poster-source.html`](poster/poster-source.html) is the editable source (open it in Chrome and print to PDF with margins set to none). The controller-response chart is model output, labelled as such, not measured data.

## References and provenance

1. [Team No. 12 · published journal at the reviewed revision](https://github.com/saisinare0099-abs/SMART.EGG_INCUBATOR_/blob/cce6dda815113cf9246d0b509d19918872461aff/index.html). Source for the trial update, team, hardware descriptions and control settings.
2. [Team No. 12 · starter archive](https://github.com/saisinare0099-abs/Smart-Egg-Incubator/blob/ba63c207a07839c61920969988b49e710a055440/Smart_Egg_Incubator_GitHub_Starter%20%284%29.zip). Source of the interior photograph and earlier enclosure notes.
3. [ClayBreeze · engineering journal](https://tanmay-np.github.io/Claybreeze-Sustainable-Air-Cooling/). Reference for the website structure, not evidence for this incubator.
4. [University of Missouri Extension · Incubation of Poultry](https://extension.missouri.edu/publications/g8353). Turning-phase guidance; not a performance result.
5. [Mississippi State University Extension · Important incubation factors](https://extension.msstate.edu/agriculture/livestock/poultry/important-incubation-factors). Turning and final-phase guidance.
6. [Adafruit · DHT sensor library](https://github.com/adafruit/DHT-sensor-library). Sensor software reference; the deployed version has not been supplied.
7. [Bill Perry · hd44780 library](https://github.com/duinoWitchery/hd44780). LCD library referenced in the existing project journal.

**Reviewed revisions:** target `cce6dda81511`; linked starter archive `ba63c207a078`; ClayBreeze structure reference `ee9c5c20ae6e`. ClayBreeze’s code, CAD, photographs and cooler-specific claims have not been used as incubator evidence.

---

The standalone homepage embeds its styles, diagrams, photographs, CAD screenshots, demonstration video and downloadable templates. It does not connect to the physical incubator.
