# AI Hardware Prototyping & PCB Assembly Projects

> Hardware bring-up, PCB assembly, embedded systems integration, and rapid prototyping —  
> SDSU IoT Laboratory & TIF Labs Pvt. Ltd.

---

## Overview

A collection of hands-on hardware engineering projects covering PCB assembly, hand soldering, AI hardware bring-up, embedded systems integration, wireless module testing, and SLA rapid prototyping. Work spans SDSU IoT Laboratory (AI inference hardware) and TIF Labs (IoT embedded systems internship).

---

## Projects

---

### 1. AI Inference Hardware Prototype
**SDSU IoT Laboratory — Sep 2025 to Present**

PCB assembly and bring-up for an AI inference hardware platform with Jetson-adjacent AI compute integration.

**What was built:**
- Performed hand soldering and PCB assembly for AI inference embedded hardware
- Integrated Jetson-style AI compute module onto carrier board
- Assembled SLA-printed enclosures documented with SolidWorks CAD
- Developed Python scripts for automated test data collection

**Validation performed:**

| Test | Result |
|------|--------|
| Power draw measurement | ✅ Within spec |
| Thermal check | ✅ Passed |
| Connectivity verification | ✅ All interfaces verified |
| Functional testing | ✅ Complete |

**Tools used:** Hand soldering iron, multimeter, oscilloscope, SLA 3D printer, SolidWorks, Python

---

### 2. RISC-V Embedded Systems Prototype
**SDSU IoT Laboratory**

Full hardware bring-up cycle for a RISC-V embedded systems board.

**What was built:**
- PCB assembly and hand soldering for RISC-V embedded hardware
- Complete rapid prototyping cycles from bare board to functional system
- Mechanical enclosure design and fabrication via SLA printing
- CAD/SolidWorks assembly documentation

**Bring-up checklist executed:**

```
[ ✅ ] Visual inspection — solder bridges, component orientation
[ ✅ ] Continuity check — no VIN/GND shorts
[ ✅ ] Power rail verification — all rails within spec
[ ✅ ] Oscilloscope ripple check — < 50 mV on main rail
[ ✅ ] Thermal check under load
[ ✅ ] Connectivity verification — all interfaces
[ ✅ ] Functional test — system operational
```

**Tools used:** Oscilloscope, multimeter, hand soldering, SLA printer, SolidWorks

---

### 3. WiFi/BLE AI Hardware Assembly
**SDSU IoT Laboratory**

Wireless embedded systems integration for an AI-adjacent hardware platform.

**What was built:**
- Hand soldering and PCB assembly for WiFi/BLE AI embedded system
- USB-C power delivery integration and verification
- Power supply and heatsink assembly
- SLA rapid prototyping enclosure iterations

**Interfaces integrated and verified:**

| Interface | Status |
|-----------|--------|
| WiFi module | ✅ Connected and verified |
| BLE module | ✅ Connected and verified |
| USB-C power | ✅ Verified |
| Heatsinks | ✅ Fitted and thermally validated |
| Mechanical enclosure | ✅ SLA printed and assembled |

**Tools used:** Hand soldering, power tools, SLA printer, multimeter

---

### 4. IoT Sensor Prototype
**SDSU IoT Laboratory**

IoT sensor hardware prototype with custom SLA enclosures and full embedded systems integration.

**What was built:**
- Hand soldering and PCB assembly for IoT embedded system
- Custom SLA-printed enclosures designed and iterated
- CAD/SolidWorks documentation of all assemblies
- Integration of WiFi/BLE modules, USB-C, power supplies, heatsinks, and fans

**System integration verified:**

```
Sensor Node Architecture:
┌─────────────────────────────────┐
│       IoT Sensor Board          │
│                                 │
│  WiFi/BLE ──► Wireless stack    │
│  USB-C     ──► Power delivery   │
│  Heatsink  ──► Thermal mgmt     │
│  Fan       ──► Active cooling   │
│  GPIO      ──► Sensor inputs    │
└─────────────────────────────────┘
         │
   SLA Enclosure
   (custom designed)
```

**Tools used:** Hand soldering, SLA printer, SolidWorks CAD, multimeter, power tools

---

### 5. Power Electronics PCB Assembly
**Pegasus Racing FSAE / TIF Labs**

Power electronics hardware for FSAE vehicle and IoT embedded systems.

**Key result:** Reduced on-chip power from **15.2 W → 89 mW (99.4% reduction)** through constraint-driven optimization and rapid prototyping iteration.

**What was done:**
- PCB assembly and hand soldering for power electronics hardware
- Thermal troubleshooting and power draw measurement
- SolidWorks CAD assembly documentation
- Rapid prototyping iteration cycles with design feedback loops

| Metric | Before | After |
|--------|--------|-------|
| Total power | 15.2 W | **89 mW** |
| Reduction | — | **99.4%** |

---

## Skills Demonstrated Across All Projects

### Assembly & Fabrication
- Hand soldering (through-hole and SMD components)
- PCB assembly and bring-up
- Component and connector assembly
- Mechanical assembly with screws, fasteners, and power tools
- Cable routing and wiring harness management

### Testing & Validation
- Power draw measurement (multimeter, current probes)
- Thermal validation (thermal camera, thermocouple)
- Oscilloscope signal integrity checks
- Connectivity and functional verification
- Logic analyzer debugging

### Rapid Prototyping
- SLA 3D printing for custom enclosures
- CAD design and documentation (SolidWorks)
- Iterative prototype refinement with design feedback
- Component inventory management

### Embedded Systems
- WiFi/BLE module integration
- USB-C power delivery
- Heatsink and fan assembly
- NVIDIA Jetson-adjacent AI hardware bring-up
- Python test automation scripts

---

## Lab Environment

**SDSU IoT Laboratory** — San Diego State University  
Role: AI Hardware Prototyping and Assembly Researcher (Sep 2025 – Present)

**TIF Labs Pvt. Ltd.** — Bengaluru, India  
Role: Embedded Systems Hardware Intern (Jan 2024 – Jun 2024)

**Pegasus Racing (FSAE)** — PSG College of Technology  
Role: Electrical and Electronics Engineer (Jun 2022 – Dec 2024)

---

## Author

**Vishnukumar Varatharaja Perumal**  
MS Computer Engineering — San Diego State University (May 2027)  
ASIC Design Researcher — SDSU IoT Laboratory  
[linkedin.com/in/vishnukumarraj](https://linkedin.com/in/vishnukumarraj) · vishnukumarraj414@gmail.com
