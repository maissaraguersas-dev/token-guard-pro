---
description: Universal risk calculation framework and multi-source pricing engine.
---

# Risk Scorer Skill

## Purpose
Multi-source pricing fallback and composite risk score calculations.

## Implementation

```bash
#!/bin/bash

function get_cg_platform() {
    case $1 in
        1) echo "ethereum" ;;
        8453) echo "base" ;;
        42161) echo "arbitrum-one" ;;
        10) echo "optimism" ;;
        137) echo "polygon-pos" ;;
        56) echo "binance-smart-chain" ;;
        43114) echo "avalanche" ;;
        *) echo "unknown" ;;
    esac
}

# B2: Rate limits, multiple fallbacks, and handling unknown prices
function get_token_price() {
    local chain_id=$1
    local token=$(echo "$2" | tr '[:upper:]' '[:lower:]')
    local cg_platform=$(get_cg_platform "$chain_id")
    
    # Priority 1: CoinGecko Free Tier (implementing a small sleep for rate limiting if called in loop)
    if [[ "$cg_platform" != "unknown" ]]; then
        local cg_url="https://api.coingecko.com/api/v3/simple/token_price/${cg_platform}?contract_addresses=${token}&vs_currencies=usd"
        # MANDATORY FIX: 10 second timeout
        local cg_res=$(curl -s --max-time 10 "$cg_url")
        local price=$(echo "$cg_res" | jq -r ".[\"${token}\"].usd // empty")
        
        if [[ -n "$price" && "$price" != "null" ]]; then
            echo "{\"price\": $price, \"source\": \"coingecko\", \"confidence_penalty\": 0}"
            sleep 2 # basic rate limiting for free tier
            return 0
        fi
    fi
    
    # Priority 2: DexScreener Fallback
    local ds_url="https://api.dexscreener.com/latest/dex/tokens/${token}"
    local ds_res=$(curl -s --max-time 10 "$ds_url")
    local ds_price=$(echo "$ds_res" | jq -r '.pairs[0].priceUsd // empty')
    if [[ -n "$ds_price" && "$ds_price" != "null" ]]; then
        echo "{\"price\": $ds_price, \"source\": \"dexscreener\", \"confidence_penalty\": -0.05}"
        return 0
    fi
    
    # Unknown price
    echo "{\"price\": 0, \"source\": \"unknown\", \"confidence_penalty\": -0.15}"
    return 1
}

# E1 & E2: Score calculation & Confidence scoring
function calculate_risk_score() {
    local w_type=$1
    local w_verify=$2
    local w_spender=$3
    local w_age=$4
    local w_value=$5
    local w_temporal=$6
    
    local base_score=$(($w_type + $w_verify + $w_spender + $w_age + $w_value + $w_temporal))
    if (( base_score > 100 )); then
        echo 100
    else
        echo $base_score
    fi
}

function calculate_confidence() {
    local price_pen=$1
    local verify_pen=$2
    local rep_pen=$3
    local rpc_pen=$4
    
    # Bash does not support floating point math directly, using awk
    local conf=$(echo "1.0 $price_pen $verify_pen $rep_pen $rpc_pen" | awk '{print $1 + $2 + $3 + $4 + $5}')
    local min_conf=0.30
    local is_less=$(echo "$conf < $min_conf" | bc -l)
    if [ "$is_less" -eq 1 ]; then
        echo "$min_conf"
    else
        echo "$conf"
    fi
}

# MANDATORY FIX: Decimal Handling
function format_amount() {
    local raw_amount_hex=$1
    local decimals_hex=$2
    
    local raw_dec=$((raw_amount_hex))
    local dec=$((decimals_hex))
    
    # displayAmount = rawAmount / (10 ** decimals)
    local formatted=$(echo "$raw_dec / 10^$dec" | bc -l | awk '{printf "%f", $0}')
    echo "$formatted"
}

function calculate_value_at_risk() {
    local formatted_amount=$1
    local price=$2
    local value=$(echo "$formatted_amount * $price" | bc -l | awk '{printf "%.2f", $0}')
    echo "$value"
}
```
