# Working principle

[Engineering record](README.md) · [Project website](https://saisinare0099-abs.github.io/SMART.EGG_INCUBATOR_/)

01. **Read.** The DHT22 supplies temperature and relative humidity to the Nano on D2.
02. **Decide.** Two temperature thresholds switch the heater request; between them the Nano remembers the last state.
03. **Act.** The relay signal on D9 requests heat. The LCD shows readings and state; D10 requests a buzzer tone at the upper threshold.
04. **Observe.** A fan is reported for circulation and a water tray for moisture. The operator records conditions and turns the eggs; humidity is not a control input.

**Logical—not electrical—connections:** DHT22 → Nano → relay request → heater; Nano → LCD and buzzer. A reported fan circulates air. There is no humidity-controlled output and no motorized turner in the published logic.

**Operator responsibility.** The team described manual turning as “twice over three days”; no event timestamps were supplied. That is below University of Missouri Extension guidance for the turning phase. Mississippi State Extension advises stopping turns during the final three days before hatch. Review the procedure with the guide and log actual events; the reported routine is not a recommendation. See the two extension sources under References.
