# Documentation Index

**Project:** AI Bird Feeder

**Purpose**

This document serves as the master index for all engineering documentation associated with the AI Bird Feeder project.

It identifies the purpose, status, version, and location of each controlled document. It also defines the documentation workflow and numbering convention used throughout the project.

---

# Documentation Workflow

Engineering documents follow the lifecycle below:

```text
Draft
    ↓
Review
    ↓
Revision
    ↓
Approved
    ↓
Committed to Git
    ↓
Added to Open WebUI Knowledge Base
```

Only **Approved** documents should be added to the Knowledge Base.

---

# Document Numbering

| Range             | Category                      |
| ----------------- | ----------------------------- |
| DOC-001 – DOC-099 | Project Documents             |
| DOC-100 – DOC-199 | Requirements                  |
| DOC-200 – DOC-299 | Architecture                  |
| DOC-300 – DOC-399 | Design                        |
| DOC-400 – DOC-499 | Testing                       |
| DOC-500 – DOC-599 | Operations                    |
| ADR-xxxx          | Architecture Decision Records |

---

# Current Documents

| ID      | Document                            | Status   | Version | Location                                                 |
| ------- | ----------------------------------- | -------- | ------- | -------------------------------------------------------- |
| DOC-001 | Project Charter                     | Approved | 1.0     | docs/project/project_charter.md                          |
| DOC-002 | Project Vision                      | Approved | 1.0     | docs/project/project_vision.md                           |
| DOC-003 | Project Roadmap                     | Approved | 1.0     | docs/project/project_roadmap.md                          |
| DOC-004 | Homelab Environment                 | Approved | 1.0     | docs/project/homelab_environment.md                      |
| DOC-005 | Hardware Inventory                  | Approved | 1.0     | docs/project/hardware_inventory.md                       |
| DOC-100 | Software Requirements Specification | Approved | 1.3     | docs/requirements/software_requirements_specification.md |
| DOC-200 | System Architecture Document        | Planned  | —       | docs/architecture/system_architecture.md                 |
| DOC-201 | Deployment Architecture             | Planned  | —       | docs/architecture/deployment_architecture.md             |
| DOC-202 | Network Architecture                | Planned  | —       | docs/architecture/network_architecture.md                |
| DOC-300 | Software Design Document            | Planned  | —       | docs/design/software_design_document.md                  |
| DOC-301 | Interface Specification             | Planned  | —       | docs/design/interface_specification.md                   |
| DOC-302 | Mechanical Design                   | Planned  | —       | docs/design/mechanical_design.md                         |
| DOC-303 | Electrical Design                   | Planned  | —       | docs/design/electrical_design.md                         |
| DOC-400 | Test Plan                           | Planned  | —       | docs/testing/test_plan.md                                |
| DOC-401 | Acceptance Test Plan                | Planned  | —       | docs/testing/acceptance_test_plan.md                     |
| DOC-500 | Installation Guide                  | Planned  | —       | docs/operations/installation.md                          |
| DOC-501 | Deployment Guide                    | Planned  | —       | docs/operations/deployment.md                            |
| DOC-502 | Monitoring Guide                    | Planned  | —       | docs/operations/monitoring.md                            |
| DOC-503 | Troubleshooting Guide               | Planned  | —       | docs/operations/troubleshooting.md                       |

---

# Architecture Decision Records

Architecture Decision Records (ADRs) document significant engineering decisions.

Each ADR records:

* Context
* Decision
* Alternatives Considered
* Consequences

Initial ADRs planned:

| ID       | Title                        | Status  |
| -------- | ---------------------------- | ------- |
| ADR-0001 | Overall Project Architecture | Planned |
| ADR-0002 | Local AI Strategy            | Planned |
| ADR-0003 | Production Inference Server  | Planned |
| ADR-0004 | Edge vs Server Inference     | Planned |
| ADR-0005 | MQTT Messaging Strategy      | Planned |

---

# Knowledge Base

The following approved documents should be included in the Open WebUI Knowledge Base:

* Project Charter
* Project Vision
* Project Roadmap
* Homelab Environment
* Hardware Inventory
* Software Requirements Specification

Additional documents should be added only after approval.

---

# Repository Structure

The documentation hierarchy is:

```text
docs/
├── project/
├── requirements/
├── architecture/
├── design/
├── decisions/
├── testing/
├── operations/
└── research/
```

Each document should reference related documents where appropriate to maintain traceability across the project.

---

# Change Management

All approved documentation shall be maintained under Git version control.

Changes to approved documents should:

1. Be reviewed before approval.
2. Be committed with descriptive commit messages.
3. Update the document version when appropriate.
4. Replace the previous version in the Open WebUI Knowledge Base after approval.

The Git repository serves as the authoritative source for document history.
