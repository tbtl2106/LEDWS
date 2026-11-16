# Landslide Early Detection and Warning System (LEDWS)

An IoT-based landslide monitoring and early-warning prototype that combines environmental sensors, embedded systems, LoRa wireless communication, risk-index modeling, Firebase cloud monitoring, a web-based monitoring interface, and remote siren alerts.

The project was developed by **C.A.C Group**, a five-member student engineering team, to explore how connected hardware and software can support earlier awareness of potential landslide hazards in high-risk areas.

---

## Project Overview

Landslides can develop in areas exposed to changing soil and weather conditions. LEDWS was designed as a prototype system for collecting environmental measurements, transmitting readings from field devices, tracking a calculated risk index, and making monitoring information available remotely.

The system brings together:

1. **Environmental sensing** — accelerometers, soil-moisture sensors, and rain gauges collect field measurements.
2. **Embedded processing** — Arduino, ESP32, and Raspberry Pi platforms support sensor data collection, processing, and transmission.
3. **Wireless communication** — a LoRa-based network carries data over long distances, including in remote areas.
4. **Risk assessment** — a custom risk-index model and formulas process collected measurements into risk indicators.
5. **Remote monitoring and alerts** — Firebase supports cloud-based monitoring, a web interface supports remote observation, and a remote siren system provides local alerts.

## Key Features

- **Multi-sensor monitoring:** Combines acceleration, soil-moisture, and rainfall measurements.
- **Embedded data acquisition:** Collects, processes, and timestamps sensor readings and risk-index data.
- **Long-range telemetry:** Uses LoRa-based communication for data transmission from remote locations.
- **Custom risk-index model:** Applies project-developed formulas to assess potential landslide risk from sensor readings.
- **Cloud-based monitoring:** Sends monitoring data to Firebase for remote access.
- **Web-based interface:** Provides a way to monitor the hardware system remotely.
- **Remote alert capability:** Includes a remote siren system for local real-time alerts.
- **Field-oriented hardware design:** Uses customized hardware enclosures to support the deployed prototype.

## System Architecture

The following diagram shows the system at a conceptual level. It represents the major components documented for the project, rather than a pin-level wiring diagram or a complete deployment schematic.

```mermaid
flowchart TD
    A[Environmental Sensors\nAccelerometer · Soil Moisture · Rain Gauge]
    B[Embedded Platforms\nArduino · ESP32 · Raspberry Pi]
    C[Data Collection and Processing\nSensor Readings · Timestamps · Risk Index]
    D[LoRa-Based Wireless Network]
    E[Firebase\nCloud-Based Monitoring]
    F[Web-Based Remote Monitoring Interface]
    G[Remote Siren System\nLocal Alerts]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    C --> G
```

## Hardware and Technology Stack

| Layer | Components / Technologies | Purpose |
|---|---|---|
| Sensors | Accelerometer, soil-moisture sensor, rain gauge | Collect environmental and movement-related measurements |
| Embedded platforms | Arduino, ESP32, Raspberry Pi | Acquire, process, timestamp, and transmit data |
| Wireless communication | LoRa | Support long-range, low-latency telemetry |
| Cloud monitoring | Firebase | Store and provide access to monitoring data |
| Monitoring interface | Web-based monitoring site | Support remote observation of the system |
| Alerting | Remote siren system | Provide local alerts |
| Hardware design | Customized enclosures | House and protect prototype hardware |

## How the System Works

### 1. Environmental data collection

The system uses accelerometers, soil-moisture sensors, and rain gauges to collect measurements from monitored locations.

### 2. Embedded processing

Arduino, ESP32, and Raspberry Pi platforms are used to collect and process sensor data. The project also records timestamps and calculated risk-index values as part of the monitoring data.

### 3. Risk-index calculation

A custom risk-index model uses project-developed formulas to interpret the collected measurements and represent potential landslide risk. The exact formula, thresholds, and calibration procedure should be consulted in the implementation materials for the corresponding hardware revision.

### 4. Wireless data transmission

A LoRa-based network transmits data over long distances, supporting monitoring in remote areas where conventional connectivity may be limited.

### 5. Cloud-based and remote monitoring

Data is sent to Firebase for cloud-based monitoring and can be observed through the project's web-based monitoring interface.

### 6. Local alerting

The prototype includes a remote siren system designed to provide local real-time alerts.

## Field Testing and Results

The prototype was field-tested at **40 high-risk locations on the Son Tra Peninsula in Da Nang, Vietnam**. During the reported testing, the project achieved **92% accuracy**.

The field work also considered communication coverage, transmission range, and operational reliability in landslide-prone areas.

> **Result context:** The 92% figure is the result reported by the project team. The precise definition of the accuracy metric, test data, baseline, and validation protocol should be read alongside the project's underlying experiment records; this README does not imply independent certification or a guaranteed field-detection rate.

## My Role and Contributions

I founded and led the **five-member C.A.C Group** and contributed to the development of the hardware-software system. My work included:

- Leading project research, technical planning, and the development of the landslide early-warning prototype.
- Integrating accelerometers, soil-moisture sensors, and rain gauges with Arduino, ESP32, and Raspberry Pi platforms.
- Developing the LoRa-based communication network for long-range data transmission.
- Researching and implementing the risk-index model and custom formulas.
- Building the remote-monitoring website and contributing to the Firebase-based data workflow.
- Developing the remote siren system and customized hardware enclosures.
- Participating in field research and testing across 40 high-risk locations on the Son Tra Peninsula.

## Recognition

The project prototype was presented in several student innovation and research competitions. The team received the following awards:

- **Champion** — U-Invent 7 Innovation Contest (2025)
- **International Silver Award** — ICIA Global Competition (2025)
- **Third Prize** — Samsung Solve for Tomorrow National Competition (2025)
- **Second Prize** — Student Scientific Research and Technology Exhibition (2025)
- **First Prize, City Level; Third Prize, Regional Level** — Young Informatics Contest (2025)

## Limitations and Further Development

LEDWS was developed and evaluated as a student engineering prototype. To make the project easier to reproduce and independently assess, future documentation and development could include:

- A complete wiring diagram, pin map, and hardware bill of materials for each device revision.
- Sensor calibration procedures and the precise risk-index formula and thresholds.
- The LoRa message format, network configuration, and communication-failure handling behavior.
- A documented Firebase data schema and web-interface deployment instructions.
- The field-testing protocol, sample measurements, metric definition, and detailed evaluation results.
- Power-management, enclosure, and long-term reliability tests for extended outdoor deployment.

These items are documentation and development opportunities; they should not be interpreted as features already implemented in the current prototype.

## Safety Notice

**LEDWS is an educational and engineering prototype, not a certified landslide-detection or public-warning system.** It should not be used as the sole basis for evacuation, emergency response, or other safety-critical decisions. Real-world deployment would require assessment by qualified professionals, site-specific calibration, redundant sensing and communication, rigorous validation, and coordination with the relevant local authorities.

---

**Project:** Landslide Early Detection and Warning System (LEDWS)  
**Team:** C.A.C Group  
**Development period:** August 2024 – May 2025  
**Field-testing area:** Son Tra Peninsula, Da Nang, Vietnam
