# HA BMS – Chappaqua Crossing | Sequences of operation

### AHU-304 occupancy request

1. In Auto, with the schedule enabled, select the weekday or weekend time window. Weekend operation has its own enable. The start is inclusive and the end is exclusive. A window that crosses midnight uses either side of midnight as occupied.
2. A timed Occupied or Unoccupied override takes priority. On expiration the scheduler returns to Auto. With scheduling disabled and the override in Auto, the operator retains manual control of the schedule switch.
3. At Home Assistant startup, every minute and on relevant state changes, compare the desired occupancy with the T3 controller schedule switch. Issue a change only when the switch has a known on/off state and differs from the managed request.
4. At the graphic, trace the result from schedule request to controller enable, fan proof and fan current. Occupancy alone does not establish airflow.

**Example.** If Home Assistant restarts midway through an occupied window, the next evaluation can restore the requested schedule state without waiting for the following day's start edge.

### HX-404 heating demand and pump proof

1. With automatic control enabled and permissives satisfied, outdoor heating thresholds latch and release heating demand. The supply target can be set manually or calculated from outdoor reset. The effective setpoint ramps toward its target.
2. On a heating call, the sequence commands the steam valve closed, clears the PI integral and starts the pump. The valve remains closed during the first 45 seconds and while current proof is absent.
3. Once the start delay has elapsed and current proof is present, the loop compares supply temperature with the effective setpoint. PI control limits valve demand to 0–100% and inhibits further integral accumulation into saturation.
4. On normal demand removal or a high supply limit, the soft stop closes the valve and allows pump post-run. A latched pump proof fault invokes a hard stop. The distinction matters when an operator sees a running pump with a closed valve.

**Trend example.** Plot effective setpoint, supply and return temperatures together. Compare that trace with pump command, CT proof and valve command. A flat supply temperature during the proof delay has a different explanation from a flat temperature after the valve opens. CT proof establishes motor current only.

### AHU-503 controller trip reporting

The controller latches trips for supply-air overtemperature, extreme low mixed-air temperature, supply-fan proof or return-fan proof. The supervisory notification captures the last fault, both fans' feedback, supply and mixed-air temperatures, and mode. The routine fault-detection loop is gated during the safety trip.

A changed, valid nonzero code that persists for 10 seconds generates the initial trip message. A separate reminder repeats at 30-minute intervals while the same code remains latched. A transition from a known nonzero code to zero generates the clear message. Use event order to distinguish repeated reminders from separate trips.

Configuration references: `ahu304_schedule.yaml`, `404_heat_exchanger.yaml`, `ahu503_safety_alarms.yaml`.
