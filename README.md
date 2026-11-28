# Building Automation & Controls Engineering — Projects

A portfolio of commercial HVAC controls, building automation integration, operator dashboards and field diagnostics.

**Core skills:** BACnet/IP & MS/TP · Modbus TCP/RTU · Home Assistant · TEMCO T3 / T3000 ·
ESPHome / ESP32 · Mitsubishi FX3U / GX Works2 · HVAC sequences of operation ·
Fault detection and diagnostics · Commissioning · Python automation · SVG / HMI design

## 1. HA BMS — Commercial HVAC Monitoring and Controls

Home Assistant provides supervisory dashboards for commercial HVAC equipment. The project brings together
field controller integration, equipment status, alarms and historical trends so operators can troubleshoot
systems from a single interface.

- **Controller integration** — TEMCO T3 / T3000 experience and integration over BACnet and Modbus.
- **Operator dashboards** — equipment status, interactive SVG graphics, trends and alarm history.
- **Field diagnostics** — compare operator commands with observed feedback and use trends to investigate
  equipment behavior.
- **Commissioning support** — verify point mappings, review sequences and document functional test results.

### Controls and operator workflow

| Area | Work covered |
| --- | --- |
| Field integration | Connect HVAC devices through standard building automation protocols and make their status available to operators. |
| Operator interface | Provide an overview for daily checks and dedicated views for air handling, heating and central plant equipment. |
| Troubleshooting | Compare equipment commands with feedback and use historical trends to investigate abnormal behavior. |
| Commissioning | Review sequences, check point behavior and document functional test results and open items. |

The portfolio covers controller integration, operator graphics and field verification. It uses a general project
description and omits site-specific configuration.

## 2. Related open-source project — BAS Wire Sheet for TEMCO

[BAS Wire Sheet for TEMCO](https://github.com/controlauto/bas-wiresheet) is a standalone Home Assistant integration
for TEMCO T3 controllers. Its public repository includes visual wire sheets, logic simulation, live point inspection
and T3000 Control Basic tooling.

## 3. ESPHome / ESP32 field controllers

Embedded HVAC controls projects covering air-handler and heat-exchanger applications.

## 4. Mitsubishi FX3U pump station simulator

A separate ESP32 bench project for testing ladder logic and HMI screens before deployment.

## 5. Dashboard development and validation

Dashboard generation in Python and JavaScript, offline rendering tests and staged validation before deployment.

## 6. Operations tooling

Read-only diagnostics, configuration review and technical work-order documentation.

## 7. Infrastructure
- Proxmox VE homelab: Home Assistant VM, LXC services, Frigate NVR, Tailscale remote access.

## 8. Weather forecasting dashboard (MQTT + ML) — [`weather-mqtt-forecast/`](weather-mqtt-forecast/)
- Subscribes to a Home Assistant weather topic over MQTT and logs temperature, dew point, humidity,
  wind, pressure and UV index (~25k samples).
- Two scikit-learn **Random Forest** models predict temperature **+1 h and +3 h** ahead from current
  conditions plus time features. Training notebooks compare them against a decision tree.
- **Streamlit** dashboard: real vs. predicted temperature, related variables, date-range filter and data table.
- Connection settings are read from environment variables; no credentials in the repository.

---

### Engineering principles
Read-only by default · verify feedback vs. command · never bypass safeties or interlocks ·
back up before every change · document what changed and how it was verified.
