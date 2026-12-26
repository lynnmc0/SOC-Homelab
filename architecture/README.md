# Network architecture

## Current setup

```mermaid
flowchart LR
    subgraph mac["MacBook Pro (Apple Silicon)"]
        T["Mac Terminal<br/>attacker and analyst"]
        subgraph nat["VMware Fusion NAT network"]
            L["lab-target"]
            W["wazuh-server"]
        end
    end
    I(["Internet"])
    T -->|"SSH, port 22"| L
    T -->|"SSH and dashboard, ports 22 and 443"| W
    L -->|"agent, port 1517"| W
    nat -->|"updates only, outbound"| I
```

| Machine | Role | IP |
|---|---|---|
| Mac | Attacker and analyst | [FILL IN: usually ends in .1] |
| `wazuh-server` | SIEM | [FILL IN] |
| `lab-target` | Monitored machine | [FILL IN] |

## Why it's set up this way

- **NAT instead of bridged:** the VMs can download updates, but other devices on my Wi-Fi can't connect to them directly by default.
- **Separate VMs:** if I break `lab-target` during a test, the SIEM and its evidence are still there.
- **Snapshots before each test:** I can go back to a clean machine.

## Known weak spots

- My Mac is both the attacker and the admin machine, so Wazuh sees the same source IP for both.
- Everything is on one flat network with nothing separating the target from the SIEM.
