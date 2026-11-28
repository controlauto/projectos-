# HA BMS – Chappaqua Crossing | Alarm matrix

| Equipment and condition | Assertion | Recovery or operator interpretation |
| --- | --- | --- |
| HX-404 pump proof | In Auto with pump command on, the detector checks every 10 s. Once at least 45 s have elapsed since start, explicit CT proof off for 10 s can latch the fault. The two time conditions can overlap. | The proof fault locks out the exchanger until reset. Review the current trend and the command transition. Unavailable feedback does not meet the explicit off condition. |
| HX-404 high supply temperature | The high-limit binary point activates. | Steam valve closes and pump enters post-run. Compare the limit indication with supply temperature and valve command. |
| AHU-503 controller safety trip | A valid changed nonzero code persists for 10 s. | Reminders repeat every 30 min for the same code. A return from nonzero to zero produces a separate clear event. |
| DA tank low or low-low level | With alarms enabled, raw level remains in the corresponding low band for 1 min. | Each indication clears after its condition has been false for 15 s. Check the DP signal and sight glass when investigating level. |
| DA tank high level | The 10-minute time-weighted average stays at or above High and below High-High for 10 min with alarms enabled. | Clears after 5 min outside that band. The averaging window and alarm delay are distinct. |
| DA tank high-high level | Raw level reaches the High-High threshold for 1 min with alarms enabled. | Clears after 15 s below threshold. A short excursion can appear on a trend without qualifying for an alarm. |
| DA tank sensor failure | Feedwater temperature, tank DP or steam pressure is missing for 5 min. | Requires 30 s of restored input validity to clear. Investigate the missing point before interpreting the process. |

### Commissioning disposition

HX-303 and HX-504 are **Commissioning Pending**. Record an invalid reading as an open point-verification item with its signal name and timestamp. Establish scaling, communications and valid feedback before using that point to diagnose equipment performance. This designation describes how to interpret the data and does not assert that every notification path is automatically suppressed.

Configuration references: `404_heat_exchanger.yaml`, `ahu503_safety_alarms.yaml`, `da_t3lb_monitoring_alarms.yaml`.
