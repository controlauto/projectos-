# HA BMS – Chappaqua Crossing | Operator views

The Overview dashboard has building views for 300, 400, 500 and 600, plus equipment and plant views. The separate Perimeter Heat dashboard has a floorplan view. The examples below use the point names found in the saved equipment graphics.

| View | Operator question | Read the graphic in this order |
| --- | --- | --- |
| AHU-304 | Why is supply air away from target? | Check controller online and fan proof. Compare outdoor, return and mixed-air temperatures. Then compare supply temperature with the effective setpoint, outdoor-air damper command and coil valve commands. |
| HX-404 | Why is the valve closed while the pump is commanded on? | Check pump current and CT proof, elapsed time since the pump start, and the high-limit indication. Compare supply with its effective target. Startup and post-run both allow a closed valve. |
| DA Tank Monitor | Why did high level appear later than the rise in the trend? | Compare raw level and DP with the 10-minute average. Identify whether High or High-High asserted and check the corresponding persistence timer in the alarm matrix. |
| AHU-503 | Which condition preceded a trip? | Read fault code, fan proof, mixed-air and supply temperatures in time order. Use mode and effective supply setpoint to interpret the preceding operating period. |

[Open the Lovelace example](../examples/operator-views.yaml). The file contains a complete dashboard configuration with three views. Each uses status cards and a six-hour history graph. It can be previewed in a separate dashboard using the raw configuration editor. History graphs require recorded history for their listed entities.
