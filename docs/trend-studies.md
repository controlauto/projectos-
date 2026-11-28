# HA BMS | Reading event history

These worked timelines use relative time to explain the configured rules. They are examples for reading Recorder or Grafana history. No events or measurements below are attributed to an actual operating shift.

## HX-404 | Pump command, current proof and steam admission

```mermaid
flowchart TD
    A["Heating demand with permissives"] --> B["Close steam valve and start pump"]
    B --> C{"45 s since start?"}
    C -->|No| D["Hold valve closed"]
    C -->|Yes| E{"CT proof state"}
    E -->|On| F["Modulate steam valve to supply target"]
    E -->|"Off for 10 s"| G["Latch proof fault at detector check"]
    E -->|Unavailable| H["Evaluate I/O validity and communications"]
    F --> I{"Stop condition"}
    I -->|"Demand ends or high limit"| J["Close valve and run pump post-run"]
    I -->|"Latched proof fault"| K["Hard stop"]
```

| Time reference | Which traces to align | Interpretation |
| --- | --- | --- |
| Pump command changes to on | Pump command, CT current, CT proof | The start timestamp anchors the 45-second delay. An early proof indication can coexist with a closed valve. |
| Start delay expires | Current proof, valve demand and supply error | With valid proof and the other permissives satisfied, the PI loop can act. Zero valve demand can still be appropriate if the supply target is met. |
| Detector evaluates after the delay | Explicit off duration and pump fault latch | The detector samples every 10 seconds. The first eligible check can latch if proof has already been off for 10 seconds. Adding 45 + 10 as a fixed trip time gives the wrong interpretation. |
| Demand ends | Valve command, post-run timer, pump command | A closed valve with the pump still on is consistent with post-run. Compare this transition with the hard-stop path before flagging a stuck pump. |

## DA tank | Which level signal crossed which threshold?

Display raw tank differential pressure, raw level, 10-minute average level, High and High-High over the same interval. Keep pressure and level on separate axes. Include the sensor-failure indication alongside the level alarms.

| Observed sequence | Configured behavior |
| --- | --- |
| Raw level enters the High-High band and remains there | High-High qualifies after 1 minute if alarms are enabled and the raw input is valid. |
| Average level enters the High band below High-High | The separate 10-minute High timer starts when the average enters the band. It cannot be timed directly from the raw crossing. |
| Average leaves the High band | The High indication clears once its predicate has remained false for 5 minutes. |
| Raw level leaves the High-High band | High-High clears after 15 seconds below its threshold. |
| DP data disappears | Examine sensor availability and the last valid timestamp. Missing DP is insufficient evidence of an empty tank. |

**Operator handoff.** Record which input crossed its limit first, the alarm-on timestamp and the clear timestamp. The averaging window is weighted by time. It does not impose a fixed ten-minute lag on every step.

## AHU-304 | Occupancy restored but fan proof absent

Start with schedule enabled, override mode, override expiration and the controller schedule switch. At HA startup the scheduler reconciles an active window even when the original start edge has passed. If the controller switch already matches the requested state, the scheduler has no reason to issue another command.

Then inspect controller online, controller enable, fan proof and motor current. A valid schedule request with missing proof narrows the investigation to the downstream chain. Missing communications limits what can be concluded about that chain. Record separate timestamps for the schedule transition, controller response and proof. A schedule status string alone does not establish motor operation.
