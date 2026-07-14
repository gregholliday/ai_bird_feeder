# Software

This directory contains all software developed for the AI Bird Feeder project.

The software is organized by system responsibility rather than programming language or technology.

## Directory Structure

```text
edge/
inference/
services/
shared/
```

## edge/

Software executed on the Raspberry Pi 5.

Responsibilities include:

* Camera control
* Motion detection
* Image capture
* Local buffering
* Health monitoring
* Communications
* Configuration

## inference/

Software executed on the production Fedora virtual machine.

Responsibilities include:

* Bird detection
* Species classification
* Inference services
* Model execution
* Inference APIs

## services/

Supporting infrastructure.

Examples include:

* REST APIs
* Dashboard
* MQTT integration
* Notifications
* Administrative services

## shared/

Libraries shared by multiple components.

## Design Principles

Software should:

* Be modular
* Be testable
* Avoid unnecessary dependencies
* Prefer configuration over hard-coded values
* Support incremental development
* Include logging and error handling
* Minimize coupling between components

Each subsystem should be independently deployable whenever practical.
