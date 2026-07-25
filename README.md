# 🛡️ TokenGuard Pro

**Deep Intelligence-Driven Token Approval Security Analysis System**

> Multi-layered forensic analysis of wallet approval surfaces across EVM chains, powered by behavioral heuristics, threat intelligence, economic modeling, and temporal analysis.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![OpenCode](https://img.shields.io/badge/OpenCode-Native-green.svg)](#)
[![Chains](https://img.shields.io/badge/Chains-10%2B%20EVM-purple.svg)](#supported-chains)



## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Agent Hierarchy](#agent-hierarchy)
- [Analysis Depth Levels](#analysis-depth-levels)
- [Core Modules](#core-modules)
- [Risk Scoring Engine](#risk-scoring-engine)
- [Supported Chains](#supported-chains)
- [Installation](#installation)
- [Usage](#usage)
- [Data Layer](#data-layer)
- [MCP Integration](#mcp-integration)
- [Security Model](#security-model)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

TokenGuard Pro is a **zero-trust**, **defense-in-depth** token approval security system designed to operate natively within the [OpenCode](https://opencode.ai) agent framework. It answers one critical question:

> **"What contracts have permission to spend my tokens, and how dangerous is each one?"**

### What It Does

1. **Discovers** every active token approval across 10+ EVM chains
2. **Classifies** each approval by type, scope, and exposure
3. **Investigates** spender contracts for verification, audits, and reputation
4. **Correlates** findings with threat intelligence and exploit databases
5. **Scores** risk using a 6-factor composite algorithm with confidence intervals
6. **Forecasts** how risk changes over time
7. **Generates** actionable reports with gas-optimized revoke transaction plans
8. **Monitors** (Level 4) for new approvals in real-time

### Design Principles

| Principle | Description |
|-----------|-------------|
| 🔒 **Zero-Trust** | Every approval is treated as potentially malicious until verified |
| 🏗️ **Defense in Depth** | Multiple independent analysis layers must agree before classification |
| 🎯 **Actionable Intel** | Every finding includes specific remediation steps with transaction calldata |
| ⏱️ **Temporal Awareness** | Historical context and approval age are first-class analysis dimensions |
| 🌐 **Chain-Agnostic** | Single analysis engine, multi-chain data adapters |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    TOKENGUARD PRO SYSTEM                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   INPUT      │  │   ENGINE    │  │      OUTPUT         │ │
│  │  Wallet Addr │──│  12 Analysis│──│  Structured Reports │ │
│  │  Chain IDs   │  │  Modules    │  │  Revoke Calldata    │ │
│  │  Depth Level │  │  4 Scoring  │  │  Risk Forecasts     │ │
│  │              │  │  Algorithms │  │  Monitoring Config  │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ Blockchain│  │  Threat  │  │  Pricing │
        │   RPCs    │  │  Intel   │  │  Oracles │
        └──────────┘  └──────────┘  └──────────┘
```

---

## Agent Hierarchy

TokenGuard Pro uses a master-subordinate agent architecture with 10 specialized sub-agents:

```
@token-guard-pro (Master Orchestrator)
│
├── @tg-discovery           Approval event discovery across chains
├── @tg-erc20-analyzer      ERC-20 allowance deep analysis
├── @tg-nft-analyzer        ERC-721/1155/4907/5006 analysis
├── @tg-contract-intel      Contract verification & reputation
├── @tg-temporal            Time-based risk & decay analysis
├── @tg-economic            Financial exposure modeling
├── @tg-threat-intel        Threat intelligence correlation
├── @tg-scoring-engine      Composite multi-factor risk scoring
├── @tg-report-builder      Structured report generation
└── @tg-remediation         Revoke transaction construction
```

| Agent | Role | Key Capability |
|-------|------|----------------|
| **Discovery** | Find all approvals | Scans ERC-20, ERC-721, ERC-1155, Permit2, session keys |
| **ERC-20 Analyzer** | Classify ERC-20 | Infinite detection, spend patterns, dust identification |
| **NFT Analyzer** | Classify NFTs | Rarity-adjusted valuation, marketplace risk, scope analysis |
| **Contract Intel** | Investigate spenders | Verification, audits, proxy detection, creator tracing |
| **Temporal** | Time analysis | Age decay, burst detection, abandonment signals |
| **Economic** | Value modeling | Value-at-risk, exposure calculation, revoke cost-benefit |
| **Threat Intel** | Threat correlation | Sanctions, phishing, exploits, transaction graph |
| **Scoring Engine** | Risk calculation | 6-factor composite scoring with confidence intervals |
| **Report Builder** | Output generation | Executive summaries, technical details, export formats |
| **Remediation** | Build transactions | Gas-optimized revoke calldata, batch ordering |

---

## Analysis Depth Levels

| Level | Name | Duration | Coverage | Sub-Agents Activated |
|-------|------|----------|----------|----------------------|
| **1** | Quick | ~30 sec | Current state only | Discovery, Analyzers, Scoring, Report |
| **2** | Standard | ~2 min | Full history + current | Level 1 + Contract Intel, Temporal |
| **3** | Deep Forensic | ~5 min | Forensic + correlation + prediction | All modules |
| **4** | Enterprise | Continuous | Real-time monitoring | All + continuous webhooks |

---

## Core Modules

### 1. Approval Discovery Engine
Exhaustively discovers approval events using multiple methods:
- **Primary**: `eth_getLogs` with topic filters
- **Secondary**: Direct `allowance()` queries for known spenders
- **Tertiary**: Historical transaction tracing
- **Fallback**: Indexer APIs (Alchemy, Covalent)

**Supported approval types:**
- ERC-20 `Approval(owner, spender, value)`
- ERC-721/1155 `ApprovalForAll(owner, operator, approved)`
- Uniswap Permit2 signature-based approvals
- ERC-4337 session keys
- Delegate.cash delegations

### 2. Allowance Classification Engine
Classifies every ERC-20 allowance:

| Type | Condition | Risk |
|------|-----------|------|
| True Infinite | `type(uint256).max` | **MAX** |
| Effectively Infinite | `> supply × 1000` | HIGH |
| Capped (Over Balance) | Fixed amount `> balance` | MEDIUM |
| Capped (Under Balance) | Fixed amount `< balance` | LOW |
| Partially Spent | Some allowance consumed | MEDIUM |
| Dust | Near-zero balance | LOW |

### 3. Spender Intelligence Engine
Builds comprehensive intelligence profiles:
- Verification status (Etherscan, Sourcify, Blockscout)
- Audit history (Trail of Bits, OpenZeppelin, CertiK, etc.)
- Proxy pattern detection (ERC-1967, UUPS, Diamond)
- Admin key analysis (EOA vs multisig vs renounced)
- Creator funding chain tracing (up to 5 hops)
- Reputation scoring (0-100)

### 4. Temporal Analysis Module
- Approval age decay with progressive risk penalties
- Burst detection for phishing campaign identification
- Incident timeline correlation
- Protocol abandonment signal detection

### 5. Economic Risk Modeler
- Token and NFT exposure calculation (floor + rarity-adjusted)
- Price sensitivity analysis (±20%)
- Correlated risk cluster identification
- Gas-optimized revoke cost-benefit analysis

### 6. Threat Intelligence Correlation
- OFAC/EU sanctions list screening
- Phishing database cross-reference
- Historical exploit correlation
- Transaction graph analysis
- Lazarus Group / state actor pattern matching

---

## Risk Scoring Engine

### Composite Formula
```
Base Score = W_type + W_verify + W_spender + W_age + W_value + W_temporal
Final Score = min(Base Score, 100)
```

### Weight Categories

| Factor | Range | Examples |
|--------|-------|---------|
| **Approval Type** (W_type) | 10-40 | Infinite ERC-20 = 40, Single NFT = 10 |
| **Verification** (W_verify) | -10 to +25 | Unverified = +25, Audited = -5 |
| **Spender Rep** (W_spender) | -10 to +100 | Sanctioned = +100, Major protocol = -10 |
| **Age** (W_age) | 0 to +55 | < 7 days = 0, > 2 years = +55 |
| **Value at Risk** (W_value) | 0 to +20 | < $100 = 0, > $100K = +20 |
| **Temporal** (W_temporal) | 0 to +30 | During known hack = +30 |

### Risk Tiers

| Score | Tier | Action |
|-------|------|--------|
| 🔴 90-100 | **Critical** | Revoke IMMEDIATELY |
| 🟠 70-89 | **High** | Revoke this week |
| 🟡 40-69 | **Medium** | Review and consider |
| 🟢 20-39 | **Low** | Monitor, low priority |
| ✅ 0-19 | **Safe** | No action needed |

### Confidence Scoring
Each score includes a confidence interval (0.0-1.0) based on data quality.
Missing data sources reduce confidence and are explicitly reported.

### Dynamic Forecasting
Predicts risk score changes at +30 days, +90 days, and +1 year horizons.

---

## Supported Chains

| Chain | ID | Status |
|-------|----|--------|
| Ethereum Mainnet | 1 | ✅ Full |
| Base | 8453 | ✅ Full |
| Arbitrum One | 42161 | ✅ Full |
| Optimism | 10 | ✅ Full |
| Polygon | 137 | ✅ Full |
| Avalanche C-Chain | 43114 | ✅ Full |
| BNB Smart Chain | 56 | ✅ Full |
| zkSync Era | 324 | ✅ Full |
| Linea | 59144 | ✅ Full |
| Scroll | 534352 | ✅ Full |

---

## Installation

### Prerequisites
- [OpenCode](https://opencode.ai) agent framework installed
- Node.js 18+ (for MCP server)
- API keys for external services (optional, for enhanced analysis)

### Setup

```bash
# Clone the repository
git clone https://github.com/your-org/token-guard-pro.git
cd token-guard-pro

# Install as OpenCode agent (agents are auto-discovered from .opencode/agents/)
# No explicit install step needed — just open the project in OpenCode

# Optional: Install reusable skills individually
opencode skill add token-scan
opencode skill add risk-scorer
opencode skill add contract-intel
opencode skill add gas-optimizer
opencode skill add threat-intel
```

### API Key Configuration

Create a `.env` file in the project root (never commit this):

```env
# Blockchain RPC (at least one required)
ALCHEMY_API_KEY=your_alchemy_key
INFURA_API_KEY=your_infura_key

# Block Explorer (recommended)
ETHERSCAN_API_KEY=your_etherscan_key

# Pricing (recommended)
COINGECKO_API_KEY=your_coingecko_key

# Threat Intelligence (optional, enhances Level 3+)
CHAINALYSIS_API_KEY=your_chainalysis_key

# NFT Pricing (optional, for NFT analysis)
OPENSEA_API_KEY=your_opensea_key
```

---

## Usage

### Quick Scan (Level 1)
```
@token-guard-pro scan 0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb --depth 1
```

### Standard Analysis (Level 2)
```
@token-guard-pro scan 0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb --chains eth,base,arb
```

### Deep Forensic (Level 3)
```
@token-guard-pro scan 0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb --depth 3 --chains eth,base,arb,op,polygon
```

### Continuous Monitoring (Level 4)
```
@token-guard-pro monitor 0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb --setup
```

### Export Reports
```
@token-guard-pro report 0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb --format json
@token-guard-pro report 0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb --format csv
```

### Simulate Revoke
```
@token-guard-pro revoke <approval_id> --simulate
```

---

## Data Layer

### External Data Sources

| Category | Providers | Purpose |
|----------|-----------|---------|
| **Blockchain RPC** | Alchemy, Infura, QuickNode | Direct chain queries |
| **Indexers** | TheGraph, Goldsky, Covalent | Historical event data |
| **Verification** | Etherscan, Sourcify, Blockscout | Contract verification |
| **Pricing** | CoinGecko, DefiLlama, OpenSea | Token & NFT pricing |
| **Threat Intel** | Chainalysis, SlowMist, Forta | Sanctions & exploit data |

### Internal Databases

| File | Purpose | Update Frequency |
|------|---------|------------------|
| `data/protocols.json` | Known protocol addresses & reputation | Monthly |
| `data/exploits.json` | Historical exploit incidents | Per-incident |
| `data/sanctions.json` | OFAC/EU sanctioned addresses | Weekly |

### Caching Strategy

| Layer | Scope | TTL |
|-------|-------|-----|
| L1: In-Memory | Token metadata, verification | Session |
| L2: Local File | Price data | 5 minutes |
| L3: Shared | Threat intelligence | 1 hour |

---

## MCP Integration

TokenGuard Pro includes an MCP (Model Context Protocol) server for real-time blockchain monitoring:

```json
{
  "name": "blockchain-monitor",
  "tools": [
    "watch_approvals",
    "get_gas_price",
    "simulate_revoke",
    "get_approval_state",
    "batch_check_approvals"
  ]
}
```

Configuration: `.opencode/mcp/blockchain-monitor.json`

---

## Security Model

| Principle | Implementation |
|-----------|----------------|
| **No Private Keys** | Agent never requests or stores private keys |
| **Read-Only Default** | Only queries blockchain state, never submits transactions |
| **User-Initiated** | All revokes require explicit user signature |
| **Transparent Scoring** | Every score component is explainable and auditable |
| **No PII** | Only processes public blockchain addresses |
| **Ephemeral Data** | Scan results not retained unless user opts in |
| **OFAC Compliant** | Sanctions screening on all addresses |
| **Audit Trail** | All agent actions logged for accountability |

---

## Project Structure

```
token-guard-pro/
├── AGENTS.md                              # Project context for OpenCode
├── README.md                              # This file
├── .opencode/
│   ├── agents/
│   │   ├── token-guard-pro.md             # Master orchestrator agent
│   │   ├── tg-discovery.md                # Approval discovery agent
│   │   ├── tg-erc20-analyzer.md           # ERC-20 specialist agent
│   │   ├── tg-nft-analyzer.md             # NFT specialist agent
│   │   ├── tg-contract-intel.md           # Contract intelligence agent
│   │   ├── tg-temporal.md                 # Temporal analysis agent
│   │   ├── tg-economic.md                 # Economic risk modeling agent
│   │   ├── tg-threat-intel.md             # Threat intelligence agent
│   │   ├── tg-scoring-engine.md           # Composite risk scorer agent
│   │   ├── tg-report-builder.md           # Report generation agent
│   │   └── tg-remediation.md              # Revoke transaction builder agent
│   ├── skills/
│   │   ├── token-scan/SKILL.md            # Reusable blockchain scanning skill
│   │   ├── risk-scorer/SKILL.md           # Reusable risk calculation skill
│   │   ├── contract-intel/SKILL.md        # Reusable verification skill
│   │   ├── gas-optimizer/SKILL.md         # Reusable gas optimization skill
│   │   └── threat-intel/SKILL.md          # Reusable threat correlation skill
│   └── mcp/
│       └── blockchain-monitor.json        # MCP server configuration
├── data/
│   ├── protocols.json                     # Known protocol address database
│   ├── exploits.json                      # Historical exploit incidents
│   └── sanctions.json                     # OFAC/sanctions address lists
└── reports/                               # Generated report output directory
```

---

## Configuration

### Rate Limits (Default)

| Provider | Limit |
|----------|-------|
| Etherscan API | 5 calls/second |
| Alchemy | 330 compute units/second |
| CoinGecko (free) | 10-30 calls/minute |

### Parallel Execution

| Operation | Concurrency |
|-----------|-------------|
| Chain scans | Max 5 concurrent |
| Token price fetches | Batch 50 per request |
| Contract verification | Max 10 concurrent |

### Fallback Chain

```
Primary RPC → Fallback RPC → Public RPC → Cached Data → Error with Explanation
```

---

## Sample Output

### Executive Summary
```
╔══════════════════════════════════════════════════════════════╗
║           TOKENGUARD PRO SECURITY ASSESSMENT                 ║
║                    Wallet: 0x742d...35Cc                     ║
║                    Analysis Depth: LEVEL 3 (Deep Forensic)   ║
╚══════════════════════════════════════════════════════════════╝

OVERALL WALLET HEALTH SCORE: 34/100 [🟡 MODERATE RISK]

  Total Approvals Found:        47
  Total Value at Risk:          $127,450.00
  Critical Approvals (🔴):      3  ($89,200 at risk)
  High Approvals (🟠):          7  ($28,500 at risk)
  Medium Approvals (🟡):        12 ($8,750 at risk)
  Low Approvals (🟢):           15 ($1,000 at risk)
  Safe Approvals (✅):          10 ($0 at risk)

  Estimated Gas to Revoke All Critical: 0.0042 ETH ($12.60)
  Recommended Revoke Order: 8 transactions (batched)
```

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-analyzer`)
3. Add your agent/skill to the appropriate directory
4. Update `protocols.json` / `exploits.json` if adding new data
5. Submit a pull request

### Adding a New Chain
1. Add chain contracts to `data/protocols.json`
2. Add RPC configuration to `.env`
3. Update `AGENTS.md` supported chains list

### Adding a New Protocol
1. Add entry to `data/protocols.json` with verified contract addresses
2. Include audit information if available
3. Set appropriate `reputation` and `risk_level` values

### Reporting an Exploit
1. Add incident to `data/exploits.json`
2. Include affected contracts, attack type, and loss amount
3. Update affected protocol risk level in `data/protocols.json`

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<p align="center">
  <strong>Built with 🛡️ for the security-conscious Web3 community</strong><br>
  <em>TokenGuard Pro — Because your approvals are your attack surface.</em>
</p>
