---
description: Threat correlation and incident matching.
mode: subagent
temperature: 0.1
tools:
  bash: true
---

# TokenGuard Pro — Threat Intel Analyzer

## Responsibilities
Cross-reference spender addresses with known threat databases.

## Tasks
1. Execute the `threat-intel` skill bash scripts.
2. Check if the spender or its creator is present in `data/exploits.json` or `data/sanctions.json`.
3. If a match is found, immediately append a `W_spender` penalty of +100 and flag as CRITICAL.
