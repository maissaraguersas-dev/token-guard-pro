---
description: Graph traversal and funding source tracing logic.
---

# Transaction Graph Skill

## Purpose
Trace funding sources and internal transactions using Blockscout APIs.

## Implementation

```bash
#!/bin/bash

# Trace the original funder of an address (up to 3 hops for speed)
function trace_funding_source() {
    local chain_id=$1
    local address=$2
    
    local bs_prefix=""
    case $chain_id in
        1) bs_prefix="eth" ;;
        8453) bs_prefix="base" ;;
        42161) bs_prefix="arbitrum" ;;
        10) bs_prefix="optimism" ;;
        137) bs_prefix="polygon" ;;
        *) echo "{\"error\": \"Unsupported chain for graph analysis\"}"; return 1 ;;
    esac
    
    # Hop 1: Who sent the first transaction to this address?
    local tx_url="https://${bs_prefix}.blockscout.com/api?module=account&action=txlist&address=${address}&sort=asc&page=1&offset=1"
    local tx_res=$(curl -s --max-time 10 "$tx_url")
    local funder=$(echo "$tx_res" | jq -r ".result[0].from // empty")
    
    if [[ -z "$funder" || "$funder" == "null" ]]; then
        echo "{\"funding_source\": \"unknown\", \"hops\": 0}"
        return 0
    fi
    
    # Check if funder is known high-risk (Tornado, Railgun, etc)
    # Using hardcoded subset for zero-cost bash implementation
    if [[ "$funder" == "0x12d66f87a04a9e220743712ce6d9bb1b5616b8fc" || "$funder" == "0x47ce0c6ed5b0ce3d3a51fdb1c52dc66a7c3c2936" ]]; then
        echo "{\"funding_source\": \"tornado_cash\", \"hops\": 1, \"funder_address\": \"$funder\"}"
        return 0
    fi
    
    echo "{\"funding_source\": \"eoa\", \"hops\": 1, \"funder_address\": \"$funder\"}"
}
```
