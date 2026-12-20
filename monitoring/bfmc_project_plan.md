# Project Plan — Bosch Future Mobility Challenge (BFMC)

## 1. Project Overview
This project develops an autonomous 1:10 scale vehicle for the Bosch Future Mobility Challenge (BFMC) using a **modified Donkey Car platform**. The system extends the baseline Donkey Car AI driving model with additional perception and behavioral capabilities tailored for BFMC track elements: **dotted-line/lane & car recognition**, **pedestrian recognition**, **traffic sign recognition**, and **specialized roundabout navigation**. Future hardware iterations will integrate **LiDAR** to support automated parking and enhanced obstacle avoidance.

## 2. Milestones & Timeline

| Phase | Target Window | Key Deliverables | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1: Foundation & Setup** | Dec 2026 – Jan 2027 | Hardware assembly, base Donkey Car setup on Raspberry Pi 5 & STM32 NUCLEO-F401RE, UART binary protocol & heartbeat failsafe, initial repository structure. | In Progress |
| **Phase 2: Core AI Driving & Lane Following** | Jan – Feb 2027 | Data collection, training the modified Donkey Car AI model for solid and dotted lane following, baseline driving & steering control on track. | Planned |
| **Phase 3: Object & Sign Recognition** | Feb – Mar 2027 | Dataset collection/labeling, lightweight AI inference models for pedestrians, traffic signs, and dotted-lane/vehicle detection; integration into state machine. | Planned |
| **Phase 4: Roundabout & Complex Maneuvers** | Mar – Apr 2027 | Roundabout entry/exit logic, yield/priority handling, speed profiling, and intersection navigation tuning. | Planned |
| **Phase 5: Optional LiDAR & Parking** | Apr 2027 | LiDAR integration for spatial mapping, parallel/perpendicular parking routines, and enhanced dynamic obstacle avoidance. | Future / Optional |
| **Phase 6: Testing, Integration & Competition** | Apr – May 2027 | End-to-end stress testing, edge-case tuning, code freeze, documentation finalization, and BFMC track runs. | Planned |

## 3. Role Division & Workflow
* **Embedded Firmware & Low-Level Control:** STM32 NUCLEO-F401RE firmware (motor/steering actuation, PID control, binary XOR-checksum UART parsing, safety heartbeat).
* **High-Level Brain & AI Perception:** Raspberry Pi 5 software (modified Donkey Car AI pipeline, sign/pedestrian/car recognition, state machine, roundabout logic).
* **Hardware, Mechanical & Electrical Integration:** Chassis assembly, sensor mounts (camera, future LiDAR), power distribution, and wiring validation.
* **Version Control & Collaboration:** Git/GitHub workflow with feature branches, pull requests before merging to `main`, and regular progress updates in `monitoring/`.

## 4. Risk Management & Mitigation
* **Compute Latency on Raspberry Pi 5:** Running multiple AI models simultaneously may drop FPS. *Mitigation:* Use quantized/lightweight models (e.g., TensorFlow Lite / ONNX) and decouple inference threads from control loops.
* **Lighting & Track Glare Variability:** Overhead lighting affects camera-based AI inference. *Mitigation:* Include diverse lighting conditions and data augmentation during model training.
* **Serial Communication Dropouts:** Corrupted UART packets could cause erratic steering. *Mitigation:* Use fixed-structure binary packets with XOR checksums and an embedded watchdog/heartbeat failsafe that stops the vehicle on timeout.
* **Scope Creep (LiDAR / Parking):** Late hardware additions could destabilize core driving. *Mitigation:* Keep LiDAR strictly decoupled as a Phase 5 plug-in module once core track driving is stable.