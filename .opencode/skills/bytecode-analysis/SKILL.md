---
description: Static EVM Bytecode analysis utilities.
---

# Bytecode Analysis Skill

## Purpose
Extracts EVM function selectors and structural complexity metrics from unverified contracts.

## Implementation

```bash
#!/bin/bash

function extract_function_selectors() {
    local chain_id=$1
    local address=$2
    
    local rpc_url="https://cloudflare-eth.com"
    if [[ "$chain_id" == "8453" ]]; then rpc_url="https://base.publicnode.com"; fi
    
    local payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_getCode\",\"params\":[\"$address\", \"latest\"],\"id\":1}"
    local code=$(curl -s --max-time 10 -X POST -H "Content-Type: application/json" -d "$payload" "$rpc_url" | jq -r '.result // empty')
    
    if [[ "$code" == "0x" || -z "$code" ]]; then
        echo "{\"error\": \"No bytecode\"}"
        return 1
    fi
    
    # Strip 0x
    local bytecode=$(echo "$code" | sed 's/^0x//')
    local code_size=$((${#bytecode} / 2))
    
    # Simple bash heuristic to extract 4-byte selectors (PUSH4 0xXXXXXX -> EQ)
    # EVM PUSH4 opcode is 0x63 followed by 4 bytes.
    # We use grep/sed to find 63........14 (14 is EQ) pattern.
    local selectors=$(echo "$bytecode" | grep -o '63........14' | sed 's/^63\(........\)14$/0x\1/')
    
    # Flag known dangerous
    local has_selfdestruct="false"
    if [[ "$bytecode" == *"ff"* ]]; then
        # 0xff is SELFDESTRUCT. Note: this is a weak heuristic in raw bash,
        # but serves as a static indicator.
        has_selfdestruct="true"
    fi
    
    local has_delegatecall="false"
    if [[ "$bytecode" == *"f4"* ]]; then
        # 0xf4 is DELEGATECALL
        has_delegatecall="true"
    fi
    
    # Convert selectors to JSON array
    local sel_json=$(echo "$selectors" | jq -R . | jq -s -c .)
    if [[ "$sel_json" == "[]" || "$sel_json" == "[null]" || "$sel_json" == "[\"\"]" ]]; then
        sel_json="[]"
    fi
    
    echo "{\"code_size\": $code_size, \"selectors\": $sel_json, \"has_selfdestruct\": $has_selfdestruct, \"has_delegatecall\": $has_delegatecall}"
}
```
