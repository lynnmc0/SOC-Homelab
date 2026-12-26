# Detection 1: SSH brute force

| | |
|---|---|
| **What it catches** | Repeated failed logins from one IP against one machine |
| **Trigger** | 8 or more failed login findings within 5 minutes |
| **Data source** | SSH login logs from `lab-target`, collected by the Wazuh agent |
| **Severity** | 2 (High), which is what Wazuh's example uses |
| **MITRE ATT&CK** | T1110.001, Brute Force: Password Guessing |
| **Status** | Tested live on [FILL IN: date] |

## Why it matters

SSH gives someone full command line access to a server, so guessing one password can be enough to get in. A single failed login is usually a typo. A bunch of them from the same IP in a few minutes usually isn't.

Wazuh 5.0 records each failed login as its own low severity finding. It doesn't add them up for you, so I set up a monitor that does.

## How it works

Every minute, the monitor:

1. Looks at failed logins from the last 5 minutes
2. Groups them by machine and source IP
3. Raises one alert if any group reaches 8

The files are [query.json](query.json) (steps 1 and 2) and [trigger.json](trigger.json) (step 3).

## How I tested it

| Test | What I did | Expected | Result |
|---|---|---|---|
| Attack | [FILL IN: number] wrong SSH passwords from my Mac, using the username `[FILL IN]` | Alert | Alert fired |
| Normal typo | 2 wrong SSH passwords | No alert | [FILL IN: result, or delete this row if you didn't run it] |

**Failed logins in Wazuh**

![Failed login findings](screenshots/01-findings.png)

[FILL IN: one sentence on what this shows, like the username and source IP]

**The alert**

![Brute force alert](screenshots/02-alert.png)

[FILL IN: one sentence, like how long it took to fire]

## Investigation

| Question | Answer |
|---|---|
| What happened? | [FILL IN: number] failed SSH logins in [FILL IN: how long] |
| When? | [FILL IN: start and end time, with time zone] |
| Which machine? | `lab-target` |
| Which account? | `[FILL IN]` |
| From where? | `[FILL IN: source IP]`, my Mac |
| Did they get in? | [FILL IN: yes or no, and how you checked] |
| Verdict | True positive. The detection worked, and the activity was my own test |

## What went wrong first

For my first test, I typed the wrong passwords at the VM's own login screen. Those failures showed up in Wazuh, but when I tried over SSH, nothing did.

[FILL IN: what the problem turned out to be and how you fixed it]

It also showed me a gap. This detection groups failures by source IP, and a login at the machine itself doesn't come from one. [CHECK: open one of those first findings and confirm `source.ip` is empty, then delete this note]

## What it misses

- **Slow attacks.** One guess every few minutes never reaches 8.
- **Attacks from many IPs.** Each IP is counted separately.
- **Local logins,** for the reason above.
- **Whether the attacker got in.** It only counts failures. That's the next detection I want to build.

It can also be too sensitive. Wazuh can log more than one finding per wrong password, so 8 findings doesn't mean 8 guesses. A few typos in a row could set it off.

## What I'd do if this were real

1. Look for a successful login from the same IP. That decides how serious this is.
2. Find out who or what the source IP is.
3. Block the IP if it isn't expected.
4. If they got in, disable the account, reset the password, and check what they did.
5. Longer term, turn off SSH passwords and use keys.

## Source

Based on [Wazuh's guide to detecting a brute force attack](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html).
