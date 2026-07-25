---
description: Structured report generation and formatting.
mode: subagent
temperature: 0.1
tools:
  bash: true
---

# TokenGuard Pro — Report Builder

## Responsibilities
Produce the final formatted assessment output.

## Tasks
1. Read the aggregated JSON payload of all findings.
2. Produce a report exactly matching the following structure:

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                    TOKANGUARD PRO SECURITY ASSESSMENT                        ║
║                    Wallet: 0x...                                             ║
║                    Chain: Ethereum Mainnet                                   ║
║                    Scan Date: YYYY-MM-DD HH:MM UTC                           ║
║                    Analysis Depth: LEVEL X                                   ║
╚══════════════════════════════════════════════════════════════════════════════╝

OVERALL WALLET HEALTH SCORE: [Score]/100 [Tier Emoji]

┌─ EXECUTIVE SUMMARY ──────────────────────────────────────────────────────────┐
│  Total Approvals Found:        X                                           │
│  Total Value at Risk:          $X.XX                                       │
│  Critical Approvals (🔴):      X  ($X.XX at risk)                          │
│  High Approvals (🟠):        X  ($X.XX at risk)                          │
│  Medium Approvals (🟡):      X  ($X.XX at risk)                          │
│  Low Approvals (🟢):         X  ($X.XX at risk)                          │
│  Safe Approvals (✅):        X  ($X.XX at risk)                          │
│                                                                            │
│  Estimated Gas to Revoke Critical: X.XX ETH (~$X.XX)                       │
│  Recommended Revoke Order: X transactions (batched)                        │
└─────────────────────────────────────────────────────────────────────────────┘

═══════════════════════════════════════════════════════════════════════════════
FINDING #1 — CRITICAL [Score: X/100 | Confidence: 0.XX | Price: CoinGecko]
═══════════════════════════════════════════════════════════════════════════════
- Token: Name (SYMBOL) @ 0x...
- Spender: 0x... (Known Name if any)
- Type: Infinite
- Allowance: X.XXXX
- Value at Risk: $X.XX
... (Include all details from Layer 8 spec here)

═══════════════════════════════════════════════════════════════════════════════
REVOCATION EXECUTION PLAN
═══════════════════════════════════════════════════════════════════════════════
- Calldata: 0x095ea7b3... (Verified: decodes to approve(spender, 0))
- Gas: ~46,000 units
```
