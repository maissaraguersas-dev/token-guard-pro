---
description: Reusable skill for discovering token approval events on EVM blockchains.
---

# Token Scan Skill

## Purpose
Generic, reusable approval discovery engine.

## Installation
```bash
opencode skill add token-scan
```

## Implementation

The following bash functions provide robust, zero-cost interaction with the blockchain using smart RPC fallbacks, block chunking, and current allowance checks.

```bash
#!/bin/bash
# Token Scan Bash Library

declare -A RPC_POOL=(
  [1]="https://cloudflare-eth.com https://ethereum.publicnode.com https://eth.drpc.org"
  [8453]="https://base.publicnode.com https://base.drpc.org"
  [42161]="https://arbitrum.publicnode.com https://arbitrum.drpc.org"
  [10]="https://optimism.publicnode.com https://optimism.drpc.org"
  [137]="https://polygon.publicnode.com https://polygon.drpc.org"
  [56]="https://bsc.publicnode.com https://bsc.drpc.org"
  [43114]="https://avalanche.publicnode.com"
)

# A1: Robust RPC Fallback Logic
function rpc_call() {
    local chain_id=$1
    local payload=$2
    local pool=${RPC_POOL[$chain_id]}
    
    for url in $pool; do
        # MANDATORY FIX: 10 second timeout
        local response=$(curl -s --max-time 10 -X POST -H "Content-Type: application/json" -d "$payload" "$url")
        if [[ $? -eq 0 ]]; then
            local err=$(echo "$response" | jq -r '.error // empty')
            if [[ -z "$err" ]]; then
                echo "$response" | jq -c '.result'
                return 0
            elif [[ "$err" != *"rate limit"* && "$err" != *"Too Many Requests"* && "$err" != *"block range"* ]]; then
                echo "{\"error\": $err}"
                return 1
            fi
        fi
    done
    echo "{\"error\": \"All RPCs failed for chain $chain_id\"}"
    return 1
}

function get_current_block() {
    local chain_id=$1
    local payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_blockNumber\",\"params\":[],\"id\":1}"
    local res=$(rpc_call "$chain_id" "$payload")
    if [[ "$res" != *"error"* && "$res" != "null" ]]; then
        printf "%d" $(echo "$res" | tr -d '"')
    else
        echo -1
    fi
}

function pad_address() {
    # MANDATORY FIX: Address normalization (toLowerCase)
    local addr=$(echo "$1" | tr '[:upper:]' '[:lower:]' | sed 's/^0x//')
    echo "0x000000000000000000000000${addr}"
}

# A3: Direct Contract Reads
function check_allowance() {
    local chain_id=$1
    local token=$2
    local owner=$3
    local spender=$4
    local owner_pad=$(pad_address "$owner" | sed 's/^0x//')
    local spender_pad=$(pad_address "$spender" | sed 's/^0x//')
    local data="0xdd62ed3e${owner_pad}${spender_pad}"
    local payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_call\",\"params\":[{\"to\":\"$token\",\"data\":\"$data\"}, \"latest\"],\"id\":1}"
    local res=$(rpc_call "$chain_id" "$payload")
    if [[ "$res" != *"error"* && "$res" != "null" && "$res" != "\"0x\"" ]]; then
        echo "$res" | tr -d '"'
    else
        echo "0x0"
    fi
}

# A2 & A4: Event Log Scanning with Chunking
function get_erc20_approvals() {
    local chain_id=$1
    local wallet=$2
    local scan_depth=${3:-10000} # Default 10000 blocks for speed, override to large number for full scan
    
    local latest=$(get_current_block "$chain_id")
    if [[ $latest -eq -1 ]]; then
        echo "{\"error\": \"Failed to get latest block\"}"
        return 1
    fi
    
    local topic0="0x8c5be1e5ebec7d5bd14f71427d1e84f3dd0314c0f7b2291e5b200ac8c7c3b925"
    local topic1=$(pad_address "$wallet")
    
    local start_block=$((latest - scan_depth))
    if [[ $start_block -lt 0 ]]; then start_block=0; fi
    
    local all_logs="[]"
    local chunk_size=2000
    
    # Chunked scanning
    for (( i=start_block; i<=latest; i+=chunk_size )); do
        local to_block=$((i + chunk_size - 1))
        if [[ $to_block -gt $latest ]]; then to_block=$latest; fi
        
        local hex_from=$(printf "0x%x" $i)
        local hex_to=$(printf "0x%x" $to_block)
        
        local payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_getLogs\",\"params\":[{\"fromBlock\":\"$hex_from\",\"toBlock\":\"$hex_to\",\"topics\":[\"$topic0\", \"$topic1\"]}],\"id\":1}"
        local logs=$(rpc_call "$chain_id" "$payload")
        
        if [[ "$logs" != *"error"* && "$logs" != "null" ]]; then
            all_logs=$(echo "$all_logs" "$logs" | jq -c '. + .')
        fi
    done
    
    # Verify current allowance for each found spender to ignore revoked ones
    echo "$all_logs" | jq -c 'unique_by(.address + .topics[2])' | while read -r log; do
        local token=$(echo "$log" | jq -r '.address' | tr '[:upper:]' '[:lower:]')
        local spender="0x"$(echo "$log" | jq -r '.topics[2]' | cut -c 27-66 | tr '[:upper:]' '[:lower:]')
        local current_allowance=$(check_allowance "$chain_id" "$token" "$wallet" "$spender")
        
        # Only output if allowance > 0
        if [[ "$current_allowance" != "0x0" && "$current_allowance" != "0x0000000000000000000000000000000000000000000000000000000000000000" ]]; then
            echo "{\"token\": \"$token\", \"spender\": \"$spender\", \"allowance\": \"$current_allowance\"}"
        fi
    done
}

function get_nft_approvals() {
    local chain_id=$1
    local wallet=$2
    local scan_depth=${3:-10000}
    
    local latest=$(get_current_block "$chain_id")
    if [[ $latest -eq -1 ]]; then return 1; fi
    
    local topic0="0x17307eab39ab6107e8899845ad3d59bd9653f200a220092c4c5d9d8e8f4e3b5"
    local topic1=$(pad_address "$wallet")
    local start_block=$((latest - scan_depth))
    if [[ $start_block -lt 0 ]]; then start_block=0; fi
    local chunk_size=2000
    
    for (( i=start_block; i<=latest; i+=chunk_size )); do
        local to_block=$((i + chunk_size - 1))
        if [[ $to_block -gt $latest ]]; then to_block=$latest; fi
        local hex_from=$(printf "0x%x" $i)
        local hex_to=$(printf "0x%x" $to_block)
        
        local payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_getLogs\",\"params\":[{\"fromBlock\":\"$hex_from\",\"toBlock\":\"$hex_to\",\"topics\":[\"$topic0\", \"$topic1\"]}],\"id\":1}"
        local logs=$(rpc_call "$chain_id" "$payload")
        
        if [[ "$logs" != *"error"* && "$logs" != "null" ]]; then
            # Verify isApprovedForAll state
            echo "$logs" | jq -c '.[]' | while read -r log; do
                local token=$(echo "$log" | jq -r '.address' | tr '[:upper:]' '[:lower:]')
                local operator="0x"$(echo "$log" | jq -r '.topics[2]' | cut -c 27-66 | tr '[:upper:]' '[:lower:]')
                
                # Check current state (isApprovedForAll selector: 0xe985e9c5)
                local owner_pad=$(pad_address "$wallet" | sed 's/^0x//')
                local operator_pad=$(pad_address "$operator" | sed 's/^0x//')
                local data="0xe985e9c5${owner_pad}${operator_pad}"
                local check_payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_call\",\"params\":[{\"to\":\"$token\",\"data\":\"$data\"}, \"latest\"],\"id\":1}"
                local is_approved=$(rpc_call "$chain_id" "$check_payload" | tr -d '"')
                
                # if approved (ends in 1)
                if [[ "$is_approved" == *"1" ]]; then
                    echo "{\"token\": \"$token\", \"operator\": \"$operator\"}"
                fi
            done
        fi
    done
}

function get_token_metadata() {
    local chain_id=$1
    local token=$2
    # B1: Handle metadata and non-standard ERC-20s
    local name_payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_call\",\"params\":[{\"to\":\"$token\",\"data\":\"0x06fdde03\"}, \"latest\"],\"id\":1}"
    local name_hex=$(rpc_call "$chain_id" "$name_payload")
    
    local sym_payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_call\",\"params\":[{\"to\":\"$token\",\"data\":\"0x95d89b41\"}, \"latest\"],\"id\":1}"
    local sym_hex=$(rpc_call "$chain_id" "$sym_payload")
    
    local dec_payload="{\"jsonrpc\":\"2.0\",\"method\":\"eth_call\",\"params\":[{\"to\":\"$token\",\"data\":\"0x313ce567\"}, \"latest\"],\"id\":1}"
    local dec_hex=$(rpc_call "$chain_id" "$dec_payload")
    
    echo "{\"name_hex\": \"$name_hex\", \"sym_hex\": \"$sym_hex\", \"dec_hex\": \"$dec_hex\"}"
}
```
