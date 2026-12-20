# Escalating Security Incidents

## 1. Event vs. incident

Not every alert needs to wake up a senior responder. Understanding the difference keeps escalation noise low:

- **Event:** Any observable occurrence in a system or network (a failed login, a firewall drop, a software update).
- **Incident:** An event (or series of events) that violates security policy or puts confidentiality, integrity, or availability at risk.

## 2. When to escalate

Tier 1 analysts usually investigate first, then escalate when the issue goes beyond their scope or access level. Common triggers include:

| Escalation trigger | Example |
|---|---|
| High or critical severity | Confirmed malware execution, ransomware behavior, or active data exfiltration |
| Sensitive assets involved | Alerts affecting domain controllers, production databases, or executive accounts |
| Multi-host spread | The same suspicious IP, hash, or phishing link showing up on several endpoints |
| Unclear or complex evidence | Activity that does not match routine baselines and needs deeper forensic tools |
| Policy or legal impact | Potential exposure of customer personal data requiring privacy or legal review |

## 3. Roles and timing during escalation

- **Tier 1 analyst:** Collects initial logs, validates the alert, documents facts in the ticket, and escalates promptly.
- **Tier 2 / Incident lead:** Confirms scope, coordinates containment, and decides whether to involve IT, management, or legal.
- **Timing:** Escalate early for active or high-impact threats—even if some details are still unknown—so containment is not delayed. Update the ticket as new evidence comes in.

## 4. Short example (simulated)

An alert flags three failed logins followed by a successful login on a standard office account during work hours. Before escalating, the analyst checks the IP, time, and user context. If the IP matches the company VPN and MFA passed, it can likely be closed as benign. If the login came from an unfamiliar external IP followed by mailbox rule changes, the analyst should escalate right away with the timestamps, account name, and source IP attached.

## 5. Key point

Escalate with facts, not guesses: include who, what, when, affected hosts, evidence checked, and why it needs higher-level attention.

## References

- [CISA Incident Response Resources](https://www.cisa.gov/cybersecurity)
