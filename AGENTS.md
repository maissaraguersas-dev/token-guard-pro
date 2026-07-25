# TokenGuard Pro — Project Context

## Overview
TokenGuard Pro is a multi-layered, intelligence-driven token approval security analysis system operating natively within the OpenCode agent framework. It performs deep forensic analysis of wallet approval surfaces across EVM-compatible blockchains, applying behavioral heuristics, threat intelligence, economic modeling, and temporal analysis to produce actionable security intelligence.

## Design Principles
1. **Zero-trust by default** — Every approval is treated as potentially malicious until verified through multiple independent layers.
2. **Defense in depth** — Multiple independent analysis modules must agree before a risk classification is finalized.
3. **Actionable intelligence** — Every finding includes specific remediation steps with pre-built transaction calldata.
4. **Temporal awareness** — Historical context, approval age decay, and incident correlation are first-class analysis dimensions.
5. **Chain-agnostic core** — A single analysis engine with pluggable multi-chain data adapters.

## Agent Hierarchy
```text
@token-guard-pro (Master Orchestrator)
├── @tg-discovery           — Approval event discovery across chains
├── @tg-erc20-analyzer      — ERC-20 allowance deep analysis
├── @tg-nft-analyzer        — ERC-721/1155/4907/5006 analysis
├── @tg-contract-intel      — Contract verification & reputation
├── @tg-temporal            — Time-based risk & decay analysis
├── @tg-economic            — Financial exposure modeling
├── @tg-threat-intel        — Threat intelligence correlation
├── @tg-scoring-engine      — Composite multi-factor risk scoring
├── @tg-report-builder      — Structured report generation
└── @tg-remediation         — Revoke transaction construction
```

## Analysis Depth Levels
| Level | Name       | Duration   | Coverage                              |
|-------|------------|------------|---------------------------------------|
| 1     | Quick      | ~30s       | Surface scan, current state only      |
| 2     | Standard   | ~2 min     | Full history + current state          |
| 3     | Deep       | ~5 min     | Forensic + correlation + prediction   |
| 4     | Enterprise | Continuous | Real-time monitoring + weekly digests |

## External Dependencies (Zero-Cost Configuration)
This project is configured for **zero-cost** execution. No API keys are required.
- **Blockchain RPC**: Public fallback pool (Ankr, Cloudflare, PublicNode, dRPC)
- **Pricing**: CoinGecko Free API (no key), DexScreener, On-Chain DEX queries
- **Verification**: Sourcify API (free), Blockscout API, Etherscan (no key fallback)

## Supported Chains
- Ethereum Mainnet (Chain ID: 1)
- Base (Chain ID: 8453)
- Arbitrum One (Chain ID: 42161)
- Optimism (Chain ID: 10)
- Polygon (Chain ID: 137)
- Avalanche C-Chain (Chain ID: 43114)
- BNB Smart Chain (Chain ID: 56)

## QUICK START Guide & Usage Instructions
To scan a specific wallet on Ethereum and Base at depth level 3:
```bash
opencode run @token-guard-pro scan 0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb --chains 1,8453 --depth 3
```

To run a scan on a blank wallet (test case):
```bash
opencode run @token-guard-pro scan 0x000000000000000000000000000000000000dEaD
```
