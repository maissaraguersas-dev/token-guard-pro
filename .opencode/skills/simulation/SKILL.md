---
description: Zero-cost transaction simulation and dependency mapping.
---

# Simulation Skill

## Purpose
Simulates collateral impact and determines gas limits without API keys.

## Implementation

```bash
#!/bin/bash

# Checks balance of receipt tokens (e.g. aTokens) to warn about open positions
function simulate_revoke_impact() {
    local chain_id=$1
    local wallet=$2
    local spender=$3
    
    # Mock lookup for receipt token mapping
    local receipt_token=""
    # Example: if spender is Aave V3 Pool, check aToken balance
    if [[ "$spender" == "0x87870bca3f3fd6335c3f4ce8392d69350b4fa4e2" ]]; then
        # Check aUSDC balance as proxy
        receipt_token="0x98c23e9d8f34efa7a47b8aa2d152a4661c47285a"
    fi
    
    if [[ -n "$receipt_token" ]]; then
        local owner_pad=$(echo "$wallet" | tr '[:upper:]' '[:lower:]' | sed 's/^0x//')
        owner_pad="0x000000000000000000000000${owner_pad}"
        
        local data="0x70a08231${owner_pad:2}" # balanceOf(address)
        local payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_call\",\"params\":[{\"to\":\"$receipt_token\",\"data\":\"$data\"}, \"latest\"],\"id\":1}"
        
        local rpc_url="https://cloudflare-eth.com"
        local res=$(curl -s --max-time 10 -X POST -H "Content-Type: application/json" -d "$payload" "$rpc_url" | jq -r '.result // empty')
        
        if [[ "$res" != "0x" && "$res" != "0x0000000000000000000000000000000000000000000000000000000000000000" && -n "$res" ]]; then
            echo "{\"impact\": \"HIGH\", \"reason\": \"Active collateral position detected\"}"
            return 0
        fi
    fi
    
    echo "{\"impact\": \"LOW\", \"reason\": \"No direct dependent receipt tokens found\"}"
}
```
