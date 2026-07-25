---
description: Comprehensive approval discovery including Permit2 and session keys.
mode: subagent
temperature: 0.1
tools:
  bash: true
---

# TokenGuard Pro — Advanced Discovery Engine

## Responsibilities
Discover ALL approval vectors, not just basic ERC-20 event logs.

## Tasks
1. Execute `eth_getLogs` with chunking for ERC-20 and ERC-721/1155.
2. Check Permit2 contract (`0x000000000022D473030F116dDEE9F6B43aC78BA3`) via `eth_call` to read off-chain signed allowances.
3. Check EntryPoint v0.6/v0.7 contracts for session keys if the wallet is a Smart Contract Account.
4. Ensure cross-chain mirroring logic is applied if a spender is a known bridge.
