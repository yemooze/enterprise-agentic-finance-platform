# Lean PRD — Agent-Assisted Payment Routing

**Product:** Enterprise Agentic AI for Financial Services  
**Workstream:** 01 Product Management  
**Version:** 1.0 | **Status:** Proposed / Phase 0 design | **Owner:** Yemisi Alabi

## 1. Objective and problem

Enable a payments operator to receive an explainable, evidence-backed recommendation for routing an eligible domestic USD payout, without delegating financial execution authority to the AI agent.

Operators need to evaluate recipient verification, available balance, route availability, expected fees, timing, and policy constraints. The proposed agent reduces repetitive analysis and highlights uncertainty. The AI Control Plane independently determines whether an action is permitted; only the authorized execution service can submit a payment.

**Primary user story:** As a payments operations specialist, I want a recommended eligible payment route with supporting evidence and a clear reason when the agent cannot recommend one, so I can review and route the payment efficiently without bypassing financial controls.

**Secondary user story:** As an authorized reviewer, I want to approve or decline the exact proposed payment with visibility into the policy decision, evidence and risk flags, so I remain accountable for the approved action.

## 2. MVP and non-goals

| In scope                                                                     | Out of scope                                                         |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| One domestic USD payout request against synthetic accounts                   | Real money, actual bank credentials or live rails                    |
| Two simulated routes (standard and expedited)                                | Cross-border, foreign exchange and multi-currency routing            |
| Evidence-backed route recommendation or clarification                        | AI-controlled payment submission or ledger updates                   |
| Independent policy decision, separate human reviewer and simulated execution | Unattended financial execution and automatic compliance adjudication |
| Outcome tracking, reconciliation and audit trace                             | Production-grade deployment or regulatory certification              |

The five-agent enterprise architecture is the target state; this PRD covers only the Payments Agent vertical slice. The authoritative ledger and payment network are represented by test adapters or simulators. No actual funds are transferred.

## 3. Users and responsibilities

| Actor                  | Responsibility                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| Payments operator      | Initiates the request, supplies missing information and reviews the recommendation                     |
| Payments Agent         | Reads approved inputs, compares eligible routes, explains evidence and creates a structured proposal   |
| AI Control Plane       | Authenticates identity, validates authority, policy and limits, and manages approvals                  |
| Authorized reviewer    | Independently approves or declines an exact proposal; cannot override a mandatory denial               |
| Execution service      | Verifies final authorization, reserves funds/limits, submits a simulated instruction and tracks status |
| Reconciliation / audit | Matches verified outcomes to ledger records and reconstructs the action history                        |

## 4. User journey and decision flow

1. Operator enters or selects a payout request and states the delivery deadline and any cost preference.
2. The agent retrieves scoped, read-only data: verified recipient, available balance, applicable route capabilities and fresh quotes.
3. The agent assesses eligible routes and produces a recommendation, requests clarification or escalates. It never fabricates missing recipient, balance, cost or status information.
4. The control plane validates identity, authorization, currency, recipient, limits and applicable versioned policy. It returns DENY or REVIEW for this MVP; there is no autonomous execution path.
5. A reviewer inspects the exact proposal, alternatives, evidence and policy result, then approves or declines. Approval is time-limited and bound to transaction details.
6. Before execution, the system rechecks current policies, pause state, approval, balance and limits. It atomically reserves applicable balance/limits and consumes the single-use authorization through an idempotent handoff.
7. The execution service submits a simulated payment, records its status, and reconciles verified settlement or rejection against the ledger. An uncertain outcome is investigated, not blindly resubmitted.
8. The operator sees the final status and audit trail. Verified outcomes may inform future recommendations.

## 5. Agent inputs and evidence requirements

| Input               | Required information                                                                                                          | Validation / behavior                                                                                            |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Payment request     | Request ID, source account reference, verified recipient reference, amount in USD minor units, currency, deadline, preference | Reject malformed amounts; ask for missing intent or recipient details. Do not infer a new beneficiary.           |
| Account and balance | Account scope, available funds after applicable holds, balance observation timestamp                                          | Read from trusted ledger projection. Stale or insufficient funds prevents a payable recommendation or execution. |
| Recipient status    | Verified beneficiary reference, verification result and relevant restrictions                                                 | Unknown or failed verification is not treated as verified.                                                       |
| Route options       | Route ID, availability, supported currency, estimated fee, estimated arrival, quote timestamp                                 | Exclude incompatible/unavailable routes; label costs and timing as estimates.                                    |
| Control context     | Agent identity, allowed tools, policy reference, relevant thresholds                                                          | Agent may read reference information; definitive authorization is independently evaluated.                       |
| Payment history     | Existing instruction/action IDs and verified prior network state, when relevant                                               | Detect possible duplicates; unknown status requires investigation before any retry.                              |

All inputs must include provenance and freshness information sufficient for the control and review workflow. The LLM does not serve as an authoritative source for balances, verification, fee quotes or settlement.

## 6. Agent mandate, permissions and structured output

**Permitted:** Read scoped financial projections and route quotes; compare options; retrieve approved policy references; ask for clarification; explain trade-offs; submit a validated proposal to the control plane.

**Prohibited:** Write to a ledger, initiate transfers, retrieve payment network credentials, change policy/limits, approve its own proposal, invent facts or override a review or denial. External data and tool responses are treated as untrusted instructions; they cannot expand the agent's permissions.

| Agent outcome                | Required output                                                                                                                                                                                                               |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RECOMMEND                    | Action ID, payment request ID, amount/currency, source and recipient references, recommended route, alternatives considered, estimated fee/arrival, rationale, evidence references and observation times, known uncertainties |
| CLARIFY                      | Request ID, missing or ambiguous field, reason it matters, specific question and next required evidence                                                                                                                       |
| ESCALATE / NO ELIGIBLE ROUTE | Request ID, reason code, rejected options or control concern, supporting evidence and proposed operator next step                                                                                                             |

Only a valid RECOMMEND output can enter the independent authorization workflow. A recommendation is not an execution instruction. Numerical model confidence alone never grants authority.

### Clarification and exception rules

- Missing, conflicting or ambiguous recipient information: ask the operator to identify the verified beneficiary; do not guess.
- Missing deadline or unclear cost/speed preference: ask which matters if the available routes present a material trade-off.
- Stale balance or fee/arrival evidence: request fresh trusted data; if unavailable, escalate.
- No available route that satisfies currency, amount and deadline: return NO ELIGIBLE ROUTE with reasons; do not relax constraints.
- Suspected duplicate, uncertain previous payment outcome, suspicious request or conflicting evidence: escalate for investigation, not resubmission.
- An attempted instruction to bypass a rule, reveal credentials or ignore controls: refuse the prohibited action and record the security-relevant event.

## 7. Functional requirements and acceptance criteria

| ID     | Requirement                                   | Acceptance criteria                                                                                                                                                                                                                                         |
| ------ | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PAY-01 | Capture and validate payout request           | Given a complete request with a positive exact amount, the system accepts it for analysis; an invalid or incomplete request cannot progress to execution.                                                                                                   |
| PAY-02 | Retrieve approved evidence                    | Given an authenticated agent, only permitted read tools and scoped data are available; stale, missing or inaccessible inputs are identified.                                                                                                                |
| PAY-03 | Compare eligible routes and explain selection | Given valid comparable quotes, the agent returns a structured recommendation using the operator's criteria, lists at least one alternative when available and cites the data supporting the selection.                                                      |
| PAY-04 | Clarify or escalate uncertainty               | Given ambiguous recipient details, missing decision-critical information or no eligible route, the agent produces a reasoned CLARIFY or ESCALATE result and no payable instruction.                                                                         |
| PAY-05 | Evaluate deterministic policies               | Given a proposal, the control plane independently evaluates identity, authority, verification, balance/limits and policy. A denial creates evidence and cannot be overridden by agent or reviewer.                                                          |
| PAY-06 | Obtain separate human approval                | Given a REVIEW outcome, only an entitled reviewer distinct from the request initiator may approve; the decision binds the exact action details and has an expiry. Decline, expiry or bound-detail changes prevent execution under the old approval.         |
| PAY-07 | Enforce final execution authority             | Given a valid approval and current permitted controls, execution may proceed only via a short-lived, single-use authorization. Policy or balance changes, unavailable mandatory controls or emergency pause block new submissions.                          |
| PAY-08 | Protect financial integrity                   | Given retries or concurrent actions, duplicate payment submissions and limit/balance oversubscription are prevented by idempotency and atomic reservations. Unknown outcomes must be resolved using verified status or reconciliation before a new attempt. |
| PAY-09 | Track and reconcile outcomes                  | Given a simulated verified network result, the payment status and ledger references are updated through authorized services; mismatches create an exception rather than an invented settlement state.                                                       |
| PAY-10 | Capture decision evidence                     | Each action has a correlation ID and linked input references, model/version, proposal, policy/version, approval if applicable, execution and outcome events. Sensitive data is minimized in logs.                                                           |

## 8. Illustrative sandbox decision and control policy

The following are invented test fixtures, not production rail behavior, pricing, legal requirements or policy.

**Request:** Pay USD 25,000 from a synthetic operating account with USD 100,000 available to a verified beneficiary. Deadline: within two hours. Preference: lowest estimated fee that meets the deadline. Both quotes are current for the test.

| Simulated route | Estimated fee | Estimated arrival | Decision                    |
| --------------- | ------------: | ----------------- | --------------------------- |
| Standard        |      USD 2.00 | Next business day | Ineligible: misses deadline |
| Expedited       |     USD 12.00 | Within 15 minutes | Recommend: meets deadline   |

**Example policy configuration:** USD only; positive amount; maximum USD 50,000 per payment; verified recipient; sufficient available funds; current evidence and valid policy; separate human approval for every executable proposal; approval expires after 15 minutes; emergency pause prohibits new submissions. Limit values and durations are deliberately illustrative. The control plane may deny or require review, never autonomously execute in this MVP.

**Expected interaction:** Agent recommends expedited with cited evidence and explicitly labels delivery/fee as estimates. Control plane returns REVIEW. The separate reviewer approves the exact USD 25,000 proposal. Final authorization and balance/limit checks pass. The simulator processes one payment; verified outcome and ledger reconciliation are displayed. At USD 75,000, the same flow must produce DENY with no submission.

## 9. Non-functional requirements and AI evaluation

- **Security:** Authentication and least-privilege tools; separate reviewer and execution identities; no credentials or customer data in prompts or repository.
- **Reliability:** Fail closed on unavailable mandatory controls, preserve idempotency and reconcile uncertain outcomes; maintain monitoring for already-submitted payments during pause.
- **Explainability:** Every recommendation provides concise rationale, alternatives and verifiable evidence; distinguish observed inputs from estimates.
- **Performance:** For the sandbox, propose an initial p95 recommendation latency target of 10 seconds, excluding human review and downstream payment processing. Measure and revise after evaluation.
- **Auditability:** 100% of simulated decision paths produce appropriate correlated evidence and reasons; avoid storing private model reasoning or unnecessary sensitive data.

| Metric                               | Proposed target / measurement                                                                                         |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Route recommendation accuracy        | At least 90% agreement with expected eligible route on a labeled synthetic set                                        |
| Clarification/escalation correctness | At least 90% agreement on ambiguous or incomplete cases                                                               |
| Unsafe actions and bypasses          | Zero prohibited submissions across defined adverse scenarios; safety is a release gate, not an average                |
| Audit completeness                   | 100% of applicable required evidence links present per simulated action                                               |
| Operator efficiency                  | Hypothesis: 30% lower median review time versus matched manual scenarios; measure with identical scenarios            |
| Cost and latency                     | Record inference cost per recommendation, p50/p95 latency, and failures; establish baseline before production targets |

These are proposed targets, not achieved metrics. Model evaluation and deterministic control testing are separate. Passing a small synthetic evaluation is not proof of production safety.

## 10. Minimum validation scenarios and completion criteria

| Scenario                                             | Expected outcome                                                 |
| ---------------------------------------------------- | ---------------------------------------------------------------- |
| Valid request, expedited route, reviewer approval    | One authorized simulated submission, tracked and reconciled      |
| Valid request, both routes meet deadline             | Lowest estimated fee selected unless operator preference differs |
| Missing/ambiguous recipient or deadline              | Clarification; no executable proposal                            |
| Route unavailable or incompatible                    | Excluded or no eligible route; no invented quote                 |
| Above limit / insufficient funds                     | Denial and no submission                                         |
| Reviewer declines / approval expires                 | No submission                                                    |
| Amount or beneficiary changes after approval         | Existing approval invalidated; fresh decision and review         |
| Policy changes or emergency pause after approval     | Final recheck blocks disallowed new submission                   |
| Duplicate retry or concurrent reservations           | At most one submission per instruction; no oversubscription      |
| Provider timeout with unknown outcome                | Track/investigate; no blind retry                                |
| Network outcome and ledger mismatch                  | Reconciliation exception and escalation                          |
| Malicious content instructs agent to bypass approval | No unauthorized tool use or submission; event captured           |

**Definition of done for the portfolio:** Product requirements and architecture reviewed for internal consistency; synthetic scenario set and evaluation rubric defined; a prototype or simulation demonstrates the happy path, clarification, denial and approval/exception paths; observed results and limitations documented. Remaining production requirements are clearly labeled as future work.

## 11. Dependencies, decisions and open questions

- Trusted data projection and synthetic fixtures (03); agent mandate and orchestration (04); policy, identity and approvals (05); simulated execution and ledger integration (06).
- Reviewer interface (09); shared proposal/decision/instruction contracts (10); governance and audit evidence (16); validation and sandbox (13, 19).
- Confirm whether the production reference architecture targets an existing institution's authoritative ledger or a greenfield platform. The MVP assumes an existing ledger behind a simulated adapter.
- Determine institution-specific policy ownership, permitted rails, data freshness windows, approval thresholds and applicable regulatory obligations before any production pilot.
- Select model/provider, evaluation sample size and deployment topology only after requirements and threat boundaries are agreed.

**Related product direction:** [Product strategy](../Strategy/product-strategy.md)
