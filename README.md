<div align="center">

<!-- Language Switcher -->
<p align="right">
  <strong>English</strong> | <a href="README.ru.md">Русский</a>
</p>

# PACS Orbyte System

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"></a>
  <a href="https://en.wikipedia.org/wiki/C++"><img src="https://img.shields.io/badge/C%20%2F%20C++-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C/C++"></a>
  <a href="https://en.wikipedia.org/wiki/Bare-metal_programming"><img src="https://img.shields.io/badge/Bare_Metal-991B1B?style=for-the-badge&logo=cpu&logoColor=white" alt="Bare Metal"></a>
  <a href="https://en.wikipedia.org/wiki/Printed_circuit_board"><img src="https://img.shields.io/badge/PCB_Design-166534?style=for-the-badge&logo=probot&logoColor=white" alt="PCB Design"></a>
  <a href="https://en.wikipedia.org/wiki/RS-485"><img src="https://img.shields.io/badge/RS--485-475569?style=for-the-badge" alt="RS-485"></a>
  <a href="https://en.wikipedia.org/wiki/Ethernet"><img src="https://img.shields.io/badge/Ethernet-0284C7?style=for-the-badge" alt="Ethernet"></a>
  <a href="https://en.wikipedia.org/wiki/Computer_vision"><img src="https://img.shields.io/badge/Computer_Vision-7C3AED?style=for-the-badge&logo=opencv&logoColor=white" alt="Computer Vision"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-334155?style=for-the-badge" alt="License"></a>
</p>

<p align="center">
  <a href="#project-components">Components</a> •
  <a href="#overview">Overview</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#system-workflow">Workflow</a> •
  <a href="#branch-20-in-development">Branch 2.0</a> •
  <a href="#license">License</a>
</p>

</div>

**PACS Orbyte System** is an open-source hardware and software **Physical Access Control System (PACS)** pet project featuring multimodal verification (face recognition, QR codes, and RFID).

> **Project status:** This public repository tracks the **MVP** branch. The production branch (**2.0**) differs significantly in architecture and tech stack, is currently in active development, and is not yet publicly available.

The project is split into independent repositories by area of responsibility. This repository serves as the umbrella overview — detailed technical documentation, protocols, source code, and build instructions live inside the respective component repositories.

---

## Project Components

| Component | Stack | Role | Repository |
| :--- | :--- | :--- | :--- |
| **Orbyte System** *(current)* | — | Umbrella repository and high-level documentation | [`orbyte-system`](https://github.com/BOD1KK/orbyte-server-app) |
| **Orbyte Server** | Python, FastAPI, Flask, Socket.IO, SQLite, ONNX, OpenCV | Central server, CV service, API, web portal, analytics, and device orchestration | [`orbyte-server`](https://github.com/BOD1KK/orbyte-server) |
| **Orbyte Gateway** | Bare-metal STM32, C, UDP/IP, RS-485 | Protocol-aware `Binary UDP/IP ↔ Binary RS-485` gateway with telemetry | [`orbyte-gateway`](https://github.com/BOD1KK/AcuLiteV1_firmware) |
| **Orbyte Turnstile** | RTOS ESP32-C6, C/C++, RS-485 | Turnstile demo stand firmware (with built-in RFID reader) | [`orbyte-turnstile`](https://github.com/BOD1KK/pacs_orbyte_turnslite_firmware) |
| **Orbyte Client** | Python, PyQt6, REST, WebSocket (Socket.IO) | Cross-platform desktop workstation for security posts | [`orbyte-client`](https://github.com/BOD1KK/orbyte-client) |

---

## Overview

The system combines backend orchestration, a web portal, a desktop operator client, and custom embedded hardware:

* **Multimodal Verification:** supports access via face recognition (with anti-spoofing), dynamic QR codes, and RFID tags.
* **Web Portal:** 3 access levels (admin, teacher, student), group and schedule management, attendance analytics, automated PDF reports, and a mobile QR pass.
* **Security Post Workstation:** real-time checkpoint monitoring, live RTSP video feed, channel telemetry, and manual turnstile control.
* **Hardware Layer:** custom STM32 gateway (`UDP/IP ↔ RS-485`) and an ESP32-C6 turnstile demo stand equipped with an RFID reader, solenoid lock, Hall effect sensor, presence sensor, and LED indicators.

---

## Architecture

```mermaid
flowchart LR
    subgraph Hardware ["Hardware"]
        CAM["RTSP IP-cameras"]
        HUB["Gateway (STM32)"]
        TURN["Turnstiles (ESP32-C6)"]
    end

    subgraph Core ["Main Server"]
        API["Main server app"]
        MC["CV-service"]
    end

    subgraph Clients ["Clients"]
        US["Users (Web)"]
        USS["Security (Desktop App)"]
    end

    API <--> |"HTTP(S)"| MC
    US <--> |"HTTP(S)"| API
    USS <--> |"REST / WebSocket (Socket.IO)"| API
    API <--> |"binary UDP/IP"| HUB
    HUB <--> |"binary RS-485"| TURN
    CAM --> |"RTSP"| USS
    CAM --> |"RTSP"| API
```

### System Workflow

1. **Trigger:** the turnstile registers an event — either an RFID tag is presented or the presence sensor triggers camera-frame verification (face or QR code).
2. **Transport:** the turnstile controller transmits the event over RS-485 to the STM32 gateway, which forwards it to the server via UDP.
3. **Verification:** the server validates access rights (via RFID, QR token, or by querying the CV service with an RTSP camera frame) and makes an access decision.
4. **Execution & Audit:** on approval, an unlock command is sent to the turnstile, and once passage is confirmed (or times out) the event is logged in the database; passage decisions (granted or denied) and live telemetry are displayed in the security workstation.

---

## Branch 2.0 (In Development)

The current branch (MVP) was built as a hands-on learning project to prototype the system's core nodes. It uses a centralized architecture where the server handles business logic, hardware control, and biometric inference simultaneously — creating a Single Point of Failure (SPOF) and complicating scalability.

Because restructuring that architecture via incremental refactoring is impractical, **Branch 2.0 (production)** is being developed in parallel around revised design principles:

* **Decentralization:** access decisions move down to the edge controllers. The server handles configuration, data synchronization, and audit logging, so its downtime no longer stops checkpoints from operating.
* **Industry Protocols:** migrating from custom framing to **OSDP** (over RS-485), with optional **Wiegand** support for compatibility with third-party hardware.
* **Edge Verification (NPU):** offloading face recognition from the central server to dedicated local nodes with built-in NPUs (e.g., **Rockchip** SoCs).
* **Reproducible Open Hardware:** redesigning readers and actuators so anyone can build them by sending published production files (Gerber, BOM) and documentation straight to a fab. A modular device lineup is planned (RFID reader, face verification module, controllers, and actuators) for flexible checkpoint configurations.

---

## License

The project source code is distributed under the **MIT License** (see [`LICENSE`](LICENSE)).

> **Third-party notice:** The MIT License applies to the Orbyte source code. Pretrained neural network weights and certain third-party dependencies (notably **PyQt6**, licensed under GPL v3) remain subject to their respective owners' licenses — see individual component repositories for details.
