
**Software Requirements Specification (SRS)**  
**AI Bird Feeder System**  
*Updated version incorporating minor wording changes and project principles*  

---

## 1. Introduction  

### 1.1 Purpose  
This document specifies the *must‑do* behavior of the AI Bird Feeder system. Implementation details, including the exact image‑transfer mechanism, are identified as **Proposed Design Decisions** and will be finalized in the Software Design Document (SDD).  

### 1.2 Scope  
The system will operate on a Raspberry Pi 5, optionally with multiple camera modules and a GPS receiver. It will capture bird images, tag them with metadata, forward candidate images to a homelab inference service, and publish internal status, health, and alert messages over MQTT.  

### 1.3 Definitions, Acronyms, and Abbreviations  
- **Pi5** – Raspberry Pi 5 SBC  
- **CSI** – Camera Serial Interface  
- **MQTT** – Message Queuing Telemetry Transport  
- **GPS** – Global Positioning System  
- **IMX477** – High‑resolution camera module  
- **OV5647** – Low‑resolution camera module  

### 1.4 References  
- Source 1: MQTT security best practices.  
- Source 2: MQTT security & post‑quantum considerations.  
- Source 3: Raspberry Pi 5 hardware specs, camera modules, battery recommendations.  

---

## 2. Overall Description  

### 2.1 Product Perspective  
The AI Bird Feeder is a modular edge system that may optionally use any number of attached camera modules and a GPS receiver. The core behaviors are:

1. **Capture** – acquire images from any connected camera when requested.  
2. **Filter** – optionally perform preliminary filtering to reduce unnecessary network traffic.  
3. **Persist** – store images and metadata locally for a configurable retention period.  
4. **Publish** – send image metadata to a remote inference service and trigger a secure, reliable image‑transfer operation.  
5. **Alert** – emit status and event notifications over MQTT.  
6. **Data Support** – provide data to support a dashboard that visualizes live feed and statistics (Phase 2).  

Production AI inference is performed by a Fedora virtual machine hosted on Proxmox with PCIe passthrough to an NVIDIA RTX 2080 Ti. Model development, training, and evaluation are performed on a separate Fedora workstation equipped with dual NVIDIA RTX 5060 Ti GPUs.

### 2.2 Product Functions (High‑Level)  

| Function | Description |
|----------|-------------|
| **Image Acquisition** | Capture images from any connected camera module. |
| **Pre‑processing** | Lightweight filtering of captured frames to decide whether to forward. |
| **Metadata Enrichment** | Attach timestamp, optional GPS location, and other event data. |
| **Local Storage** | Persist images and metadata until they are acknowledged by the inference service. |
| **MQTT Messaging** | Publish and subscribe to topics for inference, status, and alerts. |
| **Image Transfer** | Transfer full‑resolution image files securely and reliably to the inference service using a mechanism selected after evaluation. |
| **Data Support** | Provide data to support a dashboard that visualizes live feed and statistics (Phase 2). |

### 2.3 Available Hardware  

| Component | Details | Usage Note |
|-----------|---------|------------|
| **Raspberry Pi 5** | Dual MIPI CSI‑2 ports, USB‑C power input, USB ports. | Can connect up to two camera modules. |
| **Camera Modules** | IMX477 (high‑res), OV5647 (low‑res). | Either or both may be connected; allocation of roles is not mandated. |
| **GPS Receiver** | UBlox‑7 USB. | Optional; fallback to fixed location if not available. |
| **Storage** | SD card or external USB‑SSD. | Must support configurable retention policy. |
| **Power** | AC via USB‑C (Phase 1), external battery + optional solar (Phases 2–3). | Must support ≥ 12 h continuous operation in Phase 3. |

### 2.4 Constraints  

* The system must operate under the temperature range 15 °F – 100 °F and within an IP65+ enclosure.  
* All MQTT traffic must be encrypted and authenticated (TLS/SSL and broker credentials).  
* The device must continue capturing and storing images even if GPS is unavailable.  
* Images are not deleted until they have been acknowledged by the homelab inference service unless emergency cleanup is required.  

### 2.5 Assumptions  

* A homelab inference service is reachable over the local network.  
* The MQTT broker is pre‑configured with the required topics and ACLs.  
* The Pi5 is provisioned with sufficient storage for at least 30 days of image data.  

---

## 3. Specific Requirements  

### 3.1 Functional Requirements  

| FR‑# | Requirement | Rationale |
|------|-------------|-----------|
| **FR‑1** | The system shall acquire images from any connected camera module upon request. | Supports future camera expansion and flexible deployment. |
| **FR‑2** | The system shall provide a configurable image‑capture schedule (interval or motion‑triggered). | Enables low‑power operation and event‑driven capture. |
| **FR‑3** | The system shall optionally perform lightweight filtering to reduce unnecessary image transmission. | Minimizes network load and storage use. |
| **FR‑4** | The system shall record the following metadata for each captured image: timestamp, image‑resolution, camera identifier, and optional GPS location. | Enables downstream analytics and traceability. |
| **FR‑5** | The system shall support obtaining GPS data from a USB receiver or from a pre‑configured fixed location. | Accommodates stationary deployment without continuous satellite fix. |
| **FR‑6** | The system shall store images and metadata locally for a configurable retention period; the default period shall be 30 days. | Ensures data availability for analysis and debugging. |
| **FR‑7** | The system shall not delete any stored image until the corresponding event has been successfully transferred to and acknowledged by the homelab inference service, except when emergency cleanup is triggered. | Guarantees data integrity across network failures. |
| **FR‑8** | The system shall publish candidate metadata to `/birdfeeder/inference/candidate` over MQTT and trigger a secure, reliable image‑transfer operation to the homelab inference service. | Separates metadata transport (MQTT) from image transport, allowing flexible implementation. |
| **FR‑9** | The system shall receive inference results on `/birdfeeder/inference/result` and store them locally. | Completes the capture‑process‑store cycle. |
| **FR‑10** | The system shall publish status metrics (CPU, memory, storage usage) on `/birdfeeder/status`. | Supports monitoring and alerting. |
| **FR‑11** | The system shall publish user‑configured alerts on `/birdfeeder/alert` when specified species or events are detected. | Enables automated notifications. |
| **FR‑12** | The system shall accept configuration via JSON files without requiring a reboot. | JSON is an approved implementation choice for configuration. |
| **FR‑13** | The system shall transfer full‑resolution image files securely and reliably to the homelab inference service, using a mechanism selected after evaluation of alternatives (MQTT binary payload, HTTP upload, shared object storage, or other secure transport). | Ensures flexibility and future‑proofing of the image‑transfer pathway. |

### 3.2 Non‑Functional Requirements  

| NFR‑# | Requirement | Target |
|-------|-------------|--------|
| **NFR‑1** | **Performance** – Image acquisition and filtering must complete within 200 ms per event. | < 200 ms |
| **NFR‑2** | **Reliability** – System uptime shall be ≥ 99.5 % over a 30‑day period. | ≥ 99.5 % |
| **NFR‑3** | **Security** – All MQTT traffic (status, health, alerts, commands, inference‑result events) must be encrypted with TLS/SSL and authenticated via username/password. | Enforced |
| **NFR‑4** | **Scalability** – Adding or removing camera modules should not require system code changes. | Yes |
| **NFR‑5** | **Maintainability** – Configuration JSON files are version‑controlled and human‑readable. | Yes |
| **NFR‑6** | **Usability** – Error logs are written to syslog; dashboard displays clear status indicators. | Yes |
| **NFR‑7** | **Energy Efficiency** – Power consumption goals will be established during hardware testing. | TBD |
| **NFR‑8** | **Environmental Robustness** – Enclosure withstands 10 min rain at 10 mm/h; operational temperature 15 °F – 100 °F. | Yes |
| **NFR‑9** | **Data Integrity** – Images are validated via checksum before storage. | Yes |
| **NFR‑10** | **Image‑Transfer Reliability** – The chosen image‑transfer mechanism must achieve ≥ 99.9 % successful transfer rate over a 30‑day period. | ≥ 99.9 % |

### 3.3 Design Decisions (Proposed)  

| Decision | Description | Impact |
|----------|-------------|--------|
| **Camera Role Allocation** | OV5647 may be used for low‑cost motion detection; IMX477 for high‑resolution capture. | Flexibility; requires performance testing. |
| **GPS Caching** | Store the most recent valid GPS fix and reuse it for subsequent events until a new fix is available. | Reduces GPS power draw; mitigates satellite outage. |
| **MQTT Topic Structure** | `/birdfeeder/<topic>` hierarchy for status, inference, alerts. | Keeps topics organized and extensible. |
| **MQTT Security** | Use TLS/SSL for transport encryption and broker authentication; consider PQC payload encryption for future compliance. | Enhances security; may increase overhead. |
| **Image‑Transfer Mechanism** | Evaluate MQTT binary payloads, HTTP POST, and shared object storage; the SDD will compare these alternatives before finalizing the mechanism. | Allows selection based on performance, reliability, and cost. |
| **Retention Policy Implementation** | Files are only purged after acknowledgment by the inference service or emergency cleanup. | Prevents data loss during network issues. |

### 3.4 Project Principles  

The architecture shall separate the following domains:

* **Edge Capture** – local image acquisition and preliminary filtering.  
* **AI Inference** – remote, high‑performance model execution.  
* **Application Services** – MQTT broker, dashboards, alerting, and configuration management.  
* **Long‑Term Storage** – local persistence and archival.

Each component shall be replaceable with minimal impact on the others.  

---

## 4. Acceptance Criteria  

| AC‑# | Criterion | Verification |
|------|-----------|--------------|
| **AC‑1** | The system captures an image and records metadata when motion is detected or a scheduled interval occurs. | Capture logs, timestamp verification. |
| **AC‑2** | Candidate metadata is published to `/birdfeeder/inference/candidate` within 300 ms of capture; the image‑transfer mechanism completes within 3 s and is authenticated and encrypted. | Packet capture, timestamp comparison, transfer logs. |
| **AC‑3** | Inference results are stored locally and timestamped. | Database query, file integrity check. |
| **AC‑4** | Status topic publishes CPU, memory, and storage metrics at least every 60 s. | Subscription test, metric values. |
| **AC‑5** | GPS location is included in metadata when available; otherwise a fixed location is used. | Metadata inspection. |
| **AC‑6** | Images are not deleted until acknowledgment is received, even if the device restarts. | Storage audit after simulated failure. |
| **AC‑7** | System continues to capture and store images when GPS is disconnected or satellite fix is lost. | Simulate GPS outage; verify capture continuity. |
| **AC‑8** | MQTT traffic is encrypted; no unencrypted messages are observed. | TLS handshake verification. |
| **AC‑9** | The image‑transfer mechanism achieves ≥ 99.9 % success rate over a 30‑day period. | Transfer log analysis. |

---

## 5. Future Enhancements (Optional)  

1. **Pi‑Based Inference** – Deploy lightweight model inference on the Pi5 using the AI HAT.  
2. **Roboflow Integration** – Use Roboflow for dataset management and optional inference API.  
3. **SMS / Webhook Notifications** – Extend alerting channels.  
4. **Advanced Analytics** – Long‑term trend analysis, species population metrics.  

---  

### 5.1 Appendix – Configuration Example (`config.json`)  

```json
{
  "camera": {
    "acquire_interval_seconds": 60,
    "motion_detection_enabled": true,
    "max_resolution": "1920x1080"
  },
  "mqtt": {
    "broker": "mqtt.local",
    "port": 8883,
    "tls": true,
    "cert_file": "/etc/ssl/certs/ca.pem",
    "key_file": "/etc/ssl/private/key.pem",
    "username": "user",
    "password": "pass"
  },
  "storage": {
    "path": "/mnt/birdfeeder",
    "retention_days": 30
  },
  "gps": {
    "fixed_location": {
      "latitude": 34.0000,
      "longitude": -81.0000
    }
  },
  "alert_config": {
    "species_of_interest": ["Cardinal", "Bluejay"],
    "confidence_threshold": 0.9
  }
}
```
---  

**Prepared by:**  
Engineering Assistant – AI Bird Feeder Project

**Version:** 
1.4 – 2026‑07‑14  

**Status:**
Approved

**Approval date:**  
2026-07-14

**Document owner:**
Greg Holliday

