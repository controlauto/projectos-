# HA BMS – Chappaqua Crossing

Home Assistant gives building operators a supervisory view of commercial air handlers, heat exchangers and central plant equipment. An operator can start on a building overview, open an equipment graphic and compare the requested operation with measured feedback. A pump command, motor current and a change in water temperature each answer a different question.

| Engineering example | What to look for |
| --- | --- |
| [Sequences of operation](docs/sequences.md) | Follow AHU-304 occupancy through a timed override, HX-404 from demand to pump proof and valve modulation, and AHU-503 from a controller trip to a clear notification. |
| [Operator views](docs/operator-views.md) | Follow three investigations from an equipment graphic to the points that explain its behavior. |
| [Alarm matrix](docs/alarms.md) | Compare persistence, recovery, data quality and commissioning treatment by equipment. |
| [Example Lovelace dashboard](examples/operator-views.yaml) | Three compact, read-only views using built-in cards and point IDs from the building configuration. |

The examples describe the configuration reviewed on November 28, 2026. Timers are configured logic values. The dashboard reads values from the installation where it is opened. Site network details, notification destinations and floor plans are omitted.
