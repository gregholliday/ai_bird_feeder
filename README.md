# AI Bird Feeder

> A modular AI-powered wildlife observation platform built around a Raspberry Pi 5, local AI inference, and handcrafted woodworking.

---

## Overview

The AI Bird Feeder combines embedded systems, computer vision, locally hosted machine learning, and traditional woodworking to create an intelligent outdoor appliance capable of identifying bird species and collecting long-term wildlife observations.

The project is intentionally designed as the first implementation of a broader **Outdoor AI Platform**, with future applications in wildlife monitoring, gardening, environmental sensing, and autonomous outdoor systems.

The emphasis is on thoughtful engineering, maintainable architecture, and complete local control rather than dependence on cloud services.

---

## Project Goals

The initial implementation will:

* Detect birds visiting the feeder
* Capture high-quality images
* Identify bird species using locally hosted AI models
* Store images and metadata for long-term analysis
* Operate reliably outdoors
* Continue operating during temporary network interruptions
* Serve as the foundation for future Outdoor AI projects

---

## System Overview

```text
                       Development
                 Fedora Workstation
              (Dual RTX 5060 Ti GPUs)
                     │
     Model Training │ Model Validation
                     ▼
       Production Inference Server
     Fedora VM on Proxmox (RTX 2080 Ti)
                     │
            Bird Detection / Species ID
                     │
─────────────────────┼─────────────────────
                     │
            MQTT / REST / APIs
                     │
              AI Services Layer
                     │
         Dashboard / Notifications
                     │
                     ▼
           Raspberry Pi 5 Edge Device
        IMX477 • OV5647 • GPS • AI HAT
                     │
             Image Capture & Upload
                     │
                     ▼
                    NAS
     Images • Metadata • Datasets • Logs
```

---

## Repository Structure

```text
docs/
hardware/
software/
ml/
configs/
deploy/
scripts/
tools/
sandbox/
```

Each major directory contains its own README describing its purpose and organization.

---

## Documentation

Engineering documentation follows a structured lifecycle:

Draft → Review → Revision → Approved → Git → Knowledge Base

Key documents include:

* Project Charter
* Project Vision
* Project Roadmap
* Homelab Environment
* Hardware Inventory
* Software Requirements Specification
* System Architecture Document *(planned)*
* Software Design Document *(planned)*

---

## Development Philosophy

The project follows several guiding principles:

* Local-first AI
* Modular architecture
* Loose coupling
* Incremental development
* Engineering documentation before implementation
* Test-driven validation where practical
* Long-term maintainability

The architecture separates:

* Edge Capture
* AI Inference
* Application Services
* Long-Term Storage

allowing each subsystem to evolve independently.

---

## Current Status

### Completed

* Repository structure
* Engineering documentation framework
* Project Charter
* Project Vision
* Project Roadmap
* Homelab Environment
* Hardware Inventory
* Software Requirements Specification (v1.3)

### In Progress

* Open WebUI Knowledge Base
* System Architecture Document

### Planned

* Software Design Document
* Edge software implementation
* Production inference services
* Dashboard
* Mechanical design
* Electronics design

---

## Technology Stack

### Edge

* Raspberry Pi 5
* Raspberry Pi AI HAT
* IMX477 Camera
* OV5647 Camera
* UBlox-7 GPS

### Infrastructure

* Fedora Linux
* Proxmox
* Docker
* MQTT
* NAS

### AI

* Ollama
* Open WebUI
* NVIDIA RTX 5060 Ti (Development)
* NVIDIA RTX 2080 Ti (Production Inference)

### Development

* Python
* Git
* VS Code

---

## License

This project is currently under active development.

License information will be added before public release.
