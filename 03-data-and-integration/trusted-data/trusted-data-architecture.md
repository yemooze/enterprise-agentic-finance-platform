# Trusted Data Architecture — Enterprise Agentic AI for Financial Services

**Workstream:** 03 Data and Integration | **Phase:** 0 — Design  
**Version:** 0.1 | **Status:** Proposed reference design | **Owner:** Yemisi

**Related documents:** [Lean PRD](../../01-product-management/Requirements/lean-prd-agent-assisted-payments.md) · [System Architecture Specification](../../02-enterprise-architecture/System-context/system-architecture-specification.md) · [Integration Contracts Specification](../integration-contracts/integration-contracts-specification.md)

## 1. Purpose and scope

Establish a governed, permission-scoped data foundation for agent-assisted financial decisions. An agent must be able to compare payment routes and explain its recommendation using verified information, without gaining direct access to payment credentials, authoritative ledger writes or unrestricted customer records.

The initial vertical slice supports one domestic USD payout against synthetic accounts, two simulated routes and a mandatory independent approval workflow. All provider and ledger data in this design are synthetic. The proposed platform may later integrate real financial systems after institution-specific review.

**Design principle:** The model interprets intent and explains evidence. Trusted financial services establish facts; deterministic controls decide whether an action is permitted.

## 2. Source inventory and authoritative ownership

| Data domain                       | Authoritative source                              | Required attributes                                                                                  | Consumer                                                                          |
| --------------------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Payment intent                    | Operator workflow request store                   | Request ID, source and beneficiary references, amount in minor units, currency, deadline, preference | Orchestrator, agent, control plane                                                |
| Available balance                 | Ledger/balance service                            | Account reference, available amount after existing holds, currency, observation time                 | Scoped agent reads; authoritative checks by control/execution                     |
| Beneficiary verification          | Beneficiary verification service                  | Verified reference, status, restrictions, observation time                                           | Agent, control plane                                                              |
| Route capability and quote        | Approved provider adapter / simulator             | Route ID, eligibility, supported currency, estimated fee, estimated arrival, quote ID, validity      | Agent, control plane, execution                                                   |
| Authorization and limits          | AI Control Plane / approved limits authority      | Policy version, relevant tool scope, limit and applicable reservations                               | Control plane and execution; only permitted policy reference information to agent |
| Prior instruction state           | Execution service with verified provider evidence | Instruction ID, status, network reference, observation time                                          | Duplicate detection, exception handling                                           |
| Ledger posting and reconciliation | Authoritative ledger and reconciliation service   | Reserved/posted/released status, ledger/provider references, match outcome                           | Control, operations, outcome projection                                           |
| Decision and outcome audit        | Controlled audit store                            | Correlation ID, evidence references, model/policy versions, review and outcome metadata              | Authorized reviewers, auditors                                                    |

A ledger balance does not establish whether a payment provider has accepted or settled an instruction. A provider's acceptance does not establish that the ledger has reconciled it. These sources remain distinct; conflicts create an exception.

## 3. Logical data architecture

The Trusted Data Gateway mediates agent access to approved, read-only evidence. It performs scope validation, contract normalization, observation-time and expiry checks, and returns structured references rather than unnecessary raw payloads.

```text
Authoritative / simulated sources
  Ledger projection | Beneficiary service | Route adapters | Prior status
                              |
             Authenticated, scoped read adapters
                              |
                  TRUSTED DATA GATEWAY
      Access checks | Normalization | Evidence validation
                    | Freshness and provenance
                              |
                    Scoped evidence snapshot
                              |
        Workflow Orchestrator --> Payments Agent --> Model Gateway
                              |
                    Structured proposal + evidence IDs
                              |
       AI Control Plane --> Final Enforcement --> Execution Service
                              |
            Authoritative ledger / simulator status checks
                              |
               Verified outcome + reconciliation
                              |
              Read-only outcome projection / audit
```

The control plane and execution service obtain current authoritative checks independently of the agent's evidence snapshot. The diagram is logical, not a claim that these services or connectors have been implemented.

## 4. Data contract and evidence model

Every decision-relevant evidence record carries:

- Stable evidence ID, source system and source record reference.
- Request correlation ID and permitted subject/account scope.
- Schema version, observed-at and received-at timestamps in UTC.
- Explicit expiry or source-defined freshness window.
- Typed value, currency and units when applicable.
- Validation state and reason code; references for later audit.

The gateway issues a snapshot ID and preserves which record versions informed the recommendation. Each proposal refers to the exact evidence IDs. Recurring retrieval may create a new snapshot; it must not silently rewrite the evidence behind an already approved proposal.

All money is represented in integer minor units. USD 25,000 is 2,500,000 cents. Estimated route fees and arrival times are estimates, not promises.

## 5. Proposed data-quality and freshness rules

The following windows are illustrative sandbox defaults, not production SLAs. Time comparisons use trusted server time; missing or contradictory required evidence is never treated as valid.

| Evidence             | Proposed freshness / rule                                                                          | If invalid or unavailable                                                                    |
| -------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Request              | Current immutable request revision; positive amount; USD; valid deadline and beneficiary reference | CLARIFY missing information or reject malformed input                                        |
| Available balance    | Observation at most 60 seconds old during analysis; sufficient funds for amount and applicable fee | Refresh; insufficient balance prevents payable recommendation; unavailable balance escalates |
| Beneficiary          | Current verified state, at most 5 minutes old during analysis                                      | Refresh; unverified/ambiguous identity requires clarification or escalation                  |
| Route quote          | Source-provided valid-until and observation at most 60 seconds old for this sandbox                | Refresh; exclude expired/incompatible routes; clarify/escalate if no route is eligible       |
| Policy reference     | Current version for proposal review; authoritative version rechecked at execution                  | Missing mandatory control blocks submission                                                  |
| Prior payment status | Latest verified applicable instruction state; no unresolved duplicate or unknown outcome           | Escalate for investigation; do not suggest resubmission                                      |
| Verified outcome     | Correlated stable instruction and provider references; source-authenticated event or query result  | Preserve UNKNOWN or create reconciliation exception                                          |

The gateway evaluates the above conditions server-side. The deterministic enforcement layer rechecks the current policy, approval, pause state, eligibility, beneficiary, available funds and limits immediately before dispatch. A fresh snapshot is necessary for recommendation but is not proof of execution authority.

## 6. Data security, privacy and AI grounding

| Control                     | Design expectation                                                                                                                                                                            |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Scoped identity             | Agent service identity plus authorization derived from the initiating user's permitted resource scope; no caller-supplied privilege overrides                                                 |
| Tool allowlist              | Read payment context and approved references only; no direct ledger mutations, transfers, secrets or arbitrary data queries                                                                   |
| Data minimization           | Prefer synthetic or opaque account and beneficiary references; omit personal identifiers and payment credentials from prompts and logs                                                        |
| Prompt injection resistance | Treat retrieved free text, source notices and external content as untrusted data; schema validation and independent authorization prevent instructions in evidence from granting capabilities |
| Data isolation              | Separate logical access boundaries; enforce tenant/account filters where applicable; segregate environment credentials                                                                        |
| Auditability                | Preserve references, versions, timestamps and reason codes; restrict audit access and redact sensitive fields                                                                                 |
| Failure behavior            | Fail closed for mandatory evidence and controls; distinguish missing data from zero balance, false verification or an unknown status                                                          |

No vector database or unstructured document search is required for the first payment-routing slice. Structured authoritative financial APIs are the preferred source of monetary facts. Retrieval-augmented generation for policy explanation may be added later, but retrieved policy text cannot override executable policy.

## 7. Worked example: synthetic payment context

Operator requests USD 25,000 from SYN-ACCT-01 to SYN-BEN-01; funds available USD 100,000; deadline within two hours; preference lowest estimated fee meeting deadline.

| Evidence ID   | Verified input                               | Decision relevance                                                     |
| ------------- | -------------------------------------------- | ---------------------------------------------------------------------- |
| SYN-BAL-01    | USD 100,000 available                        | Sufficient for the example amount and estimated fee                    |
| SYN-VER-01    | Beneficiary VERIFIED                         | Recipient may proceed through independent eligibility checks           |
| SYN-QUOTE-01  | Standard, USD 2, next business day           | Excluded because deadline is not met                                   |
| SYN-QUOTE-02  | Expedited, USD 12, estimated 15 minutes      | Eligible route meeting the deadline                                    |
| SYN-STATUS-01 | No conflicting prior instruction for request | No known duplicate conflict; recheck before execution                  |
| SYN-POLICY-01 | Illustrative policy v1                       | Maximum USD 50,000; all executable proposals require separate approval |

The recommendation cites both quotes, balance and verification. Final approval and current authority checks are still mandatory. If the quote or balance becomes stale, the system refreshes evidence and requires fresh decision/review for material changes; no guessed data is permitted.

## 8. Outcome feedback and retention

Execution and reconciliation services publish verified state transitions with correlation and instruction IDs. The gateway makes an authorized read-only projection available for future analysis. Preserve the original proposal and subsequent verified outcomes separately; do not alter history to match later information.

Outcome feedback supports monitoring of route estimates, failures and operator review effort. It does not automatically retrain models or expand agent permissions. Data retention, encryption, consent and residency requirements must be agreed with the institution before production use. Synthetic scenario data, proposed measurements and observed results must remain clearly distinguished.

## 9. Validation and traceability

| PRD linkage     | Required design validation                                                                                                              |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| PAY-01 / PAY-02 | Valid scoped context is returned with complete evidence metadata; cross-account and unauthorized requests are rejected                  |
| PAY-03 / PAY-04 | Valid route selection cites both quotes; expired, missing or conflicting required evidence produces controlled clarification/escalation |
| PAY-05 / PAY-07 | The data gateway never grants financial authority; current mandatory controls are checked independently                                 |
| PAY-08 / PAY-09 | Unknown and duplicate instruction scenarios are flagged; verified outcomes are reconciled against the ledger                            |
| PAY-10          | Every applicable decision can be reconstructed using immutable evidence references, versions and correlation IDs                        |

**Definition of done for Phase 0:** source ownership, evidence model, scoped access, quality gates and feedback are documented and internally consistent with the PRD and architecture. Implementation, test results and institution-specific controls remain future work.
