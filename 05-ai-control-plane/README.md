# 05-ai-control-plane

Documentation and implementation for this workstream.

## Purpose

Defines the independent decision and enforcement controls governing agent actions. Every financial proposal must be evaluated against identity, delegated authority, transaction limits, policy and required human approval; execution is blocked when mandatory controls cannot be verified.

## Product questions

- Which actions can be recommended, approved automatically within policy, or require human review?
- How do we bind an approval to the exact transaction details and invalidate it when those details or policies change?
- How do we prevent limit overruns, replayed authorizations and new submissions after emergency pause?

## Contents

- Authorization policies: agent permissions, limit reservations, policy decision outcomes and final enforcement requirements.
- Human approval: authority matrix, maker-checker workflow, expiry and policy reevaluation.
- Emergency controls: pause, revocation, in-flight monitoring and controlled recovery.
