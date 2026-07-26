# C4002 mmWave Presence Sensor — Benchmark & Deployment

Measured performance characterization of the DFRobot C4002 24GHz FMCW mmWave
presence sensor, plus a privacy-preserving multi-room deployment in Home Assistant.

## Why

Existing write-ups on this sensor are qualitative — "presence detected, light
turned on." None report how reliable it actually is. This project publishes
numbers instead: false-positive rates, detection and clear-out latency, and
real-world failure modes.

## Method

The sensor is logged alongside a conventional PIR, with ground truth supplied by
a Raspberry Pi Zero 2W and a Sony IMX500 AI camera acting as an automated
labeller. Inference runs on-sensor and only a boolean presence flag is stored —
no images are ever written to disk, so the methodology is itself
privacy-preserving.

Test scenarios: seated-still, sleeping, empty room with running fan and moving
curtains, pet-only, and through-wall triggering from an adjacent room. Each is
repeated across sensitivity settings, mounting heights and angles. A controlled
before/after test quantifies the sensor's Auto Environment Calibration feature.

## Planned contents

- `firmware/` — raw-telemetry logger (Arduino, DFRobot_C4002 → MQTT) and ESPHome configs
- `homeassistant/` — drop-in package: automations, dashboard, blueprints
- `data/` — complete benchmark dataset (CSV)
- `analysis/` — Jupyter notebooks, plots
- `docs/` — placement and tuning guide, architecture diagrams

## Hardware

DFRobot C4002 (SEN0691) · FireBeetle 2 ESP32-C6 · Seeed XIAO ESP32-C3 ·
Raspberry Pi Zero 2W + Sony IMX500 · PIR reference sensor

## Status

Sensors on order — work begins on arrival. Structure and methodology are final.

## License

MIT
