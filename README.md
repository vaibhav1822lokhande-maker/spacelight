<p align="center">
  <img src="presentation/assets/smart_satellite.png" width="400" alt="NexGen SmartSat">
</p>

<h1 align="center">🛰️ NexGen SmartSat</h1>
<h3 align="center">Next-Generation Autonomous Smart Satellite Platform</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Research%20Phase-blue?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Hackathon-Space%20Research%202026-purple?style=for-the-badge" alt="Hackathon">
</p>

---

## 🚀 Overview

**NexGen SmartSat** is a next-generation autonomous satellite platform featuring hybrid radio-optical communication, AI-driven operations, advanced thermal management, modular internal systems, and autonomous diagnostics/repair capabilities.

This project was developed for the **Space Research Hackathon 2026**.

## 🏗️ Core Architecture

| Module | Description | Key Technologies |
|--------|-------------|-----------------|
| 📡 **Communication** | Hybrid radio + optical laser link with AI-controlled switching | CCSDS, Laser Comm, SDR |
| 🧠 **AI Core** | Autonomous task management, data prioritization, fault detection | TensorFlow Lite, Edge TPU |
| 🌡️ **Thermal** | Heat pipes, phase-change materials, adaptive radiator panels | PCM, Graphene, PID Control |
| ⚡ **Power** | Solar arrays, battery systems, nuclear backup (future) | GaAs Cells, Li-Ion, MPPT |
| 🔧 **Repair** | Micro-robotic systems, self-diagnostic sensors | ROS2, Sensor Fusion |
| 🔭 **Payload** | Telescope, Earth observation, scientific instruments | Multi-spectrum Imaging |

## 📁 Repository Structure

```
nexgen-smart-satellite/
├── README.md
├── LICENSE
├── presentation/          # Hackathon presentation (HTML)
│   ├── index.html
│   ├── styles.css
│   └── assets/            # Space-themed images
├── docs/                  # Technical documentation
│   ├── architecture.md
│   ├── modules.md
│   └── images/
├── hardware/              # PCB/CAD documentation
│   └── README.md
├── src/
│   ├── ai-core/           # AI autonomy engine
│   ├── thermal-sim/       # Thermal simulation
│   └── comm-module/       # Communication protocol
└── .gitignore
```

## 🖥️ View Presentation

Open `presentation/index.html` in any modern browser.

**Controls:**
- `→` / `Space` — Next slide
- `←` — Previous slide
- `F` — Toggle fullscreen
- Touch swipe on mobile

## 🔬 Key Innovations

1. **Hybrid Communication** — AI dynamically switches between radio backup and laser primary based on atmospheric conditions, data priority, and power budget
2. **Onboard AI** — Edge ML processors handle image analysis, anomaly detection, cloud filtering, and autonomous mission scheduling
3. **Smart Thermal** — Phase-change materials buffer temperature swings while AI-controlled radiators optimize heat dissipation
4. **Modular Design** — Isolated subsystems with hot-swap capability for fault tolerance
5. **Self-Repair** — Micro-robotic systems with self-diagnostic sensors for autonomous maintenance

## 🛠️ Tech Stack

- **Languages:** Python, C++
- **AI/ML:** TensorFlow Lite, Edge TPU
- **RTOS:** FreeRTOS
- **Robotics:** ROS2
- **Simulation:** MATLAB/Simulink, STK
- **Hardware:** NVIDIA Jetson, Xilinx FPGA
- **PCB Design:** KiCad
- **CAD:** SolidWorks

## 📋 Feasibility

| Technology | Status | Reference |
|-----------|--------|-----------|
| Laser Communication | ✅ Proven | NASA LCRD, ESA EDRS |
| Edge AI in Space | ✅ Proven | Intel Movidius on ISS |
| Phase-Change Materials | ✅ Active Research | ESA thermal studies |
| Modular Spacecraft | ✅ Proven | ESA OPS-SAT, DARPA Blackjack |
| Micro-Robotics | 🔄 Development | DARPA RSGS program |

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

<p align="center">Built with 🚀 for Space Research Hackathon 2026</p>
