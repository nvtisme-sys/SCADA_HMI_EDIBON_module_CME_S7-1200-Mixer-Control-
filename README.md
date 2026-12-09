# SCADA_HMI_EDIBON_module_CME_S7-1200-Mixer-Control-
Industrial mixer control and SCADA system using Siemens S7-1200, TIA Portal V16, WinCC RT Advanced, and KTP400 Basic HMI on the EDIBON PLCE-SIE/CME training platform.

# SCADA-Based Industrial Mixer Control System

![PLC](https://img.shields.io/badge/PLC-Siemens%20S7--1200-009999)
![TIA Portal](https://img.shields.io/badge/TIA%20Portal-V16-blue)
![WinCC](https://img.shields.io/badge/WinCC-RT%20Advanced-blue)
![Language](https://img.shields.io/badge/Language-Ladder%20Logic-orange)
![Grade](https://img.shields.io/badge/Academic%20Grade-9%2F10-success)

## 1. Project Overview

This project presents the design and implementation of a PLC-based SCADA system for an automated industrial mixing process using the EDIBON PLCE-SIE training cabinet and N-PLCE-CME Mixer Control Module.

The system integrates a Siemens S7-1200 PLC, WinCC Runtime Advanced, and a KTP400 Basic HMI to provide sequential process control, real-time monitoring, multi-interface operation, and hardware-independent simulation.

The project was developed as part of the SCADA course (EMA3135) at the University of Engineering and Technology, Vietnam National University, Hanoi (VNU-UET).

**Academic achievement: 9/10.**

## 2. SCADA Interface

![WinCC Mixer Control System](Images/WinCC_Screen_Mixer.webp)

The WinCC interface provides:

- Start, Stop, and Reset controls.
- Simulation and Hardware mode selection.
- Real-time visualization of valves, conveyors, and agitator commands.
- Virtual level sensor control.
- Current process step and system status monitoring.
- Preset time (PT) and elapsed time (ET) monitoring.
- Completed batch counting.

## 3. Hardware and Software

### Hardware

| Component | Description |
|---|---|
| PLC | Siemens SIMATIC S7-1200 CPU 1214C AC/DC/Relay |
| HMI | Siemens KTP400 Basic PN, 2nd Generation |
| Training cabinet | EDIBON PLCE-SIE |
| Process module | EDIBON N-PLCE-CME Mixer Control |
| Communication | Industrial Ethernet / PROFINET interface |
| I/O | 6 digital inputs and 7 digital outputs |

### Software

- Siemens TIA Portal V16
- SIMATIC STEP 7
- SIMATIC WinCC RT Advanced V16
- SIMATIC S7-PLCSIM V16
- WinCC HMI Simulator
- WinCC Panel Images V16

## 4. System Architecture

```mermaid
flowchart TD
    PC["PC - WinCC RT Advanced"] <--> PLC["Siemens S7-1200"]
    HMI["KTP400 Basic HMI"] <--> PLC
    PLC <--> CME["EDIBON CME Module"]
    SIM["S7-PLCSIM / Virtual Inputs"] -. Simulation .-> PLC
```

The PLC acts as the central controller and shared data source for all operator interfaces.

The system supports two operating modes:

- **Simulation Mode:** The mixing process can be operated entirely on a computer without physical equipment.
- **Hardware Mode:** The PLC uses physical input signals from the CME module and enables physical outputs.

## 5. PLC Program Structure

The PLC program is implemented entirely in Ladder Logic (LAD) using a modular architecture.

| Program Block | Function |
|---|---|
| Main [OB1] | Main cyclic program |
| FC_InputMapping [FC1] | Input selection and command processing |
| FC_MixerControl [FC2] | Sequential control, timers, and batch counting |
| FC_OutputMapping [FC3] | Physical output mapping and interlocking |
| DB_MIXER [DB1] | Centralized commands, parameters, and process states |

```mermaid
flowchart LR
    A["Input Mapping"] --> B["Control Logic"]
    B --> C["Output Mapping"]
    D["DB_MIXER"] <--> A
    D <--> B
    D <--> C
```

## 6. Control Algorithm

The mixing process is implemented as a finite state machine (FSM).

| Step | Process | Transition Condition |
|---|---|---|
| 0 | Idle | Start command |
| 10 | First material feeding | Level 3 reached |
| 20 | Second material feeding | Level 2 reached |
| 30 | First mixing | 10-second timer completed |
| 40 | Additional material feeding | Level 1 reached |
| 50 | Second mixing | 10-second timer completed |
| 60 | Tank discharge | Level 3 becomes inactive |
| 70 | Additional discharge | 5-second timer completed |

After completing Step 70, the batch counter increases by one and the system automatically starts the next cycle.

## 7. Engineering Features

- Modular PLC programming.
- Finite state machine-based sequential control.
- Step Snapshot mechanism to prevent multiple state transitions within a single PLC scan.
- Rising-edge detection using R_TRIG.
- IEC TON timers.
- Centralized data management using Data Blocks.
- Physical and virtual input signal selection.
- STOP command priority.
- Operating mode switching interlock.
- Physical output isolation during simulation.
- Multi-interface control and monitoring.
- Automatic batch counting.

## 8. Testing and Validation

The control logic was validated using S7-PLCSIM, Watch Tables, WinCC Runtime Advanced, and the KTP400 HMI Simulator.

Completed simulation tests include:

- Full automated mixing cycle.
- Virtual and simulated physical sensor operation.
- Sequential state transitions.
- Mixing and discharge timer operation.
- Physical input priority in Hardware Mode.
- Physical output isolation in Simulation Mode.
- Prevention of mode switching during operation.
- Start, Stop, and Reset functions.
- Batch counting.
- HMI screen navigation and function keys.

Physical deployment requires verification of device configuration, I/O wiring, signal polarity, and network communication.

## 9. Repository Structure

```
SCADA-Mixer-Control-S7-1200/
├── README.md
├── TIA_Project/
│   └── CME_Sie.zap16
├── PLC/
│   ├── LADDER.pdf
│   └── IO_Tag.pdf
├── Simulation/
│   └── CME_Hardware_SIM.zip
├── Images/
│   ├── WinCC_Screen_Mixer.webp
│   ├── HMI_Overview.png
│   └── HMI_Parameters.png
└── Docs/
    ├── Algorithm_Flowchart.png
    ├── Technical_Report.pdf
    └── SCADA_Engineering_Handbook.pdf
```

## 10. Getting Started

1. Install Siemens TIA Portal V16 with STEP 7 and WinCC Engineering.
2. Install S7-PLCSIM V16 and WinCC RT Advanced.
3. Open and retrieve the `CME_Sie.zap16` project archive.
4. Compile the PLC and HMI configurations.
5. Download the PLC program to S7-PLCSIM.
6. Set the simulated CPU to RUN.
7. Start WinCC Runtime simulation.
8. Select Simulation Mode and operate the mixing process using the virtual sensors.

For physical HMI deployment, install the compatible KTP400 Panel Image before transferring the project.

## 11. Future Improvements

- Alarm management and fault diagnostics.
- Real-time and historical trends.
- Process data logging and batch reporting.
- Sensor consistency validation.
- Feeding and discharge timeout detection.
- Communication watchdog.
- User authentication and access control.
- Physical actuator feedback monitoring.

## 12. Author

**Nguyen Van Thang**

University of Engineering and Technology (VNU-UET)

SCADA Engineering Academic Project — December 2026.

---

This project was developed for educational and engineering demonstration purposes. It is not a certified industrial safety control system.

**Keywords:** SCADA, PLC, Siemens, S7-1200, TIA Portal, WinCC, HMI, Ladder Logic, Industrial Automation, Process Control, EDIBON.
