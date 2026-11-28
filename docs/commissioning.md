# HA BMS | Commissioning and point verification

**HX-303 and HX-504 are Commissioning Pending.** Their saved graphics define the following point chains. The worksheet identifies the evidence an operator can collect during an observed operating cycle. Entries below are acceptance criteria, not recorded test outcomes.

| Unit | Point chain | Evidence to record |
| --- | --- | --- |
| HX-303 | Controller online → pump 1 or 2 command → corresponding pump current → CT proof | Record the command transition, matching motor current and proof timestamp. Confirm the channel follows the identified pump. |
| HX-303 | Steam valve command → supply and return temperature → differential pressure | Check units and scaling against field instruments. Record which values are commands and which are independently measured. |
| HX-504 | Modbus online → lead pump → individual command → current → running feedback | Verify all channels belong to the same duty pump. Record stale or invalid feedback as a point-verification item. |
| HX-504 | Supply pressure and return pressure → differential pressure indication | Compare simultaneous readings, pressure units and sign convention against the field references. |
| HX-504 | Calculated supply setpoint → steam valve indication → supply temperature and delta T | Align timestamps. Verify sensor identity and scaling before drawing conclusions about heat transfer. |

### Field record

| Equipment / point | Timestamp and time zone | BMS value and units | Field reference | Result / open item |
| --- | --- | --- | --- | --- |
| | | | | |

Use **Verified**, **Discrepancy** or **Pending observation** for the point result. Record instrument identity and operating state when comparing analog values. An unavailable point during commissioning remains an open verification item. An equipment diagnosis requires valid feedback and corroborating evidence.
