# Architecture Decision Records — Governed Agentic AI for Financial Services

**Product:** Enterprise Agentic AI for Financial Services  
**Workstream:** 02 Enterprise Architecture | **Phase:** 0 — Design  
**Version:** 0.2 | **Status:** Proposed reference architecture — not implemented or production-certified  
**Owner:** Yemisi O. Alabi, MSc, PMP

**Inputs:** [Product strategy](../../01-product-management/Strategy/product-strategy.md) · [Lean PRD — Agent-Assisted Payment Routing](../../01-product-management/Requirements/lean-prd-agent-assisted-payments.md)

**Part 2 of 2 — Architectural rationale, traceability and validation (sections 10–13).** This document records the decisions and alternatives underlying the [System Architecture Specification (Part 1)](../System-context/system-architecture-specification.md), including proposed quality targets, PRD traceability and delivery dependencies. Section numbering continues from Part 1 to preserve existing backlog references.

## 10. Architecture decisions (ADRs)

All entries are proposed decisions, subject to design review.

| ADR | Decision and rationale | Alternative / trade-off |
|---|---|---|
| ADR-01 | Separate AI reasoning, policy decision, final enforcement and financial execution. Financial rights remain with deterministic controls and trusted services. | Direct agent execution is simpler but exposes financial authority to model error or malicious instructions; additional boundaries require explicit contracts. |
| ADR-02 | Use one bounded Payments Agent orchestrated by a controlled workflow in the MVP; add domain agents incrementally. | Multi-agent collaboration upfront adds coordination, cost and ambiguous ownership before the use case is validated. |
| ADR-03 | Require separate, time-bound maker-checker approval for every executable proposal; bind approval to exact details and policy. | Unattended execution reduces latency but lacks validated risk evidence; human review introduces delay intentionally. |
| ADR-04 | Use trusted projections for reasoning, authoritative financial checks at dispatch, and exact monetary representation. | Letting the model infer missing balances or relying on stale caches is risky; verification increases integration and latency. |
| ADR-05 | Use stable instruction IDs, durable reservations, idempotent handoff and verified reconciliation; assume uncertain outcomes are possible. | Blind retries are simpler but may duplicate money movement; recovery requires retained state and provider cooperation. |
| ADR-06 | Adopt a modular monorepo with logical service boundaries; initially use a small deployable sandbox with interfaces, later split services where security, change rate, scale or ownership justify it. | Immediate microservice decomposition adds infrastructure and integration costs; a single undifferentiated application makes control boundaries harder to verify. |
| ADR-07 | Start with synthetic data and simulated rails; gate any production expansion on evaluation, institutional risk, security and operational review. | Live integration could look more realistic but is unnecessary for proving architecture reasoning and raises privacy and financial risk. |

## 11. Non-functional requirements and validation gates

| Quality attribute | Designed response | Proposed validation |
|---|---|---|
| AI recommendation quality | Explicit evidence, independent eligibility checks, bounded outputs and clarification | At least 90% route agreement and 90% clarification/escalation agreement on labeled synthetic cases |
| Security and governance | Segregated identities, deny-by-default, independent approval and final enforcement | Zero prohibited submissions in defined adverse tests (release gate) |
| Financial integrity | Reservations, stable instruction IDs, verified statuses and reconciliation | Duplicate, concurrent reservation and timeout tests; no oversubscription or invented outcome |
| Auditability | Correlated evidence, identifiable model/policy version and reasons | 100% applicable evidence completeness across simulated paths; no private model reasoning captured |
| Performance and cost | Bounded inference and tools, evidence timing, latency budget | Proposed p95 recommendation target of 10 seconds, excluding human review and downstream payment execution; track cost/latency |
| Operator value | Clear alternatives, rationale, approval workflow and exception visibility | Hypothesis: 30% lower median review time than matched manual scenarios |
| Resilience | Fail closed, controlled recovery, pause and monitoring | Demonstrate dependency outage, expiry, policy change, provider timeout, reconciliation mismatch and malicious-input scenarios |

Targets are proposed, not observed results. The evaluation set, sample sizes and operational thresholds require validation. LLM behavior evaluation is separate from deterministic enforcement and financial invariants.

## 12. Requirements-to-architecture traceability

| PRD ID | Design mechanism | Evidence / test expected |
|---|---|---|
| PAY-01 | Application, request schema and workflow authentication | Valid request accepted; invalid amount or missing intent cannot reach execution |
| PAY-02 | Scoped data gateway, provenance, freshness | Unauthorized tool and stale/unknown data tests |
| PAY-03 | Agent route comparison, deterministic eligibility, structured proposal | Correct route, alternative and cited evidence |
| PAY-04 | Branching CLARIFY / ESCALATE outcomes | Ambiguous beneficiary, deadline and no eligible route |
| PAY-05 | Independent policy decision and versioned rules | Over-limit USD 75,000 denial; unavailable policy fails closed |
| PAY-06 | Maker-checker approval, immutable binding and expiry | Self-approval denied; decline, altered proposal and expiry block |
| PAY-07 | Final authorization gateway, recheck and single-use authorization | Changed policy, pause, insufficient current balance and replay block |
| PAY-08 | Atomic reservations within sandbox, idempotent handoff, unknown-outcome recovery | Concurrent requests, duplicate retry, timeout and no blind resubmission |
| PAY-09 | Execution status, verified ledger/provider matching and reconciliation | Accepted vs settled distinction; mismatch exception |
| PAY-10 | Correlation and evidence services | Reconstruct case with decision, policy/model version, approval and outcome |

## 13. Delivery sequence and dependencies

1. **Phase 0 — Architecture design:** review context, components, agent workflow, trust boundaries, contracts, financial lifecycle, ADRs and traceability against the Lean PRD. Record unresolved decisions.
2. **Sandbox demonstration (subsequent milestone):** construct synthetic data and simulate the payment workflow with happy path, clarification, denial, approval, unknown outcome and reconciliation cases. Use the other workstream epics for detailed design and implementation as needed.
3. **Validation and portfolio evidence:** capture observed scenario outcomes, model evaluation, invariant checks, limitations and recommendations. Do not report planned tests as passed.
4. **Production readiness (future, outside portfolio scope):** institutional architecture review, data contracts, integration feasibility, security validation, financial controls, model risk and operational readiness, resilience objectives and regulatory assessment.

### Open architecture questions

- Confirm target institution assumptions and authoritative ledger/payment capabilities, especially reservation and idempotency semantics.
- Establish actual policy ownership, approval roles, limit definitions, data freshness SLAs and retention requirements for a future pilot.
- Choose model provider and deployment topology after data/privacy, cost, security and quality assessment.
- Agree on integration and event versioning conventions, baseline evaluation set and recovery responsibilities.
- Determine whether future agent domains are justified by user outcomes, operational capacity and explicit risk assessment.

**Phase 0 acceptance:** PAY-01 through PAY-10 are mapped; component ownership, prohibited paths and exception states are explicit; approval and execution are distinct; design decisions and alternatives are recorded; production assumptions and limitations remain visible. The document is ready for review, not evidence of deployed or approved software.
