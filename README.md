# Flowork

**A real-estate operations platform connecting customer relationships, properties and the work of an agency.**

[Open the application](https://flowork.app.br) · [All projects](https://github.com/alissonramosz/ai-product-portfolio)

| Role | Stage | Focus |
| --- | --- | --- |
| Product-development partner and hands-on full-stack builder | Pilot at Imobgreen (partner's agency); pre-commercial launch | Vertical SaaS, connected operations and AI-assisted service |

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

## Real development problems and decisions

### Conversation attachments depended on the server that received them

**Problem:** attachments saved only on an application server's local disk were tied to that instance. A replacement server or another instance handling the next request could not rely on having the same file.

**Decision and implementation:** move the normal upload path to shared private object storage, while retaining a compatibility read path for earlier attachments. Keep the storage change behind the existing application behavior rather than requiring users to recreate their conversations.

**Resulting behavior:** uploads stored in shared storage can be retrieved independently of the instance that accepted them. The change separates media persistence from the lifetime of one application process; it is not a claim that every legacy local file was automatically migrated.

### Live updates stopped at the boundary of one application process

**Problem:** conversation events delivered only inside one process did not reach users connected through another instance. Sharing the same business data was not enough to share the real-time notification.

**Decision and implementation:** add cross-instance event propagation behind the existing browser event interface. Identify the event origin so an instance does not echo its own update back to the same clients.

**Resulting behavior:** conversation updates can reach clients connected through another running instance, without changing the browser's event contract. This is an implementation improvement, not a measured claim of fault-free or exactly-once delivery.

## Current delivery

Flowork is being tested with Imobgreen, an established real-estate agency owned by one of the partners. It has not yet launched commercial sales. Pilot feedback informs ongoing development; the broader release remains in progress.

## Technical implementation

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Operational interface | TypeScript, React, Vite | Connected workspaces for agency staff and managers |
| Application services | Node.js, Express | APIs, workflow modules and integration boundaries |
| Relational data | PostgreSQL, SQL | Persistent business records and relationships across the operation |
| Service integrations | External APIs and LLM integration | Communication and AI assistance within the application workflow |

```mermaid
flowchart LR
    A[Team workspace] --> B[Application services]
    B --> C[Relational data]
    B --> D[External integrations]
```

*A conceptual component view; it omits internal rules, schemas, prompts and deployment details.*

My work spans the interface, server-side modules and relational-data operations. The engineering concerns include module boundaries, permissions and maintaining a connected workflow when an external integration is involved.

[Development workflow](https://github.com/alissonramosz/ai-product-portfolio#development-workflow)

## Public access

[Flowork](https://flowork.app.br) is the application entry point; the operational workspace requires authorized access.

<p align="center">
  <img src="assets/entry-point.jpg" alt="Flowork public sign-in page" width="520">
</p>

<sub>Public sign-in page, captured on 23 November 2026. The operational workspace requires an account and is not shown.</sub>

This repository contains the public case study. Source code, agency records, proprietary workflows, prompts and commercial strategy remain private.
