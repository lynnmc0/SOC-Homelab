# Detection 1: SSH brute force

| | |
|---|---|
| **What it catches** | Repeated failed logins from one IP against one machine |
| **Trigger** | 8 or more failed login findings within 5 minutes |
| **Data source** | SSH login logs from `lab-target`, collected by the Wazuh agent |
| **Severity** | 2 (High), which is what Wazuh's example uses |
| **MITRE ATT&CK** | T1110.001, Brute Force: Password Guessing |
| **Status** | Tested live on Dec 26th, 2026 |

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
| Attack | 12 wrong SSH passwords from my Mac, using the username `malaya` | Alert | Alert fired |

**Failed logins in Wazuh**

![Failed login findings](screenshots/01-findings.png)

Twelve failed login findings on `lab-target` in about a minute, plus three "SSH connection closed" findings. Each one is only rated low, so none of them stands out by itself.

**The alert**

![Brute force alert](screenshots/02-alert.png)

The monitor turned those low findings into one severity 2 alert at 6:53 PM, within about a minute of the first failure shown above.

## Investigation

| Question | Answer |
|---|---|
| What happened? | 12 failed SSH logins in 2 minutes |
| When? | December 26, 2026, about 6:52 to 6:53 PM ET |
| Which machine? | `lab-target` |
| Which account? | `malaya` |
| From where? | `172.16.142.1`, my Mac |
| Did they get in? | No. I checked the SSH logs and there was no report of a successful login after the failures |
| Verdict | True positive. The detection worked, and the activity was my own test |

## What went wrong first

After my first alert closed, it disappeared. I checked the settings and
found that alert history was turned off, so closed alerts weren't being
saved. I turned it on, ran the attack again, and confirmed the closed
alert was kept.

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
