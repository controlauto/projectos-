# HA BMS | Operator graphic gallery

These drawings come from the SVG assets referenced by the building's saved Lovelace views. Their styles are embedded for GitHub. The original graphics bind sensor values, animation and alarm indications at runtime. The drawings below show their static state.

## Airside

### AHU-304 | Steam preheat and mixed air

![AHU-304 equipment graphic](../assets/ahu304.svg)

Locate the outdoor-air sensor after the steam coil before interpreting MAT. Compare outdoor, return, mixed and supply temperatures with the damper and coil commands. A rising temperature after preheat changes the air entering the mixing section even if damper command holds steady. The schedule, controller enable and fan proof are separate observations.

### AHU-411 | Economizer and supply fan

![AHU-411 equipment graphic](../assets/ahu411.svg)

Start with control permitted, supply fan proof and economizer active. Read outdoor- and return-damper commands together, then follow mixed and supply temperatures. A command percentage establishes what the controller requested. Field position or a consistent temperature response supplies independent evidence of movement. The installed view also exposes thermistor resistance and raw ADC signals for SAT and MAT.

**RTU-406 companion view.** The compact RTU view pairs supply and return Modbus status with measured temperature and humidity. If only one side stops updating, check that side's status and last valid sample before using the return-to-supply difference. Compare supply temperature with the reset target and valve output on the same timeline.

## Heating water

### HX-404 | Single pump and steam valve

![HX-404 equipment graphic](../assets/hx404.svg)

Read from the return-water connection through the exchanger to the supply sensor. The process drawing places the steam valve and pump on separate circuits. Pump current confirms electrical load while water-side delta T describes the thermal response. During startup the controller deliberately holds the valve closed while it waits for pump proof.

### HX-503 | Two-pump exchanger

![HX-503 equipment graphic](../assets/hx503.svg)

Identify the selected pump, then compare each pump's command with its own feedback. Plot calculated supply target, supply and return temperatures across a change of active pump. If the duty transfers, a common running indicator alone cannot identify which pump established feedback. The installed graphic exposes individual pump failures and a separate both-pumps-failed indication.

**HX-601 companion view.** The Building 600 view exposes three loop signals: measured temperature, active setpoint and valve output. Trend temperature and setpoint together, then consult valve output. This provides a compact check of loop response without opening a setpoint control.
