# Homelab Environment

## Overview

The AI Bird Feeder is designed as a distributed system consisting of edge devices, dedicated AI inference, application services, and centralized storage.

Development and production environments are intentionally separated.

---

# Development Environment

## Primary Development Workstation

Operating System

Fedora Linux

Primary Responsibilities

* Software development
* Model training
* Dataset preparation
* Model evaluation
* Performance testing
* Experimentation

Hardware

* Xeon E5-2699 v4
* 128 GB RAM
* Dual NVIDIA RTX 5060 Ti (16 GB)

Services

* Ollama
* Open WebUI
* Docker
* ComfyUI

---

# Production Inference Environment

## Proxmox Host

Production inference executes inside a Fedora virtual machine.

Hardware

* NVIDIA RTX 2080 Ti
* PCIe GPU passthrough

Responsibilities

* Bird detection
* Species classification
* Inference API
* Stable deployment of approved models

Only validated models are deployed to this environment.

---

# Edge Environment

## Raspberry Pi 5

Responsibilities

* Camera control
* Motion detection
* Image capture
* GPS
* Local buffering
* Health monitoring
* Image upload
* Configuration retrieval

The Raspberry Pi should continue operating even when the homelab is temporarily unavailable.

---

# AI Services

Application services are hosted separately from production inference whenever practical.

Services include

* MQTT
* Dashboard
* Configuration
* Notifications
* REST APIs
* Monitoring

---

# Storage

The NAS provides durable storage for

* Images
* Metadata
* Datasets
* Logs
* Backups
* Trained models

The Raspberry Pi is not considered permanent storage.

---

# Development Workflow

Development

↓

Testing

↓

Validation

↓

Deployment to Production Inference VM

↓

Operational Use

The development workstation is optimized for experimentation.

The production inference server is optimized for stability.
