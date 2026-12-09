# Integration Contracts Specification — Enterprise Agentic AI for Financial Services

**Workstream:** 03 Data and Integration | **Phase:** 0 — Design  
**Version:** 0.1 | **Status:** Proposed logical contracts, not deployed endpoints | **Owner:** Yemisi

**Related documents:** [Trusted Data Architecture](../trusted-data/trusted-data-architecture.md) · [System Architecture Specification](../../02-enterprise-architecture/System-context/system-architecture-specification.md) · [Lean PRD](../../01-product-management/Requirements/lean-prd-agent-assisted-payments.md)

## 1. Purpose and integration approach

Define how enterprise data sources, the agent runtime, control plane and authorized execution services communicate consistently. The first slice uses synthetic ledger, beneficiary and provider adapters; no real funds, customer records or credentials are required.

The platform uses an adapter boundary to translate provider-specific data into canonical financial contracts. This isolates provider-specific field names and statuses from the agent. Interfaces are versioned, permission-scoped and explicit about uncertain outcomes.

## 2. Interface catalog

The following paths describe logical interfaces aligned with the Enterprise Architecture Specification. They are not an implemented REST API or a formal OpenAPI document.

| Method / interface                      | Caller → owner                                   | Contract responsibility                                               |
| --------------------------------------- | ------------------------------------------------ | --------------------------------------------------------------------- |
| POST /payment-requests                  | Operator application → workflow                  | Validated payment intent; returns request ID and revision             |
| GET /payment-requests/{id}              | Authorized operator/reviewer → workflow          | Current request, proposal and authorized status summary               |
| GET /trusted-data/payment-context/{id}  | Scoped agent or control service → data gateway   | Read-only evidence snapshot for authorized request                    |
| POST /proposals                         | Orchestrator → proposal store                    | Versioned structured recommendation and immutable evidence references |
| POST /policy-decisions                  | Orchestrator or enforcement → control plane      | Independent DENY or REVIEW decision with policy version and reasons   |
| POST /approvals                         | Entitled reviewer → control plane                | Separate reviewer approval/decline, bound to exact action and policy  |
| POST /execution-authorizations          | Execution gateway → control plane (internal)     | Current authorization checks; short-lived single-use authorization    |
| POST /payment-instructions              | Execution gateway → execution service (internal) | Authorized instruction, reservation references and stable ID          |
| GET /payment-instructions/{id}          | Authorized service/user → execution              | Verified state, provider reference and exception details              |
| Verified provider status event or query | Simulated adapter → reconciliation/execution     | Correlated outcome, authenticated source, event and observation time  |

Agents can read scoped context and produce proposals through the orchestrator, not call the financial write interfaces. Provider and ledger credentials belong to authorized service identities only.

## 3. Common contract conventions

- Schema version: `schemaVersion`; identifiers are opaque, stable strings.
- Correlation: `correlationId` links the request, evidence, proposal, policy, approval and execution events.
- Amount: integer minor units with explicit currency; USD 25,000 = 2500000.
- Timestamps: UTC ISO 8601; distinguish source observation, event occurrence and receipt.
- Versioning: additive compatible fields may be introduced after consumer review; breaking changes require a new negotiated contract version and migration.
- Authentication and authorization: scoped service/user identities and resource ownership checks on every access. Authentication alone does not grant financial authority.
- Mandatory validation at the service boundary: types, ranges, required fields, object ownership, immutable action revision, state transitions and source authenticity.
- Logs and errors: reason codes, correlation ID and redacted descriptions; no credentials or unnecessary sensitive attributes.

## 4. Illustrative context response

**Request:** `GET /trusted-data/payment-context/REQ-001`

Example sandbox response (fixed timestamps for a reproducible fixture, not live data):

```json
{
  "schemaVersion": "1.0",
  "requestId": "REQ-001",
  "correlationId": "CORR-001",
  "snapshotId": "SNAP-001",
  "evaluatedAt": "2026-12-08T18:00:10Z",
  "status": "READY",
  "request": {
    "revision": 1,
    "sourceAccountRef": "SYN-ACCT-01",
    "recipientRef": "SYN-BEN-01",
    "amountMinor": 2500000,
    "currency": "USD",
    "deadline": "2026-12-08T20:00:00Z",
    "preference": "LOWEST_FEE_MEETING_DEADLINE"
  },
  "evidence": [
    {
      "evidenceId": "SYN-BAL-01",
      "source": "LEDGER_PROJECTION",
      "sourceRef": "SYN-ACCT-01",
      "observedAt": "2026-12-08T18:00:00Z",
      "receivedAt": "2026-12-08T18:00:01Z",
      "validUntil": "2026-12-08T18:01:00Z",
      "validation": "VALID",
      "data": { "availableMinor": 10000000, "currency": "USD" }
    },
    {
      "evidenceId": "SYN-VER-01",
      "source": "BENEFICIARY_SIMULATOR",
      "sourceRef": "SYN-BEN-01",
      "observedAt": "2026-12-08T18:00:00Z",
      "receivedAt": "2026-12-08T18:00:01Z",
      "validUntil": "2026-12-08T18:05:00Z",
      "validation": "VALID",
      "data": { "verificationStatus": "VERIFIED" }
    },
    {
      "evidenceId": "SYN-QUOTE-01",
      "source": "ROUTE_SIMULATOR",
      "sourceRef": "QUOTE-STANDARD-001",
      "observedAt": "2026-12-08T18:00:00Z",
      "receivedAt": "2026-12-08T18:00:01Z",
      "validUntil": "2026-12-08T18:01:00Z",
      "validation": "VALID",
      "data": {
        "routeId": "STANDARD",
        "available": true,
        "currency": "USD",
        "estimatedFeeMinor": 200,
        "estimatedArrivalAt": "2026-12-09T18:00:00Z"
      }
    },
    {
      "evidenceId": "SYN-QUOTE-02",
      "source": "ROUTE_SIMULATOR",
      "sourceRef": "QUOTE-EXPEDITED-001",
      "observedAt": "2026-12-08T18:00:00Z",
      "receivedAt": "2026-12-08T18:00:01Z",
      "validUntil": "2026-12-08T18:01:00Z",
      "validation": "VALID",
      "data": {
        "routeId": "EXPEDITED",
        "available": true,
        "currency": "USD",
        "estimatedFeeMinor": 1200,
        "estimatedArrivalAt": "2026-12-08T18:15:00Z"
      }
    },
    {
      "evidenceId": "SYN-STATUS-01",
      "source": "EXECUTION_STATUS_PROJECTION",
      "sourceRef": "REQ-001",
      "observedAt": "2026-12-08T18:00:05Z",
      "receivedAt": "2026-12-08T18:00:06Z",
      "validUntil": "2026-12-08T18:00:35Z",
      "validation": "VALID",
      "data": { "conflictingPriorInstruction": false }
    },
    {
      "evidenceId": "SYN-POLICY-01",
      "source": "APPROVED_POLICY_REFERENCE",
      "sourceRef": "POLICY-V1",
      "observedAt": "2026-12-08T18:00:05Z",
      "receivedAt": "2026-12-08T18:00:06Z",
      "validUntil": "2026-12-08T18:01:05Z",
      "validation": "VALID",
      "data": {
        "policyVersion": "1",
        "maxPaymentMinor": 5000000,
        "currency": "USD",
        "requiresSeparateReview": true
      }
    }
  ],
  "issues": []
}
```

Fields are scoped to the authenticated request. Evidence records inherit the snapshot's schema and correlation context; storage preserves those relationships. Route capability and amount eligibility are evaluated independently against approved route configuration; the quote is not execution authority. Policy references displayed to the agent are informational, not authoritative decisions.

### Response behavior

| Context status | Meaning                                                                                                                          |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| READY          | Mandatory evidence is present, current and structurally valid. The agent may analyze it; policy and execution gates still apply. |
| CLARIFY        | Missing or ambiguous operator-supplied intent or recipient identity. Ask a specific question, no executable proposal.            |
| ESCALATE       | Required evidence is stale after refresh, conflicting, inaccessible or unresolved. Explain the issue, do not guess.              |
| System error   | Mandatory service or contract unavailable. Fail closed for new submissions; retain correlation for investigation.                |

No conflicting prior instruction is a time-bound observed fact, not a permanent guarantee. The execution service independently enforces uniqueness and checks for unresolved outcomes.

## 5. Proposal, policy and approval boundaries

A valid RECOMMEND contains stable request/action IDs, revision, exact payment details, route and alternative assessment, estimated fee/arrival, concise rationale, cited evidence and uncertainties. CLARIFY and ESCALATE do not enter financial execution.

The policy-decision response records decision ID, action ID and revision, policy version, DENY or REVIEW and reason codes. The approved proposal is immutable; approval records the reviewer identity derived from authenticated context, exact proposal binding, policy version and expiry.

Before dispatch, the execution gateway verifies current approval and policy, beneficiary/route conditions, balance, limits and pause state. It binds a short-lived single-use authorization to the exact approved action. Material changes invalidate the existing approval. A reservation or approval alone is not a payment instruction.

See the Enterprise Architecture Specification, sections 7–9, for authority and the durable handoff design.

## 6. Provider and ledger adapter semantics

| Adapter operation                   | Contract expectation                                                                                                                                        |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Read account balance                | Scoped available balance and currency with source reference and observation time                                                                            |
| Read beneficiary verification       | VERIFIED, UNVERIFIED or UNKNOWN and applicable restrictions                                                                                                 |
| Read route quote                    | Stable quote ID, eligible currency/amount, fee estimate, estimated arrival, expiry                                                                          |
| Reserve funds and applicable limits | Idempotent reservation operation with authoritative reservation IDs, exact amount and concurrency-safe capacity checks by the owning ledger/limits services |
| Submit payment                      | Stable instruction ID and authorized fields, provider reference if confirmed; only approved execution service                                               |
| Query instruction                   | Verified current network state for existing reference; uncertainty preserved                                                                                |
| Post or release reservation         | Authorized ledger adapter after verified outcome, correlated with reservation and instruction IDs                                                           |
| Reconcile                           | Compare verified provider state and ledger records; raise discrepancies rather than infer success                                                           |

For the sandbox, one transactional boundary may durably reserve and persist the instruction and authorization consumption. For external services, distributed atomicity is not assumed; use recoverable workflow, durable reservation references and idempotent operations. Compensate only on confirmed non-submission or final rejection. Retain applicable holds on ambiguous outcomes.

## 7. Events, correlation and status normalization

Proposed events include ProposalCreated, PolicyDenied, ReviewRequired, ApprovalRecorded, AuthorizationConsumed, PaymentSubmitted, PaymentStatusUnknown, PaymentSettled, PaymentRejected and ReconciliationException. Every event carries a stable event ID, schema version, type, action/instruction references where applicable, correlation ID and event time.

Example verified synthetic provider event:

```json
{
  "schemaVersion": "1.0",
  "eventId": "SYN-EVT-001",
  "type": "PaymentSettled",
  "correlationId": "CORR-001",
  "actionId": "ACT-001",
  "instructionId": "INST-001",
  "providerRef": "SIM-PAY-001",
  "providerStatus": "SETTLED",
  "occurredAt": "2026-12-08T18:12:00Z",
  "receivedAt": "2026-12-08T18:12:01Z"
}
```

| Provider evidence                                     | Canonical execution state                                    |
| ----------------------------------------------------- | ------------------------------------------------------------ |
| Confirmed receipt/acceptance                          | SUBMITTED / ACCEPTED, not settled                            |
| Verified settlement                                   | SETTLED, pending separate ledger reconciliation if needed    |
| Verified rejection                                    | REJECTED; release applicable hold through authorized process |
| Timeout, missing, contradictory or unsupported status | UNKNOWN; investigate; no new payment                         |
| Verified matched ledger/provider references           | RECONCILED                                                   |
| Ledger/provider disagreement                          | EXCEPTION                                                    |

Authenticate event origin and validate schema and ownership before processing. Deduplicate by stable event ID and validate transitions against persisted state. Handle out-of-order events and contradictory statuses through authoritative query/reconciliation; never downgrade a verified terminal outcome just because an earlier event arrives later.

## 8. Errors, idempotency and recovery

| Condition                                                       | Illustrative response                                        |
| --------------------------------------------------------------- | ------------------------------------------------------------ |
| Malformed request or invalid field                              | 400 / 422 with validation reason                             |
| Missing authentication or prohibited resource                   | 401 / 403; no data disclosure                                |
| Conflicting request revision or same key with different payload | 409; no new instruction                                      |
| Mandatory dependency unavailable                                | 503; fail closed; preserve recoverable state                 |
| Policy denial                                                   | Explicit DENY business decision, not an infrastructure error |
| Provider timeout after submission may have occurred             | UNKNOWN; query by stable instruction ID and reconcile        |

Read-only evidence calls may use bounded retries within freshness and latency budgets. State-changing calls require stable idempotency keys scoped to the operation and authorized resource, with payload binding and durable results; repeat identical requests resolve to the same instruction or persisted decision, not a second payout. A timeout alone is not permission to reissue. New attempts require verified non-submission or rejection and applicable fresh authorization.

Production provider status guarantees, credentials, signature verification, rate limits, retry budgets and idempotency retention must be established with the actual institution and adapters before deployment.

## 9. Contract acceptance and validation

- [ ] Required fields, enum values, currency and integer amount validation are specified.
- [ ] Unauthorized cross-account access and agent write calls are rejected.
- [ ] Missing, stale or ambiguous evidence is represented explicitly.
- [ ] Proposal references can be resolved to the exact approved evidence snapshot.
- [ ] Same-key duplicate commands cannot create a second instruction; changed payload conflicts.
- [ ] Invalid callback, duplicate callback, out-of-order callback and unknown provider outcome scenarios have defined handling.
- [ ] Verified ledger and provider records reconcile or produce a controlled exception.
- [ ] All applicable interactions can be traced using correlation ID and stable evidence/action/instruction IDs.

**PRD linkage:** PAY-01 through PAY-10, with primary coverage of PAY-02 (approved evidence), PAY-07 (authorized execution), PAY-08 (financial integrity), PAY-09 (outcomes) and PAY-10 (audit evidence).

These are proposed interface and validation requirements. They do not represent deployed integrations, completed test results or a regulatory certification.
