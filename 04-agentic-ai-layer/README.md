# 04-agentic-ai-layer

Documentation and implementation for this workstream.

## Purpose

Defines the responsibilities and operating boundaries of the treasury, payments, compliance, risk and reconciliation agents. Agents analyze evidence, identify exceptions and generate structured recommendations or proposals; they do not possess independent payment network credentials or direct ledger-write authority.

## Product questions

- Which decisions require AI reasoning rather than deterministic rules?
- What tools, data and actions may each agent use, and when must it request clarification or escalate?
- How should agents coordinate without conflicting actions, duplicated work or uncontrolled delegation?

## Contents

- Agent definitions: mandates, inputs, outputs, tool permissions, limitations and success criteria.
- Orchestration: task routing, context handling, agent interactions and structured proposal lifecycle.
- Initial demonstration: a bounded agent-assisted payment or treasury workflow.
