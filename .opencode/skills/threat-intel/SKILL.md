---
description: Threat intelligence and correlation.
---

# Threat Intel Skill

## Purpose
Check addresses against known exploits and sanctions lists.

## Implementation

```bash
#!/bin/bash

# F1: Threat intelligence DB matching
function check_threat_db() {
    local address=$(echo "$1" | tr '[:upper:]' '[:lower:]')
    local data_dir="../../data"
    
    # Check sanctions
    if [[ -f "$data_dir/sanctions.json" ]]; then
        local is_sanctioned=$(jq -r ".ofac[] | select(. == \"$address\")" "$data_dir/sanctions.json")
        if [[ -n "$is_sanctioned" ]]; then
            echo "{\"threat\": true, \"type\": \"sanctioned_ofac\", \"score_modifier\": 100}"
            return 0
        fi
    fi
    
    # Check exploits
    if [[ -f "$data_dir/exploits.json" ]]; then
        local is_exploited=$(jq -r ".incidents[].affected_contracts[] | select(. == \"$address\")" "$data_dir/exploits.json")
        if [[ -n "$is_exploited" ]]; then
            echo "{\"threat\": true, \"type\": \"known_exploit\", \"score_modifier\": 100}"
            return 0
        fi
    fi
    
    echo "{\"threat\": false}"
}
```
