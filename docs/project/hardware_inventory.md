# Hardware Inventory

## Purpose

This document identifies the hardware approved for the AI Bird Feeder project and defines the intended purpose of each major component.

---

# Edge Hardware

## Raspberry Pi 5

Purpose

Primary edge controller

Responsibilities

* Camera interface
* Image capture
* Local processing
* Communications

Status

Approved

---

## IMX477 Camera

Purpose

High-resolution image capture

Status

Installed

---

## OV5647 Camera

Purpose

General-purpose secondary camera

Current Intended Use

Evaluation for motion detection and low-resolution monitoring

Status

Installed

---

## Raspberry Pi AI HAT

Purpose

Future edge inference

Status

Available for evaluation

---

## UBlox-7 GPS

Purpose

Location metadata

Status

Installed

---

# Production Hardware

## Proxmox Server

Purpose

Host production inference virtual machine

Status

Operational

---

## Fedora Inference VM

Purpose

Production bird detection

Status

Planned deployment target

---

## NVIDIA RTX 2080 Ti

Purpose

Production AI inference

Status

Assigned

---

# Development Hardware

## Fedora Development Workstation

Purpose

Software development

Model training

Performance testing

Experimentation

Status

Operational

---

## NVIDIA RTX 5060 Ti (2)

Purpose

Model development

Training

Evaluation

Status

Operational

---

# Storage

## NAS

Purpose

Long-term storage

Responsibilities

* Images
* Metadata
* Logs
* Datasets
* Backups

Status

Operational

---

# Future Hardware

Potential additions

* Solar charging
* LiFePO4 battery
* Environmental sensors
* Load cells
* Additional cameras

These items are not currently required for Phase 1.
