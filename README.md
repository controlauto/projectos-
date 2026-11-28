# HA BMS | Commercial building operations

Home Assistant brings air-handler, heating-water and plant monitoring into one operator interface. Building overviews lead to equipment graphics where operators can compare commands, measured feedback, temperatures and alarm history.

## Sequences of operation

The following examples illustrate how to document and interpret BMS behavior. Equipment labels, point names and event narratives in these examples are illustrative.

| Sequence | Example operating narrative | Evidence to review |
| --- | --- | --- |
| Air-handler occupancy | A schedule requests occupied operation. Once the unit is permitted to run, the controller requests the supply fan. The operator follows the transition from request to fan proof and then to temperature response. | Plot occupancy, fan request and proof together. Compare supply temperature and its effective setpoint on a second graph. |
| Heating-water circulation | A heating call requests circulation. Once circulation permissives are satisfied, the heating valve modulates toward the supply target. During a configured pump post-run the valve may already be closed. | Compare pump command with motor current. A current signal indicates electrical load. Confirm water-side response using supply and return temperatures or available flow instrumentation. |
| Outdoor reset | A heating-water target rises as outdoor air cools and stays within configured endpoint limits. | Trend outdoor temperature, target and actual supply. A target change followed by a supply response is different from a steady target with falling supply temperature. |

## Operator views

| View | What the operator sees | Example investigation |
| --- | --- | --- |
| Building overview | Equipment status, active alarms and links to equipment graphics | Open the affected air handler and identify the first signal that changed. |
| Air-handler graphic | Outdoor, mixed, return and supply temperatures beside damper and coil commands | When supply air misses target, check fan proof and mixed-air temperature before interpreting coil demand. |
| Heat-exchanger graphic | Pump request, motor current, valve command, supply target and water temperatures | If the pump is on with the valve closed, check the active sequence stage and proof indication. |
| Tank monitor | Level, signal quality and alarm history | Compare the raw level trace with the alarm's input and persistence rule. |

[Open the example dashboard](examples/operator-views.yaml). It defines three read-only Lovelace views using standard cards and fictional entity IDs. Map the example IDs to local sensors before previewing it in a separate dashboard.

## Alarm examples

| Condition | Qualification | Operator interpretation |
| --- | --- | --- |
| Fan proof mismatch | A run command persists beyond the configured start allowance while valid proof remains off. | Compare the command, proof and independent feedback at the event time. |
| Supply temperature deviation | Measured supply remains outside the allowed band during an eligible operating mode. | Review the target, valve demand and entering temperature over the same interval. |
| High tank level | A valid level exceeds its configured limit for the persistence interval. | Check whether this alarm uses a raw or filtered input and compare it with the local indication. |
| Communications loss | A required point remains unavailable beyond its data-quality delay. | Record the last valid sample and determine which related points stopped updating. |
| Commissioning pending | Point scaling or feedback verification is still open. | Track the point as a commissioning item. An invalid sample alone does not establish an equipment fault. |

**Example event review.** A heating-water supply deviation appears after a scheduled start. Align the schedule transition, pump request, proof, target and supply temperature on one timeline. If proof never establishes, investigate the feedback path and circulation first. If proof establishes and valve demand rises, compare entering and leaving temperatures and verify valve movement in the field.
