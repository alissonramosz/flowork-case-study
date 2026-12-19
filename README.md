# Flowork

**A CRM with built-in AI for real-estate agencies: from the lead to the signed contract, in one flow.**

[Website](https://flowork.app.br) (Portuguese) · [Sign in](https://flowork.app.br/entrar) · [All projects](https://github.com/alissonramosz/ai-product-portfolio)

<p align="center">
  <a href="https://flowork.app.br"><img src="assets/landing.jpg" alt="Flowork website: 'Do lead ao contrato, num só fluxo.' (From the lead to the contract, in one flow.)" width="760"></a>
</p>

| Role | Stage | Focus |
| --- | --- | --- |
| Product-development partner and hands-on full-stack builder | Pilot at Imobgreen (partner's agency); pre-commercial launch | Vertical SaaS, connected operations and AI-assisted service |

## What it is

Flowork keeps an agency's sales operation in one system: leads and customer conversations, the property catalog, the calendar, proposals and contracts, the agency's own website and the results dashboards. AI works inside that process rather than beside it: it suggests the next reply in a conversation and reads a developer's PDF price list into unit inventory, which the user reviews before applying it.

It is built with two partners, one of them an experienced agency owner, so the product is shaped by how an agency really works. I work across product development, implementation and integrations; this is a partnership, not a solo client website.

## From lead to contract

1. **The lead arrives** from WhatsApp, Instagram, Facebook or a listing ad and goes straight to the right broker's queue.
2. **The conversation** keeps its history in the customer record, and the AI suggests the next reply: the broker checks it and sends.
3. **The visit** is one card with customer, property and time, and the appointment goes to the broker's Google Calendar.
4. **The proposal and contract** live in the same record, with the signature progress visible through to "signed".

<p align="center">
  <img src="assets/lead-to-contract.gif" alt="Animated walkthrough: a lead arrives, the AI suggests a reply, the visit is scheduled and the contract moves to signed" width="720">
</p>

<sub>Walkthrough recorded from the public website, which demonstrates each feature with animated mockups and invented data (in Portuguese).</sub>

## What the product covers

| Area | What it does |
| --- | --- |
| Leads and customers | From entry to the right broker, without spreadsheets; the portfolio of people and companies with everything already discussed |
| Conversations | WhatsApp conversations and their history in one place, with AI-suggested replies; e-mail kept in the customer's history |
| Property catalog | The full portfolio, including launches and condominiums; photos, floor plans and map on one sheet; PDF price lists read by AI into unit inventory, reviewed before applying |
| Agency website | Theme, colors and content managed in a CMS, with preview and publishing; it follows the catalog |
| Integrations | WhatsApp, Instagram, Facebook, OLX Group listings and Google Calendar |
| Sales workflow | Calendar of visits and tasks, a funnel of proposals and negotiations, contracts with signature progress |
| Management | Results by broker, by development and by unit; accounts, payouts and cash flow |
| Team | Module-level permissions so each person sees only what they need; training content and recorded team meetings |

<table>
  <tr>
    <td width="33%"><img src="assets/catalog.jpg" alt="Property catalog: a price-list PDF read into a unit table, 42 units in the catalog" width="100%"></td>
    <td width="33%"><img src="assets/site.jpg" alt="The agency website: theme, colors and content, with a preview and the site published" width="100%"></td>
    <td width="33%"><img src="assets/dashboard.jpg" alt="Results dashboard: sales by broker, by development and by unit" width="100%"></td>
  </tr>
  <tr>
    <td><sub>Catalog and price lists</sub></td>
    <td><sub>The agency's website</sub></td>
    <td><sub>Results dashboard</sub></td>
  </tr>
</table>

The product site also announces AI enhancement of property photos as coming soon; it is not part of what is described here.

These areas describe the product as presented on its public website. It is still being refined in a partner-agency pilot; the list is not a claim of market-wide adoption or a completed commercial rollout.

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

The [website](https://flowork.app.br) presents the product in Portuguese, and [Sign in](https://flowork.app.br/entrar) opens the real application, whose operational workspace requires an authorized account and is not shown here. Public legal pages: [Terms of use](https://flowork.app.br/termos-de-uso) and [Privacy](https://flowork.app.br/privacidade).

<p align="center">
  <img src="assets/sign-in.jpg" alt="Flowork public sign-in page" width="520">
</p>

This repository contains the public case study. Source code, agency records, proprietary workflows, prompts and commercial strategy remain private.
