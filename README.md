# Industrial Ticket Management App (Architecture Case Study)

> Integrated solution architecture for prioritizing and managing shift maintenance notifications and operational tickets.

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Code](https://img.shields.io/badge/code-architecture%20case%20study-blue)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-data-4285F4)
![SharePoint](https://img.shields.io/badge/SharePoint-storage-0078D4)
![Power Apps](https://img.shields.io/badge/Power%20Apps-UI-742774)

> **Note on Open-Source Implementation:** For a full, reproducible open-source implementation with executable code, MySQL schema migrations, RBAC, immutable audit trails, and automated tests, see **Enterprise Maintenance Platform**.

---

## Confidentiality & Scope Notice

> **Note:** This repository serves exclusively as an architectural and technical documentation case study.

Due to confidentiality agreements and intellectual property protection, proprietary source code, production data, credentials, internal ETL scripts, and sensitive corporate configurations are **not** included in this repository.

---

## Project Overview

The **Industrial Ticket Management App** was designed to centralize, structure, and prioritize shift-level maintenance notifications and operational requests.

The architecture integrates data from **ERP/SAP and legacy systems**, processes and scores records via a **Python ETL pipeline**, and surfaces a unified prioritized queue in **Microsoft Power Apps** so shift coordinators can triage and track work until closure.

---

## Challenges Addressed

- **Unified Queue**: Consolidates maintenance notifications from SAP and legacy sources into a single operational view.
- **Dynamic Prioritization**: Applies criticality scoring rules to rank demands per shift.
- **Traceability**: Tracks priority overrides, status changes, and completed work orders.
- **Faster Decision-Making**: Eliminates switching across disconnected operational tools.

---

## Solution Architecture

```mermaid
flowchart LR
    A["Data Sources<br/>ERP / Legacy Systems"] --> B[("Google Cloud<br/>Raw Data")]
    B --> C["Python ETL Pipeline<br/>NumPy · Pandas · Polars"]
    C --> D[("SharePoint<br/>Curated Lists")]
    D <--> E["Power Apps<br/>Operational UI"]
    E --> F["Closure in ERP"]
```

| Layer | Responsibility |
| :--- | :--- |
| **Google Cloud** | Stores raw extracted snapshots for downstream processing |
| **Python** | Ingestion, cleaning, enrichment, and criticality scoring |
| **SharePoint** | Curated operational list storage and Power Apps integration |
| **Power Apps** | Shift coordination UI for triage, priority adjustments, and tracking |
| **ERP / SAP** | System of record and final work-order closure |

---

## Operational Workflow & Prioritization

1. A maintenance notification is created in the source ERP.
2. Raw data is staged in cloud storage and processed by the five-stage Python pipeline (`Extract -> Clean -> Enrich -> Score -> Publish`).
3. Curated items are published to SharePoint and displayed in Power Apps with criticality tiers:
   - **High**: Immediate action required
   - **Medium**: Scheduled within the current shift
   - **Low**: Deferred to the next planned maintenance window
4. Coordinators review/adjust priorities, maintenance executes the task, and closure is synced back to the ERP.

---

## Security, Governance & Data Quality

- **Access Control**: Least-privilege IAM roles in GCP, SharePoint list permissions, and role-based access in Power Apps.
- **Credential Hygiene**: Zero secrets or credentials stored in source control.
- **Traceability**: Logs priority changes, status transitions, actor, and timestamps.
- **Data Quality**: Field standardization, deduplication, and schema validation prior to publishing.

---

## Confidentiality & License

This architectural case study contains zero proprietary code, corporate identifiers, or operational data.  
All content is intended solely for architectural documentation and portfolio presentation.
