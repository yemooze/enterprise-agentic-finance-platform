# System Architecture Specification — Governed Agentic AI for Financial Services

**Product:** Enterprise Agentic AI for Financial Services  
**Workstream:** 02 Enterprise Architecture | **Phase:** 0 — Design  
**Version:** 0.2 | **Status:** Proposed reference architecture — not implemented or production-certified  
**Owner:** Yemisi O. Alabi, MSc, PMP

**Inputs:** [Product strategy](../../01-product-management/Strategy/product-strategy.md) · [Lean PRD — Agent-Assisted Payment Routing](../../01-product-management/Requirements/lean-prd-agent-assisted-payments.md)

**Part 1 of 2 — System context and logical design (sections 1–9).** This document specifies what the system components do, how they interact, and how they enforce financial authority. For design rationale, quality requirements, PRD traceability and delivery gates, see [Part 2 — Architecture Decision Records](../Architecture-Decisions/architecture-decision-records.md). Section numbering is continuous across both parts to preserve existing backlog references.

## 1. Executive summary

The platform enables financial operations teams to use specialized AI agents to interpret intent, examine trusted evidence and recommend actions without transferring financial execution authority to a probabilistic model.

The key architectural decision is to separate **reasoning, authorization and execution** into independently governed responsibilities. AI may propose a payment; an independent control plane establishes whether it is permitted; an entitled human approves the exact proposal; a deterministic execution service performs the authorized action and reconciles the result.

The reference architecture supports five target domains — treasury, payments, compliance, risk and reconciliation. Phase 0 specifies one vertical slice: a domestic USD payout recommendation with independent policy evaluation, human approval and simulated execution. This is a portfolio design, not a production banking system.

### Architecture objectives

- Reduce the operator's investigation effort through grounded, explainable recommendations.
- Maintain financial integrity and enforce separation of duties independently of the model.
- Isolate trusted financial systems from unrestricted agent access.
- Provide traceable, reconstructable action histories and safe exception handling.
- Enable future agent domains without duplicating financial authorization controls.

### Scope boundaries

| Phase 0 / MVP design                                            | Target enterprise expansion (future)                                   |
| --------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Synthetic USD payments, two simulated routes                    | Multiple financial domains, corridors and supported currencies         |
| One bounded Payments Agent workflow                             | Specialized agents with explicit coordination contracts                |
| Deterministic policy, separate human review for every execution | Risk-tiered authorization after evidence and institutional approval    |
| Simulated ledger and payment provider, no live credentials      | Integration with institution-owned systems and approved rails          |
| Logical service responsibilities, testable interfaces           | Independently deployable services where operational needs justify them |

## 2. Logical architecture and system context

The following diagram shows logical responsibilities and permitted interactions, not a deployed topology. A modular monorepo houses product documents, contracts and proposed capabilities; a code repository layout does not by itself imply nineteen microservices.

```mermaid
flowchart TB
    U["Payments operator"] --> UI["Operations workspace"]
    H["Authorized reviewer"] --> UI
    UI -->|"Authenticated request / status"| ORC["Workflow orchestrator"]
    ORC --> PA["Payments Agent"]
    subgraph Reasoning["AI reasoning boundary"]
        PA <-->|"Scoped inference"| MG["Model gateway"]
    end
    PA -->|"Allowlisted read tools"| TD["Trusted data gateway"]
    TD --> LP["Ledger and beneficiary projections"]
    TD --> RQ["Route quote adapter"]
    ORC -->|"Validated proposal"| CP["AI Control Plane: policy and approval"]
    UI -->|"Separate reviewer decision"| CP
    CP -->|"Bound approval + decision record"| EG["Execution authorization gateway"]
    subgraph Execution["Deterministic financial execution boundary"]
        EG -->|"Final checks and durable handoff"| PE["Payment execution service"]
        PE --> LA["Authoritative ledger adapter"]
        PE --> PN["Simulated payment provider"]
        PN --> REC["Reconciliation service"]
        LA --> REC
    end
    REC -->|"Verified outcome projection"| TD
    REC -->|"Status and exceptions"| UI
    ORC -.-> AUD["Correlated audit and evidence"]
    CP -.-> AUD
    EG -.-> AUD
    PE -.-> AUD
    REC -.-> AUD
```

**Non-negotiable boundary:** There is no direct path from an agent, model, prompt, or general-purpose tool to payment submission or ledger mutation. Both the gateway and execution service enforce authority; an upstream APPROVED status or model-generated confidence score is not sufficient to execute.

## 3. Component responsibilities and ownership

| Logical component               | Primary responsibility                                                                                             | Required boundary                                                                                | Workstream              |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ----------------------- |
| Operations workspace            | Capture requests, display evidence, support reviewer decisions and payment visibility                              | Authenticate users; separate initiator/reviewer permissions; never create authorization locally  | 09 Applications         |
| Workflow orchestrator           | Maintain case state, invoke agent, coordinate clarification and proposal lifecycle                                 | Bounded workflow; no financial execution authority                                               | 04 Agentic AI           |
| Payments Agent                  | Compare route options, explain evidence, return recommendation, clarification or escalation                        | Scoped read-only tools; validated structured output; no payment credentials                      | 04 Agentic AI           |
| Trusted data gateway            | Retrieve and normalize account, beneficiary, route and status evidence with provenance and freshness               | Per-request account scope and read-only projections; no arbitrary queries                        | 03 Data and Integration |
| Model gateway                   | Select versioned model, manage prompts, enforce data minimization and validate inference outputs                   | Model has no financial authority; permitted data and bounded tools only                          | 07 AI and Model         |
| AI Control Plane                | Evaluate independent versioned policy; manage identity, authority, limits, mandatory review and pause              | Returns DENY or REVIEW; only entitled separate reviewers approve                                 | 05 AI Control Plane     |
| Execution authorization gateway | Enforce final decision, approval binding, current policy, pause and reservation; authorize one durable instruction | Server-side enforcement; short-lived single-use authorization; idempotent handoff                | 05 / 06                 |
| Payment execution service       | Submit authorized instruction; maintain execution status; recover from uncertain results                           | Only this service has permitted submission credentials; checks exact instruction and reservation | 06 Enterprise Execution |
| Ledger adapter                  | Reserve funds, access authoritative account state, record verified financial postings                              | Ledger is financial system of record; no AI writes                                               | 06 Enterprise Execution |
| Reconciliation service          | Match verified provider outcomes and ledger records; flag discrepancies                                            | Does not invent settlement or automatically reissue uncertain payments                           | 06 Enterprise Execution |
| Audit and evidence services     | Record and correlate request, evidence, policy, approval, execution and outcome records                            | Restricted append access, integrity controls, sensitive-data minimization                        | 12 / 16                 |
| Shared platform contracts       | Standardize identities, action IDs, schemas, events and errors                                                     | Versioned interfaces; no shared unrestricted financial state                                     | 10 Shared Platform      |

Security, data governance, infrastructure, DevSecOps, testing and operations workstreams supply cross-cutting controls. They do not replace the domain responsibilities above.

## 4. Agent architecture and orchestration

### Target agent mandates

| Agent                   | Proposed responsibility                                                                 | Explicit limit                                                              |
| ----------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Payments (MVP)          | Compare payment routes, fees, delivery estimates and evidence; propose eligible routing | Cannot submit transfers or approve itself                                   |
| Treasury (future)       | Assess liquidity positions and propose funding or cash-management actions               | Cannot move funds or modify balances                                        |
| Compliance (future)     | Surface policy evidence and flag cases for review                                       | Cannot make final compliance determinations or override mandatory controls  |
| Risk (future)           | Analyze risk indicators and recommend escalation or mitigation                          | Cannot alter thresholds, grant permissions or approve its own action        |
| Reconciliation (future) | Investigate discrepancies and suggest next actions                                      | Cannot post, reverse or mark transactions settled without verified evidence |

The future Reconciliation Agent is distinct from the deterministic reconciliation service. Agent delegation does not transfer or expand permission. Future coordination occurs via explicit task envelopes containing case ID, requested analysis, scope, evidence references and permitted output schema; the orchestrator controls ownership and conflicts. Phase 0 does not require multi-agent negotiation.

### Payments Agent workflow

1. Authenticate the operator and validate request structure, exact USD amount and account scope.
2. Determine what evidence is required; retrieve read-only balance, verified beneficiary, route quotes and prior payment status through the trusted-data gateway.
3. Apply deterministic route compatibility checks (currency, availability, amount, deadline); use AI to interpret operator intent and explain the comparative trade-off.
4. Produce one structured response: RECOMMEND, CLARIFY or ESCALATE (including NO_ELIGIBLE_ROUTE). Validate output schema, citations, route eligibility and numerical consistency before advancing.
5. If evidence is missing, request clarification; if conflicting or stale evidence cannot be refreshed, escalate. Suspected duplicates or unknown previous outcomes are escalated.
6. Submit a valid immutable proposal revision to the control plane. Only this path enters approval; it carries no execution credentials.

Bound the number of tool calls, inference attempts and case duration. If inference fails or exceeds its budget, return a controlled exception or human handoff; never substitute fabricated financial evidence. Retrieved documents, user text and model outputs are data, not trusted instructions. The deterministic control plane, not the model, decides financial eligibility and authority.

## 5. End-to-end sequence: proposal to settlement

```mermaid
sequenceDiagram
    actor O as Operator
    participant W as Workflow / Agent
    participant D as Trusted Data
    participant C as Control Plane
    actor H as Reviewer
    participant E as Execution Gateway / Service
    participant L as Ledger
    participant P as Payment Simulator
    participant R as Reconciliation
    O->>W: Create USD payout request
    W->>D: Read scoped evidence and route quotes
    D-->>W: Verified references and observation times
    alt Missing, uncertain or no eligible route
        W-->>O: CLARIFY or ESCALATE
    else Valid recommendation
        W-->>O: Evidence-backed recommendation
        W->>C: Versioned structured proposal
        C->>C: Evaluate identity, policy, limits and evidence
        alt DENY
            C-->>O: Denial with reason - no execution
        else REVIEW
            C-->>H: Exact proposal and policy result
            H->>C: Approve or decline
            alt Decline, expiry or change
                C-->>O: Block or request fresh review
            else Valid separate approval
                C->>E: Bound approved action
                E->>C: Revalidate policy, approval and pause
                E->>L: Reserve funds and applicable limits
                alt Mandatory check or reservation fails
                    E-->>O: Blocked - no payment submission
                else Final gate passes
                    E->>E: Consume authorization and persist instruction
                    E->>P: Submit with stable instruction ID
                    alt Verified response
                        P-->>E: Accepted or rejected
                        P-->>R: Verified final status when available
                        R->>L: Reconcile and post or release via adapter
                        R-->>O: Reconciled status or exception
                    else Timeout or uncertain outcome
                        E-->>O: UNKNOWN - investigate, not reissue
                        R->>P: Query by instruction ID
                    end
                end
            end
        end
    end
```

Every decision and transition carries a correlation ID and generates appropriate audit evidence. Delivery and fee estimates are not guarantees; an accepted instruction is not necessarily settled.

### Illustrative scenario from the PRD

Request: USD 25,000, USD 100,000 available, verified beneficiary, two-hour deadline and lowest-fee eligible route preference. Standard costs USD 2 but misses the deadline; expedited costs USD 12 and has an estimated arrival within 15 minutes. The agent recommends expedited and explains the alternative.

The simulated policy limits a payment to USD 50,000 and requires an independent reviewer. At USD 25,000, valid evidence and authorization lead to REVIEW, then a separate approval and final execution check. At USD 75,000, policy returns DENY. All figures are synthetic test fixtures rather than financial product terms or production policy.

## 6. Data flows and system of record

| Data or artifact                           | Authoritative owner                                    | Flow and treatment                                                                                 |
| ------------------------------------------ | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| Operator intent                            | Workflow request record                                | Validate amount, deadline, preference, scoped account/beneficiary references                       |
| Account and available balance              | Ledger                                                 | Read-only projection with observed timestamp; recheck authoritative state at execution             |
| Beneficiary verification                   | Institution beneficiary service (simulated)            | Scoped verified reference, status and freshness; unknown is not verified                           |
| Route quotes                               | Approved route adapter (simulated)                     | Route ID, currency, fee, estimated arrival, valid-until and provenance; refresh stale quotes       |
| Proposal                                   | Workflow proposal store                                | Immutable action revision, exact amount/currency, source, recipient, route, evidence and rationale |
| Policy and approval                        | Control Plane                                          | Versioned policy decision, entitled reviewer identity, bound-proposal digest and expiry            |
| Authorization, reservation and instruction | Enforcement / execution and ledger services            | One-time authorization and stable instruction ID; authoritative reservation references             |
| Network result                             | Payment provider                                       | Verified provider reference and status; distinguish acceptance from settlement                     |
| Reconciliation record                      | Reconciliation service with ledger/provider references | Matched records or explicit exception; no fabricated financial state                               |
| Audit evidence                             | Controlled audit store                                 | Correlation IDs and event links; minimize sensitive data and restrict access                       |

Amounts are integer minor units (USD cents), not binary floating point. Stable identifiers, UTC timestamps, source reference, schema version and freshness metadata accompany relevant contracts. Raw credentials, payment secrets and unnecessary customer attributes never enter prompts or the portfolio repository. The model is never a source of truth for financial facts.

## 7. Trust boundaries and security control design

| Boundary                       | Threat / failure                                         | Proposed enforcement                                                                                                                                                  |
| ------------------------------ | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User to application            | Impersonation, unauthorized account selection            | Authenticate user; server-side role and account access checks; bind initiator identity to request                                                                     |
| Application to agent/tools     | Excessive delegated access, prompt injection             | Separate scoped agent identity, allowlisted read methods, field-level minimization, validated tool inputs and outputs                                                 |
| Agent to model provider        | Data exposure, hallucinated or manipulated output        | Approved inference environment, redaction, versioned prompts/models, structured output and independent fact verification                                              |
| Agent to control plane         | Forged or unauthorized proposal                          | Authenticated service principal, schema validation, immutable action revision, independent checks from trusted sources                                                |
| Reviewer to control plane      | Self-approval, stale or altered approval                 | Entitlement checks; distinct initiator/reviewer; exact proposal digest, policy version, reviewer ID and expiry (15 minutes in sandbox)                                |
| Control to financial execution | Replay, unauthorized execution, changed policy or limits | Single-use authorization bound to exact action, service-to-service authentication, current-policy and pause checks, atomic reservation of applicable funds and limits |
| Execution to ledger/provider   | Duplicate submission, ambiguous outcome, forged callback | Dedicated credentials, stable instruction ID and idempotency, verified provider status, controlled reservation and reconciliation                                     |
| Services to audit / analytics  | Tampering or leakage                                     | Restricted append and read access, integrity monitoring, retention rules, sensitive-field redaction and correlation                                                   |

No UI toggle or agent instruction may bypass server-side control. Policy denial is not overridable through the approval workflow. Expiry, material changes to bound details or a policy version change invalidate the old approval; re-evaluate and obtain fresh approval. Mandatory controls unavailable means no new submission; already-submitted payments remain monitored.

These are design requirements, not a claim of regulatory compliance. Institution-specific requirements, data retention and residency, security assessment, model risk approval and financial control ownership remain production prerequisites.

## 8. Illustrative API and event contracts

These are proposed logical interfaces for design discussion, not implemented endpoints or an OpenAPI specification.

| Operation                              | Caller / owner                                   | Inputs or outputs                                                                                  |
| -------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| POST /payment-requests                 | Operator application / workflow                  | Scoped account and beneficiary, exact amount, currency, deadline, preference; returns request ID   |
| GET /payment-requests/{id}             | Authorized user / workflow                       | Request, proposal and authorized status summary                                                    |
| GET /trusted-data/payment-context/{id} | Scoped agent or control service / data gateway   | Verified balance/beneficiary/quote and previous-status references with provenance                  |
| POST /proposals                        | Orchestrator / proposal store                    | Typed RECOMMEND payload; returns immutable proposal ID and revision                                |
| POST /policy-decisions                 | Orchestrator or enforcement / control plane      | Proposal revision/reference; returns DENY or REVIEW, policy version and reasons                    |
| POST /approvals                        | Entitled reviewer / control plane                | Proposal revision, approve or decline; reviewer identity and time derived server-side              |
| POST /execution-authorizations         | Execution gateway / control plane (internal)     | Approved action reference; current control checks and short-lived one-time authorization           |
| POST /payment-instructions             | Execution gateway / execution service (internal) | Authorized action, reservation references, stable instruction ID; not exposed to agent or operator |
| GET /payment-instructions/{id}         | Authorized service/user / execution              | Instruction status, verified provider reference and exception state                                |
| Provider status event / reconciliation | Verified simulator adapter / reconciliation      | Instruction ID, provider event ID, status, event time; deduplicate and match to ledger             |

### Example structured proposal (synthetic)

```json
{
  "schemaVersion": "1.0",
  "requestId": "REQ-001",
  "actionId": "ACT-001",
  "revision": 1,
  "outcome": "RECOMMEND",
  "sourceAccountRef": "SYN-ACCT-01",
  "recipientRef": "SYN-BEN-01",
  "amountMinor": 2500000,
  "currency": "USD",
  "routeId": "EXPEDITED",
  "estimatedFeeMinor": 1200,
  "estimatedArrivalMinutes": 15,
  "alternatives": [{ "routeId": "STANDARD", "reason": "MISSES_DEADLINE" }],
  "evidenceRefs": ["SYN-BAL-01", "SYN-VER-01", "SYN-QUOTE-02"],
  "rationale": "Expedited is the lowest-fee available route meeting the deadline.",
  "uncertainties": ["Fee and arrival are estimates."]
}
```

Evidence references resolve to access-controlled records with source, observation timestamp and expiry where relevant. Proposal integrity covers all material transaction and approved economic terms. The control service recomputes the binding from canonical data; it does not trust a client-supplied digest.

**Error semantics:** malformed requests (400/422); unauthorized access (401/403); stale revision, conflicting idempotency key or incompatible state (409); mandatory dependency unavailable (503). A business-policy DENY is an explicit decision record, not a network error. Repeating the same valid idempotent command returns the same instruction/status; a changed payload with the same key is rejected.

**Events:** ProposalCreated, PolicyDenied, ReviewRequired, ApprovalRecorded, AuthorizationConsumed, PaymentSubmitted, PaymentStatusUnknown, PaymentSettled, PaymentRejected, ReconciliationException. Each event has event ID, action/instruction IDs where applicable, type, schema version, occurred-at time and correlation ID. Events may be delivered more than once; consumers deduplicate. Authoritative state transitions are validated rather than inferred from an event's arrival order.

## 9. Financial lifecycle and failure handling

Keep the decision lifecycle distinct from financial execution status.

| Decision state                     | Meaning / allowed progression                                                       |
| ---------------------------------- | ----------------------------------------------------------------------------------- |
| REQUESTED / ANALYZING              | Validated request; no authorization                                                 |
| CLARIFICATION_REQUIRED / ESCALATED | Resolve missing evidence or hand off; no payable instruction                        |
| PROPOSED                           | Immutable recommendation; evaluate independently                                    |
| DENIED                             | Blocked; no execution under this decision                                           |
| REVIEW_REQUIRED                    | Wait for separate entitled reviewer                                                 |
| DECLINED / EXPIRED / INVALIDATED   | No execution under this approval; changed details require a new revision and review |
| APPROVED                           | Permission to proceed to final enforcement, not a submitted payment                 |
| AUTHORIZED / CONSUMED              | One-time final authorization coupled to durable instruction handoff                 |

| Execution state        | Meaning / recovery                                                                              |
| ---------------------- | ----------------------------------------------------------------------------------------------- |
| RESERVED / READY       | Applicable funds and limits held; durable instruction pending submission                        |
| SUBMITTED / ACCEPTED   | Provider has received/accepted instruction; not proof of settlement                             |
| UNKNOWN                | Timeout or ambiguous result; query verified status and reconcile; do not create another payment |
| SETTLED / REJECTED     | Verified provider outcome; post or release funds as applicable via ledger adapter               |
| RECONCILED / EXCEPTION | Match provider and ledger references, or raise discrepancy for investigation                    |

**Integrity and recovery decisions**

- Reserve the amount plus applicable fee and limit exposure using authoritative rules before submission, with concurrency-safe checks. Persist the authorization consumption, reservation reference and durable instruction handoff as one consistent logical operation.
- In the sandbox, use a single transactional state boundary for reservation, instruction and outbox records. In an enterprise deployment with an external ledger, do not assume distributed atomic transactions: use durable reservation IDs, idempotent reservation/submit operations, an outbox or recoverable workflow, and compensation only for confirmed non-submission or rejection. A reservation alone never grants execution permission.
- At dispatch, enforce current policy, pause and authorization validity; serialize the pause gate with new submission initiation. A pause cannot undo a request already transmitted. Track in-flight instructions and retain applicable holds until their outcomes are resolved.
- If a request times out, distinguish pre-submission failure from uncertain provider acceptance. Preserve the stable instruction ID; investigate verified provider/ledger state. Do not blindly retry an unknown instruction or release its hold solely because a local timer elapsed.
- If provider guarantees are insufficient to safely resolve an outcome, stop and escalate. End-to-end exactly-once payment cannot be assumed from a message broker or database alone.
- If a mandatory control, evidence source, audit handoff or reservation fails, block new execution. Reconciliation remains available for existing submissions.
- Persist state and correlated evidence durably; retain failed dispatches and reconciliation exceptions for authorized recovery.
