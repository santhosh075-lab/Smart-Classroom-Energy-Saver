# Smart Classroom Energy Saver Using Arduino UNO

<p align="center">
  <strong>FUSION 2026 · 24-Hours Hardware Hackathon</strong><br/>
  Theme 1 – Smart Campus and Buildings
</p>

A hardware-based prototype that aims to reduce avoidable electricity consumption by automatically controlling classroom lights and fans according to human-presence detection.

## Project at a glance

| Item | Details |
|---|---|
| Project | Smart Classroom Energy Saver Using Human Presence Detection |
| Problem statement | SC01 – Lights and fans run in empty classrooms |
| Hackathon | FUSION 2026 – 24-Hours Hardware Hackathon |
| Event dates | 04–05 December 2026 |
| Institution | KPR Institute of Engineering and Technology (Autonomous) |
| Team | VICTORA |
| Controller | Arduino UNO |
| Prototype scope | Single classroom; non-zone-wise control |

## Problem

Classroom lights and fans may remain switched on after occupants leave. Manual switching can lead to unnecessary electricity use and avoidable operating costs.

## Proposed solution

The prototype uses an Arduino UNO to process input from a human-presence sensing unit. A relay module is used to control connected demonstration loads. An LDR may be used to check ambient brightness so that lighting is not switched on unnecessarily when natural light is sufficient.

The current design is a **single-room, non-zone-wise prototype**. It is not presented as a fully installed building-control system.

## Working principle

1. The presence sensor monitors the classroom area.
2. The Arduino UNO reads the sensor signal.
3. When presence is detected, the controller activates the connected demonstration loads through the relay module.
4. When the area remains unoccupied for the configured delay, the controller switches the loads off.
5. The LDR input can help determine whether additional lighting is needed.

## Hardware mentioned in the project report

- Arduino UNO
- HLK-LD2410B mmWave human-presence sensor
- Light Dependent Resistor (LDR)
- Relay module
- Demonstration LED light / DC load
- Demonstration DC fan
- Suitable power supply, jumper wires and prototyping accessories

**Important:** Verify this list against the final assembled prototype before claiming every item was used. Refer to the report's appendix to complete actual pin numbers, calibrated thresholds and final test observations.

## Repository structure

```text
Smart-Classroom-Energy-Saver/
├── README.md
├── docs/
│   └── README.md
├── images/
│   └── README.md
├── circuit-diagram/
│   └── README.md
├── components/
│   └── README.md
└── source-code/
    └── README.md
```

## Project documentation and media

- **Project report:** Add the final PDF in `docs/`.
- **Hackathon certificate:** Add the original certificate image/PDF in `docs/certificate/`.
- **Prototype photographs and project showcase:** Add original images in `images/`.
- **Circuit and block diagrams:** Add the verified diagrams in `circuit-diagram/`.
- **Firmware:** Add the final Arduino sketch (`.ino`) in `source-code/`.

See the README files inside each folder for suggested filenames and contents.

## Team – VICTORA

- **Team Leader:** Rithanya M – AIML Department
- **Santhosh S** – AIML Department
- **Kamal Anand R** – ECE Department
- **Rohith S R** – CSE Department
- **Deepshika M A** – CSE Department

Institution: KPR Institute of Engineering and Technology (Autonomous)

## Current status and validation

This repository documents the project concept and report. Before presenting measured performance, add:
- Final circuit diagram and actual Arduino UNO pin mapping.
- Final source code and sensor configuration.
- Prototype photographs.
- Test cases and observed results.
- Measured energy-consumption comparison, if testing has been completed.

No fixed energy-saving percentage is claimed. Actual savings must be established through measurement.

## Future scope

- Add energy-measurement hardware and usage logging.
- Introduce optional wireless monitoring.
- Extend the concept to multiple classrooms.
- Explore zone-wise control in a future version.
- Improve sensor calibration and enclosure safety.

## Event

FUSION 2026 – 24-Hours Hardware Hackathon  
04–05 December 2026  
KPR Institute of Engineering and Technology (Autonomous)

## License

For educational and academic project documentation. Add a formal open-source license if you intend to permit reuse and redistribution.
