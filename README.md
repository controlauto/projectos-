# HA BMS | Commercial HVAC Controls

I work on commercial air handlers, steam-to-water heat exchangers and plant monitoring. I use Home Assistant to bring the field signals an operator needs into one view. This portfolio documents the controls decisions behind those graphics, from pump proof and valve sequencing to alarm timing and point verification.

[Equipment graphics](docs/graphic-gallery.md) · [Sequences of operation](docs/sequences.md) · [Fault diagnostics](docs/field-diagnostics.md) · [Dashboard example](examples/operator-views.yaml)

## Featured project · HX-404 steam-to-water heat exchanger

![HX-404 operator process graphic showing steam valve, exchanger, pump, water circuits and temperature instruments](assets/hx404.svg)

*HX-404 process graphic from the installed dashboard. This static edition retains the equipment drawing and instrument locations. Dashes mark fields populated at runtime.*

**Why is the pump running while the steam valve is closed?** On a heating call, HX-404 starts the pump and holds the valve closed for at least 45 seconds. Once motor current proves and the delay expires, the PI loop can admit steam according to supply-temperature error. At shutdown, the same combination of pump on and valve closed can indicate normal post-run.

The sequence stage determines what the operator should expect. I use the pump command, current proof, valve demand and water temperatures to distinguish startup from shutdown. The [trend study](docs/trend-studies.md) shows which transitions to align.

## Selected engineering work

| Equipment | Engineering question | Open |
| --- | --- | --- |
| AHU-304 | How does a timed occupancy override reach the controller? Where do fan proof and actual air temperatures enter the investigation? | [Operating sequence](docs/sequences.md#ahu-304-occupancy-request) |
| HX-404 | When can the steam valve open? What distinguishes a pump proof lockout from high-temperature post-run? | [Pump and valve sequence](docs/sequences.md#hx-404-heating-demand-and-pump-proof) |
| AHU-503 | How does a dual-deck unit distinguish weak cooling, weak heating, damper behavior and a controller safety trip? | [Diagnostic decision table](docs/field-diagnostics.md#ahu-503-dual-deck-diagnostics) |
| AHU-411, RTU-406 | Which signals explain economizer operation or help isolate a bad temperature input? | [Airside operator views](docs/graphic-gallery.md#airside) |
| HX-503, HX-601 | Which pump was requested? Did it prove? How does the measured temperature follow the active setpoint? | [Heating-water operator views](docs/graphic-gallery.md#heating-water) |
| DA tank | Why can a high-high alarm appear before the ordinary high-level alarm? | [Level and data-quality alarm matrix](docs/alarms.md) |
| Exterior lighting | How can the BMS distinguish a lost meter, a weak phase and lights operating during daylight? | [Electrical diagnostic sequence](docs/field-diagnostics.md#exterior-lighting) |
| HX-303, HX-504 | What evidence is still needed before a suspect signal can support an equipment diagnosis? | [Commissioning worksheet](docs/commissioning.md) |

## Operator graphics

![AHU-304 graphic showing air paths, damper and coil commands, supply fan and temperature instruments](assets/ahu304.svg)

AHU-304 has a dedicated outdoor-air temperature point downstream of the steam coil. Its placement matters when interpreting mixed-air temperature during heating. [View all four equipment graphics](docs/graphic-gallery.md).

## Worked trend studies

Follow the [HX-404 startup decision diagram, DA level alarm timeline and AHU-304 restart investigation](docs/trend-studies.md). Each study identifies the traces to align and the condition that starts or clears the timer.

## Use the dashboard example

[Open the nine-view Lovelace YAML](examples/operator-views.yaml). It uses built-in cards with the installation's entity IDs. The views cover three AHUs, one RTU, three heat exchangers, the DA tank and exterior lighting. The [operator guide](docs/operator-views.md) describes the original building navigation and how to preview the compact example. History cards use Home Assistant Recorder data.

The engineering notes describe the configuration reviewed on November 28, 2026. Examples and commissioning worksheets contain no field test results.
