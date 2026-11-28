# Automated Conveyor Sorting System — CODESYS

**Industrial Automation | PLC Programming | Ladder Logic | HMI Development**

## Project Overview

Designed, programmed, and simulated an automated conveyor sorting system using CODESYS and IEC 61131-3 Ladder Diagram programming.

The system coordinates simulated product detection, timed diverter activation, reject confirmation, and automatic fault detection. An integrated HMI provides operator controls, system monitoring, fault acknowledgment, and production counters.

## Key Technical Features

- 15-rung PLC ladder logic program
- Start/Stop seal-in logic and operational interlocks
- Rising-edge detection and event latching
- Timer-based product tracking and diverter sequencing
- Reject confirmation and latched fault detection
- Operator-controlled fault recovery
- HMI visualization and production counters

## System Operation

Product Detection → Travel Delay → Diverter Activation → Reject Confirmation

If reject confirmation is not received within 1.5 seconds, the system generates a latched fault and stops operation, requiring operator acknowledgment and restart.

## Technologies Used

- CODESYS Development System
- IEC 61131-3 Ladder Diagram (LD)
- TON Timers, R_TRIG, CTU Counters
- CODESYS Visualization (HMI)

## Project Resources

| Resource | Description |
|---|---|
| [Project Archive](CODESYS_Project/ConveyorSortingSimulator.projectarchive) | Downloadable CODESYS project |
| [Demonstration Video](Demo/) | Live HMI and ladder logic demonstration |
| [Technical Documentation](Documentation/) | Portfolio overview and detailed project walkthrough |
| [Screenshots](Screenshots/) | PLC ladder logic and HMI visualization |

## Getting Started

1. Download the CODESYS project archive.
2. Open CODESYS and navigate to File → Project Archive → Extract Archive.
3. Extract the project and resolve any required dependencies.
4. Build the application, enable simulation mode, log in, and run.
5. Open the HMI visualization.

No physical PLC hardware is required.

## Project Limitations

This project was developed in a software simulation environment. Sensors and actuators are simulated, and the emergency-stop functionality does not represent a validated industrial safety circuit.

## Engineering Takeaway

This project strengthened my practical understanding of PLC scan execution, automated sequencing, timer coordination, fault detection, HMI development, and systematic control system troubleshooting.
