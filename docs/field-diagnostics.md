# HA BMS | Fault detection and trend interpretation

## AHU-503 dual-deck diagnostics

The configured performance checks run in OCC or PURGE with both fans proven, fan fault flags clear, a zero controller safety code, valid required inputs and the mode-change inhibit expired. A mode change starts a 300-second inhibit. Every 10 seconds the logic advances qualifying timers or resets them when the corresponding condition drops. Codes 1–4 qualify at 600 accumulated seconds. The first matching code in the table wins.

| Code | Evidence used by the rule | How to investigate |
| --- | --- | --- |
| 1 · Weak cooling | Chilled water available, cold-deck output ≥70%, SAT at least 3°F above the effective target. | Align availability, valve demand and temperature error. Check the cold deck under sustained load. |
| 2 · Weak heating | Valid hot-deck sensor, hot-deck output ≥70%, hot-deck temperature less than 5°F above MAT. | Compare the hot deck with its entering air. SAT serves the cold deck on this unit. |
| 3 · Outdoor damper open pattern | OA command at least 10 percentage points above minimum and MAT within 2°F of OAT. | Check return-air contribution and physical damper position. Small outdoor/return temperature separation limits how much can be inferred from mixing temperatures. |
| 4 · Outdoor damper closed pattern | Chilled water and economizer allowed, OA command within 5 points above minimum or lower, cold-deck demand ≥70%, OAT below MAT, SAT at least 3°F above target. | Review the lockout and minimum command along with MAT. The diagnostic flags a pattern for investigation. |
| 5 · Space/return mismatch | Supply fan proven continuously for at least 15 min and absolute space-to-return difference ≥5°F. | Review the reference sensor and its location. This rule uses its own fan-runtime check. |

**Worked example.** If weak heating is flagged, place MAT, hot-deck temperature and hot-deck output on one time axis. Mark the last mode change and both fan proofs. If the hot-deck sensor loses validity, the weak-heating timer resets. A later qualified alarm represents a new continuous interval. A controller safety trip has its own notification path and should be investigated from the last fault code.

## Exterior lighting

The photocell controls the lights. Home Assistant infers status from valid real power above 1.0 kW, qualified for 1 minute on and 2 minutes off. Average current can remain above zero after shutdown, making real power a better state indicator for this meter.

| Display priority | Code | Qualifying condition |
| --- | --- | --- |
| 1 | 6 · Meter data lost | Real power unavailable or nonnumeric for 15 min. |
| 2 | 1 · Voltage out of range | Valid line-to-line voltage outside 440–480 V for 15 min. Clears after 1 min inside range. |
| 3 | 3 · Off after dark | Inferred off with sun elevation below −6° for 30 min. |
| 4 | 5 · Circuit out | Lighting on and any valid phase kW below half its configured baseline for 15 min. Baselines A/B/C are 0.45/1.80/1.50 kW. |
| 5 | 2 · On in daylight | Lighting on, sun elevation above 15°, qualifying weather category and cloud cover below 60% for 1 hour. |
| 6 | 4 · Low power factor | Lighting on and valid PF below 0.90 for 10 min. |

**Worked example.** The phase baselines differ. An equal-load assumption would make the smallest phase look abnormal during normal operation. For phase A the configured threshold is 0.225 kW. Compare that phase against its own baseline while the group is on. The FDD code displays the highest-priority active condition and its attributes retain the other active indications.

## BACnet availability

The equipment-group monitor asserts offline when consecutive failed polls reach three and that predicate persists for one minute. It clears after 30 seconds below the threshold. Read the last successful poll and compare sibling points from the same controller before interpreting simultaneous temperature, pressure and proof changes.

The failed-poll template converts a missing counter to zero. A clear indication alone therefore cannot confirm fresh process data. Check the timestamp of the last successful poll and at least one changing field point.

Configuration references: `ahu503_fdd_final.yaml`, `parking_lot_smart.yaml`, `parking_lot_fdd.yaml`, `bacnet_device_monitor.yaml`.
