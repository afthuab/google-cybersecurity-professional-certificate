# Data Protection and Incident Communication

## 1. Security mindset and data protection

Day-to-day SOC work involves handling records that contain personal details, internal IP addresses, credentials, or active breach notes. Protecting that information during an investigation matters just as much as stopping the attack itself.

Data and asset classification helps analysts decide how carefully a piece of information should be stored and shared:

| Classification | What it covers | Handling rule |
|---|---|---|
| Public | Press releases, public website pages | Can be shared openly |
| Internal | Policies, team schedules, non-sensitive diagrams | Keep inside the organization |
| Confidential | Customer contact data, incident tickets, contracts | Share only on a need-to-know basis |
| Restricted | Passwords, encryption keys, payment or health records | Encrypt and restrict tightly; never paste into public tools |

## 2. Business continuity and disaster recovery

When an incident disrupts systems, teams rely on two related plans:

- **Business continuity (BC):** Keeps critical business operations running during a disruption (for example, switching to backup workflows or alternate sites).
- **Disaster recovery (DR):** Restores IT systems, servers, and data to normal operation after an outage or breach (for example, restoring verified backups).

## 3. Sharing incident details safely

- Remove or mask raw passwords, tokens, and unnecessary personal data from broad updates.
- Send sensitive evidence through approved encrypted channels rather than casual chat apps.
- Stick to verified facts and timestamps instead of guessing the root cause early.

## 4. Key point

Good incident response protects sensitive data both from attackers and from accidental exposure during internal reporting.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [CISA Cybersecurity](https://www.cisa.gov/cybersecurity)
