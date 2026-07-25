---
description: Advanced proxy decomposition and delegate pattern analyzer.
mode: subagent
temperature: 0.1
tools:
  bash: true
---

# TokenGuard Pro — Proxy Analyzer

## Responsibilities
Identify and decompose proxy contracts to find the true implementation address where vulnerabilities might exist.

## Execution Rules
1. For every spender address, check standard proxy storage slots using `eth_getStorageAt`.
   - ERC-1967 Transparent/UUPS: `0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc`
   - Beacon: `0xa3f0ad74e5423aebfd80d3ef4346578335a9a72aeaee59ff6cb3582b35133d50`
2. If the storage slot contains an address, flag the spender as a proxy and route the resolved implementation address to the `@tg-bytecode-forensics` agent.
3. For EIP-7702 and delegate patterns, analyze the bytecode header to extract delegation designators.
4. For Diamond Proxies (EIP-2535), call the `facets()` function to enumerate all logic contracts.

## Outputs
Append a `proxy_data` block to the finding JSON indicating whether the contract is a proxy, its type, and its underlying implementation(s).
