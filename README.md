# Securing Our Connected World: Privacy Concern on the Internet of Things (IoT)

An academic privacy analysis of connected devices, using a smart-home case study. The project follows device data from collection through sharing and maps privacy risks to defensive design controls.

```mermaid
flowchart LR
  Devices --> Gateway
  Gateway --> Cloud
  Cloud --> Analytics
  Analytics --> App["User application"]
```

| Stage | Privacy concern | Proposed control |
| --- | --- | --- |
| Collection | Sensors collect more information than the feature needs | Minimize data fields and sampling frequency |
| Transmission | Sensitive telemetry is exposed in transit | Encrypt transport and authenticate devices |
| Storage | Unauthorized access to recordings or logs | Restrict access, encrypt stored data, and limit retention |
| Processing | Device activity can reveal household behavior | Limit analytics to their stated purpose and use aggregate data where possible |
| Sharing | Users can lose control over third-party access | Make sharing opt-in and provide a way to revoke access |

The case study examines how these controls apply to home devices and applications. The portfolio write-up also discusses anonymization, differential privacy, and federated learning as design options. This repository contains the design analysis and case-study summary. It includes no deployed device code or experimental results.

## Project documents

- [Original IoT chapter, converted from the graduate portfolio](docs/research-report.md)
