<div align="center">
  <img src="./assets/neon-engineering-header.svg" alt="Alejandro Sousa engineering portfolio, with a neon city skyline and circuit-board traces" width="100%" />
  <br/>
  <img src="https://raw.githubusercontent.com/alx-sousa/alx-sousa/7514df282d9fc383825d8c9eb159959265f6c831/assets/system-status.gif" alt="Animated systems active indicator" width="180" />
  <h2>MECHATRONICS ENGINEER · EMBEDDED SYSTEMS · PCB DESIGN</h2>
  <p>Hardware thinking. Firmware execution. Systems that can be tested.</p>
  <p>
    <img src="https://img.shields.io/badge/C%2B%2B-embedded-0B2432?style=flat-square&logo=cplusplus&logoColor=8DEBFA" alt="C++" />
    <img src="https://img.shields.io/badge/ESP32-wireless%20systems-0B2432?style=flat-square&logo=espressif&logoColor=8DEBFA" alt="ESP32" />
    <img src="https://img.shields.io/badge/EasyEDA%20Pro-PCB%20design-0B2432?style=flat-square&logoColor=8DEBFA" alt="EasyEDA Pro" />
    <img src="https://img.shields.io/badge/Fusion%20360-mechanical%20CAD-0B2432?style=flat-square&logo=autodesk&logoColor=8DEBFA" alt="Fusion 360" />
    <img src="https://img.shields.io/badge/Git-version%20control-0B2432?style=flat-square&logo=git&logoColor=8DEBFA" alt="Git" />
  </p>
</div>

---

## 01 / Profile

I am a mechatronics engineer working at the boundary between **electronics, embedded firmware and mechanical integration**. I develop systems from requirements and architecture through component selection, schematic and PCB design, firmware integration, debugging, and documented validation.

My work includes wireless monitoring, ESP32-based systems, custom electronics, power management, sensor interfaces, motor control and PLC automation.

**Current direction:** embedded systems, electronics and PCB design, hardware–firmware integration, and test and validation.

I am seeking an early-career engineering role where I can contribute to real hardware while continuing to deepen my technical skills.

## 02 / Featured systems

### P1 Rev B · Commercial Refrigeration Monitor

A product-oriented retrofit monitoring platform developed around a real pilot need in a commercial refrigeration environment. It is designed to observe temperature, door state, power/battery condition and local events without taking control of the refrigerator or compressor.

**My contribution**
- System architecture and component selection.
- Schematic capture and four-layer PCB design in EasyEDA Pro.
- Power, sensing and interface integration.
- Preliminary mechanical integration in Fusion 360.
- Engineering calculations and a structured pre-fabrication validation plan.

**Architecture highlights**
- ESP32-C6 embedded core.
- BQ25186 LiPo charger and power path.
- TPS63802 buck-boost logic rail.
- External DS18B20 temperature probe and low-power Hall sensing.
- RTC-backed timestamps, switched loads, 1.69-inch IPS display and local buzzer.
- Dedicated ground and power distribution layers.

**Status:** Rev B architecture, schematic and four-layer PCB have reached the current pre-fabrication design milestone. Manufacturing review, first build, electrical bring-up, firmware, monitoring software, final enclosure and field validation remain pending.

<p align="center">
  <img src="https://raw.githubusercontent.com/alx-sousa/P1-Refrigeration-Monitor/main/docs/images/p1_revB_fusion_hero_iso.png" width="560" alt="P1 Rev B conceptual PCB and display integration, before fabrication" />
</p>
<p align="center"><sub>Design-stage visualization · fabrication and validation pending</sub></p>

[Repository](https://github.com/alx-sousa/P1-Refrigeration-Monitor) · [Architecture](https://github.com/alx-sousa/P1-Refrigeration-Monitor/blob/main/docs/architecture.md) · [Validation plan](https://github.com/alx-sousa/P1-Refrigeration-Monitor/blob/main/docs/validation-plan.md)

### Autonomous IoT Monitoring · Wireless proximity alerts

A wireless proximity-monitoring and local-alert system developed in response to a technical request from the DTI department of Hospital General Dr. Desiderio G. Rosado Carbajal in Comalcalco, Mexico.

**My contribution:** project coordination, C++ firmware for ESP32-C6 nodes, electronics integration, functional testing and technical documentation within the project team. After delivery, I continued the receiver redesign independently.

**System decisions**
- Wearable, area and exit nodes communicate through ESP-NOW.
- Each receiver evaluates RSSI locally using an exponential moving average (EMA) and hysteresis.
- Local alarms do not depend on cloud telemetry.
- RSSI is used for proximity decisions, not as an exact distance measurement.

**V1 status:** built, evaluated and delivered to the hospital by the team. Historical aggregate test results and their limitations are documented in the repository; raw trial datasets are not published.

**REV 2.0 status:** custom two-layer receiver PCB and enclosure CAD developed around a removable XIAO ESP32-S3 and external PN532 reader. Fabrication, firmware porting and physical validation remain pending; component matching must be closed before assembly.

<p align="center">
  <img src="https://raw.githubusercontent.com/alx-sousa/Autonomous-IoT-Monitoring/main/docs/images/rev2/rev2-final-enclosure-cad.png" width="520" alt="REV 2.0 receiver enclosure CAD, with physical fabrication pending" />
</p>
<p align="center"><sub>REV 2.0 enclosure CAD · design-stage visualization</sub></p>

[Repository](https://github.com/alx-sousa/Autonomous-IoT-Monitoring) · [V1 evaluation](https://github.com/alx-sousa/Autonomous-IoT-Monitoring/blob/main/docs/testing.md) · [Validation status](https://github.com/alx-sousa/Autonomous-IoT-Monitoring/blob/main/docs/validation.md)

The repository includes block-level firmware documentation and sanitized historical V1 source snapshots for technical review; deployment-specific configuration remains private.

### Additional hardware work

The [PCB Hardware Portfolio](https://github.com/alx-sousa/PCB-Hardware-Portfolio) contains a visual index of additional board designs, including the **DC Motor Controller with Encoder · REV A**. It documents earlier work with motor-drive electronics and encoder feedback. P1 Rev B is the stronger representation of my current component-level PCB design work.

## 03 / Engineering toolkit

| Domain | Tools and project experience |
|---|---|
| Embedded firmware | C/C++, Arduino framework, ESP32-C6, ESP32-S3, non-blocking and state-based logic |
| Interfaces and connectivity | GPIO, UART, I²C, SPI, ESP-NOW, Wi-Fi, BLE and RFID integration; depth varies by project |
| Electronics and PCB | EasyEDA Pro, schematic capture, two- and four-layer PCB layout, component selection, DRC, grounding, power management and interface protection |
| Hardware–firmware integration | Sensors, displays, local alarms, LiPo-powered nodes, USB service/programming and peripheral interfaces |
| Testing and documentation | Functional evaluation, debugging, test-result interpretation, validation planning and structured board bring-up procedures |
| Automation and control | Siemens S7-1200/S7-300, TIA Portal, STEP 7, Ladder, PID Compact, Factory I/O, instrumentation and pneumatics |
| Mechanical integration | Fusion 360 and SolidWorks for enclosure and assembly design |
| Development tools | Git, GitHub, Arduino IDE, VS Code and Cursor; basic Python and MATLAB |

## 04 / Engineering method

I aim to make designs **functional, verifiable, manufacturable and maintainable**, not merely visually complete.

1. Define requirements, operating conditions and failure modes.
2. Establish the system architecture and interfaces between blocks.
3. Select components from datasheets, reference designs and electrical constraints.
4. Develop schematics, PCB layout and mechanical integration.
5. Define inspection, bring-up and validation evidence before claiming a design is complete.

I distinguish design-stage work from simulation, ERC/DRC, DFM, fabrication, laboratory testing and demonstrated field operation. A completed PCB layout is not proof of a validated product.

## 05 / Earlier automation and robotics work

Academic and personal projects also include PLC-based tank-level control, PI/PID ball-position control, conveyor and pneumatic sequencing, stepper positioning, a servo-driven robotic arm, and mobile robots for maze navigation, line following and mini sumo.

These projects established my foundation in sensors, actuators, feedback control and system integration. They are earlier engineering work; detailed public case studies are not yet available.

## 06 / Current learning path

My next technical progression is toward protected 24 V digital I/O, industrial remote I/O and communications, followed by CAN nodes and automated hardware testing.

Longer-term learning goals include Python-based test tooling, Linux/SocketCAN and hardware-in-the-loop (HIL) test benches. These are **future development areas**, not completed projects or established competencies.

---

<div align="center">
  <p><b>BUILD · MEASURE · VERIFY · ITERATE</b></p>
  <p>Open to early-career opportunities in embedded systems, electronics, PCB design, hardware–firmware integration, and test and validation.</p>
  <a href="https://github.com/alx-sousa">GitHub profile</a>
</div>
