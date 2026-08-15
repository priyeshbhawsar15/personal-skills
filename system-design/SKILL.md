---
name: system-design
description: Use when designing software systems, service architectures, technical specifications, implementation-ready designs, APIs, data models, or system-design documents from product requirements.
---

# System Design

Create a decision-complete design that a coding agent can implement without silently filling in material gaps.

## Non-negotiable design gate

Do not finalize a design while a material requirement is ambiguous, missing, contradictory, or undecided. Ask the user to clarify or decide it, even when asked to “make reasonable assumptions” or to work quickly.

Material unknowns include: users and permissions; primary flows and success criteria; scale, latency, availability, and consistency; data ownership and retention; integrations; authentication, authorization, privacy, and compliance; budget and deployment constraints; and technology choices that affect interfaces or operations.

You may record low-impact defaults only after stating them. Never make a high-impact product or technical decision on the user’s behalf.

## Workflow

1. Extract stated requirements into functional, non-functional, constraints, and open-decision lists. Trace each final design decision to a requirement or an explicit user choice.
2. Ask concise, targeted questions for every material open decision. If technology is unspecified, offer 2–3 viable options, state trade-offs, recommend one, and wait for confirmation.
3. Define bounded components with a single responsibility. For every component, state ownership, interfaces, dependencies, technology, storage/database (or “none”), scaling model, and failure behavior.
4. Model data and behavior before writing the final artifacts. For every entity, workflow, background job, integration, and externally visible process, decide whether it is stateful. If it is, define its lifecycle inline with that model:
   - initial, intermediate, and terminal states;
   - valid transitions, trigger/actor, guards, side effects, timeout/retry behavior, and invalid-transition handling;
   - persistence, idempotency, audit, and recovery requirements.
   State explicitly when a component has no lifecycle model.
5. Produce both required artifacts, then complete the parity and link validation checklist. Do not hand off until they agree.

## Required artifacts

Write both files under `docs/system-design/` using the same slug:

- `<slug>.md` is the detailed, version-controlled specification.
- `<slug>.html` is a self-contained, accessible, interactive document with the same information.

Markdown must contain Mermaid architecture, data-flow/sequence, and applicable lifecycle diagrams. HTML must use descriptive labeled inline SVG/icons in its architecture map. Every clickable component node links to that component’s section; each node visibly identifies its technology and database/storage choice. Use anchors and a table of contents to navigate components, APIs/events, schemas, lifecycles, dependencies, risks, and acceptance criteria. Do not rely on external assets or remote JavaScript.

## Specification structure

Use this structure in both artifacts; omit a section only when it is demonstrably irrelevant and say why.

1. Executive summary and scope boundaries
2. Requirements, assumptions, confirmed decisions, and traceability
3. Architecture: diagram, components, responsibilities, interfaces, dependencies, tech stack, and storage
4. Core flows: request/data/event sequence, consistency and idempotency boundaries
5. API and event contracts: authentication, inputs, outputs, errors, versioning, and ownership
6. Data model: schema/entity definitions, keys, constraints, indexes, ownership, retention, and migrations
7. Stateful behavior integrated with the relevant component/flow: lifecycle diagrams and transition tables
8. Security, privacy, permissions, abuse controls, and auditability
9. Failure modes, retries, degradation, recovery, and operational runbooks
10. Deployment, environments, scalability, observability, cost-sensitive choices, and SLOs
11. Test plan, acceptance criteria, rollout/rollback, and implementation sequence

## Manual synchronization and validation

Markdown and HTML are manually maintained but must be equally dense. Before handoff, verify:

- Every requirement has a design decision, an explicit user choice, or an out-of-scope rationale.
- Both files contain every component, interface, endpoint, event, schema, lifecycle transition, dependency, risk, and acceptance criterion.
- Each stateful model includes states, transitions, triggers, guards, side effects, invalid transitions, retries/timeouts, and recovery.
- Every HTML architecture node links to an existing detailed section, and all internal links/anchors resolve.
- Mermaid syntax is valid and all diagrams match the written interfaces and lifecycle behavior.
- No high-impact assumption remains unconfirmed.

## Common mistakes

| Mistake | Required response |
|---|---|
| “Make reasonable assumptions” hides a material decision | Ask for the decision; provide options and a recommendation. |
| A component has only a name and stack | Add responsibility, contracts, dependencies, data ownership, failure behavior, and operational role. |
| Lifecycle is a detached list of statuses | Model it beside the owning component/flow, with transitions and effects. |
| HTML is a visual summary of Markdown | Add the same implementation detail and validate parity. |
| Diagram nodes do not navigate | Add stable anchors and verify each target. |

## Minimal example

For an order component, define `draft → submitted → paid → fulfilled → completed` plus terminal `cancelled` and `refunded` states. State that payment-webhook confirmation triggers `submitted → paid`, requires an idempotency key, writes an audit event, and rejects invalid transitions such as `fulfilled → paid`.
