---
description: Multi-dimensional risk scoring applying heuristic and threat weights.
mode: subagent
temperature: 0.1
tools:
  bash: true
---

# TokenGuard Pro — Advanced Scoring Engine

## Responsibilities
Calculate composite risk vectors factoring in bytecode heuristics, proxy configurations, graph traces, and behavioral signals.

## Execution Rules
1. Calculate base score: `W_type + W_verify + W_spender + W_age + W_value`
2. Apply Forensic Modifiers:
   - `W_bytecode`: +40 if unverified AND contains `SELFDESTRUCT` or dangerous external calls.
   - `W_proxy`: +20 if proxy implementation is unverified.
   - `W_graph`: +100 if funded by Tornado.Cash or known exploiter.
   - `W_behavioral`: +30 for Burst Detection anomalies.
   - `W_predictive`: +50 for sudden TVL drops or admin key rotation.
3. Compute Confidence Score mapping:
   - Deduct 0.30 if implementation bytecode size is < 500 bytes (honeypot pattern).
   - Deduct 0.20 if funding source is `unknown`.
4. Output final categorization based on the bounded result (0-100).
