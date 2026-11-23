# Flowork

**A real-estate operations platform connecting customer relationships, properties and the work of an agency.**

[Open the application](https://flowork.app.br) · [All projects](https://github.com/alisson539/ai-product-portfolio)

| Role | Stage | Focus |
| --- | --- | --- |
| Product-development partner and hands-on full-stack builder | Partner-agency pilot; pre-commercial launch | Vertical SaaS, connected operations and AI-assisted service |

## Context

A property agency's work does not stop at capturing a lead. The team needs to connect that person to properties, appointments, follow-ups, negotiations and contracts, while managers need a view of the operation.

Flowork is being developed with two partners, including an experienced agency owner. The product brings these workflows into a shared environment instead of treating the CRM, property catalogue and service inbox as unrelated tools. I work across product development, implementation and integrations; this is a partnership, not a solo client website.

## Implemented product areas

| Area | Application capabilities |
| --- | --- |
| Customer relationships | Leads, customer records, service follow-up and configurable pipeline stages |
| Property operations | Property catalogue, search and property-related records |
| Sales workflow | Appointments and visits, negotiations, proposals and contracts |
| Team coordination | Calendar, organizational structure and role-based module access |
| Management | Operational dashboards and performance reports |
| Communication | Conversation workspace, channel integrations and AI-assisted customer service |
| Internal enablement | Training content and progress tracking |

These areas describe the implemented application surface. The product is still being refined in its partner-agency pilot; they are not a claim of market-wide adoption or a completed commercial rollout.

## Product and engineering decisions

### Connect the workflow, not just the screens

Customer service, property records and the sales process need to stay connected as the work moves between people. The application is organized around that operational continuity, with shared records and access rules across modules.

```mermaid
flowchart LR
    A[Enquiry or lead] --> B[Customer relationship]
    B --> C[Property selection]
    C --> D[Appointment or visit]
    D --> E[Negotiation]
    E --> F[Contract]
    G[Team coordination and reporting] --- B
    G --- E
```

*A high-level product journey, not the internal data model or assignment logic.*

### AI assistance lives inside an operational process

The service workflow includes configurable AI assistance alongside human handling. Qualification, appointment requests and common questions are useful only when they connect to follow-up and a clear handoff, rather than ending in an isolated chat.

### A shared platform still needs different access

The application includes organizational and module permissions so a connected product does not imply identical access for every person. The public case describes that boundary without disclosing its internal configuration.

## Current delivery

Flowork is used and tested by a partner's agency. It has not yet launched commercial sales. Pilot feedback informs ongoing development; the broader release remains in progress.

**Technology:** TypeScript, React, Vite, Node.js, Express, PostgreSQL and LLM integrations.

## Public access

[Flowork](https://flowork.app.br) is the application entry point; the operational workspace requires authorized access.

This repository contains the public case study. Source code, agency records, proprietary workflows, prompts and commercial strategy remain private.
