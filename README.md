# SOC Homelab

I attack my own machines, find the attack in a SIEM, and write detections for what I see. This lab runs on my MacBook with **Wazuh 5.0**, and every result here comes from tests I ran myself.

```mermaid
flowchart LR
    subgraph mac["MacBook Pro (Apple Silicon)"]
        T["Mac Terminal<br/>attacker and analyst"]
        subgraph nat["VMware Fusion NAT network"]
            L["lab-target<br/>Ubuntu Server 24.04<br/>Wazuh agent"]
            W["wazuh-server<br/>Ubuntu Server 24.04<br/>Wazuh 5.0"]
        end
    end
    T -->|"SSH brute force test"| L
    L -->|"login logs"| W
    W -->|"dashboard and alerts"| T
```

## Overview

| | |
|---|---|
| **Goal** | Practice the full SOC loop: attack, detect, investigate, report |
| **SIEM** | Wazuh 5.0 (manager, indexer, and dashboard on one server) |
| **Monitored machine** | Ubuntu Server 24.04 with the Wazuh agent |
| **Detections so far** | 1, mapped to MITRE ATT&CK and tested live |

## Detections

| # | Detection | MITRE ATT&CK | Triggers on | Tested |
|---|---|---|---|---|
| 1 | [SSH brute force](detections/01-ssh-brute-force/README.md) | T1110.001 | 8 or more failed login findings from one IP in 5 minutes | [FILL IN: date] |

**The most useful part so far:** my first test showed up in Wazuh, but I had typed the wrong passwords at the VM's own login screen instead of over SSH. That made me look at what the detection really depends on. It groups failures by source IP, so it isn't built to catch someone sitting at the machine. The full story is in the [detection write-up](detections/01-ssh-brute-force/README.md#what-went-wrong-first).

## Lab setup

| VM | Role | OS | Resources |
|---|---|---|---|
| `wazuh-server` | SIEM | Ubuntu Server 24.04 (ARM64) | 4 cores, 8 GB RAM, 60 GB disk |
| `lab-target` | Machine I attack and monitor | Ubuntu Server 24.04 (ARM64) | 2 cores, 2 GB RAM, 20 GB disk |

Network details, ports, and what I'm planning to add are in [architecture](architecture/README.md).

## Limitations

- There's only one monitored machine, and it runs Linux. Most companies also have a lot of Windows.
- My Mac is both the attacker and the computer I manage the lab from, so both show up as the same source IP.
- The thresholds are set for a quiet lab. A busy network would need more tuning.
- I ran the attacks myself, so I already knew what to look for.

## What's next

- [ ] Full attack chain: break in, use admin access, create a backdoor account, then investigate it using only Wazuh
- [ ] Write that up as a SOC incident report
- [ ] Detect failed logins followed by a successful one
- [ ] Add a separate attacker VM
- [ ] Add Windows and Active Directory

## Repo layout

```text
soc-homelab/
├── README.md
├── architecture/
│   └── README.md
└── detections/
    └── 01-ssh-brute-force/
        ├── README.md
        ├── query.json
        ├── trigger.json
        └── screenshots/
```

## Safety

I own every machine in this lab, and I only test against my own VMs. Passwords, tokens, and keys are kept out of this repo.

## Credits

- The brute force detection is based on [Wazuh's proof of concept guide](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html).
- The repo layout was inspired by [saifmhannad/home-soc-monitoring-lab](https://github.com/saifmhannad/home-soc-monitoring-lab).
