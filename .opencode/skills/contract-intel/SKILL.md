---
description: Contract verification checks and on-chain heuristics.
---

# Contract Intel Skill

## Purpose
Checks verified source code and contract deployment analytics.

## Implementation

```bash
#!/bin/bash

# C1, C2, C3, C4: robust json parsing and fallback checks
function check_verification() {
    local chain_id=$1
    local address=$2
    
    # Priority 1: Sourcify
    local sourcify_url="https://sourcify.dev/server/check-all-by-addresses?addresses=${address}&chainIds=${chain_id}"
    # MANDATORY FIX: 10 second timeout
    local sourcify_res=$(curl -s --max-time 10 "$sourcify_url")
    local status=$(echo "$sourcify_res" | jq -r ".[0].status // empty")
    if [[ "$status" == "perfect" || "$status" == "partial" ]]; then
        echo "{\"verified\": true, \"source\": \"sourcify\"}"
        return 0
    fi
    
    # Priority 2: Blockscout
    local bs_prefix=""
    case $chain_id in
        1) bs_prefix="eth" ;;
        8453) bs_prefix="base" ;;
        42161) bs_prefix="arbitrum" ;;
        10) bs_prefix="optimism" ;;
        137) bs_prefix="polygon" ;;
    esac
    
    if [[ -n "$bs_prefix" ]]; then
        local bs_url="https://${bs_prefix}.blockscout.com/api?module=contract&action=getabi&address=${address}"
        local bs_res=$(curl -s --max-time 10 "$bs_url")
        local bs_status=$(echo "$bs_res" | jq -r ".status // empty")
        if [[ "$bs_status" == "1" ]]; then
            echo "{\"verified\": true, \"source\": \"blockscout\"}"
            return 0
        fi
    fi
    
    # Priority 3: Etherscan (only Eth 1, respects limit)
    if [[ "$chain_id" == "1" ]]; then
        local es_url="https://api.etherscan.io/api?module=contract&action=getabi&address=${address}"
        local es_res=$(curl -s --max-time 10 "$es_url")
        local es_status=$(echo "$es_res" | jq -r ".status // empty")
        if [[ "$es_status" == "1" ]]; then
            sleep 5 # respect rate limit of Etherscan without key
            echo "{\"verified\": true, \"source\": \"etherscan\"}"
            return 0
        fi
    fi
    
    echo "{\"verified\": false, \"source\": \"none\"}"
}

# D1: EOA vs Contract
function check_is_eoa() {
    local chain_id=$1
    local address=$2
    local payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_getCode\",\"params\":[\"$address\", \"latest\"],\"id\":1}"
    # Requires rpc_call to be in environment
    local code=$(curl -s --max-time 10 -X POST -H "Content-Type: application/json" -d "$payload" "https://cloudflare-eth.com" | jq -r '.result // empty')
    
    if [[ "$code" == "0x" || "$code" == "" ]]; then
        echo "true"
    else
        # check size for D3 heuristics
        local size=$((${#code} / 2 - 1))
        echo "{\"is_eoa\": false, \"size\": $size}"
    fi
}
```
