# Stakeholder Communication and Dashboards

## 1. Tailoring updates to the audience

Different teams care about different details during an incident. Sending a raw log dump to an executive wastes time, while sending a vague summary to a network engineer slows down blocking an IP.

| Stakeholder | What they need to know |
|---|---|
| SOC Tier 2 / Incident responders | Exact timestamps, IPs, hashes, affected hostnames, queries already run |
| IT / Network administrators | Which ports, IPs, accounts, or servers need changes or isolation |
| Leadership / Executives | Business impact, affected services, current status, estimated recovery window |
| Legal / Privacy teams | Whether regulated personal data was accessed, and exact timeline records |

## 2. Keeping communication clear

- Lead with the main takeaway (status and impact) before background details.
- Separate confirmed facts from items still being checked.
- Keep sentences short and skip unnecessary acronyms when writing for non-technical readers.

### Simulated stakeholder update example

> **Status update — Phishing incident (simulated)**  
> Two employee accounts received a spoofed login email at 09:10 UTC. One user reported the message; the second clicked the link but did not enter credentials according to proxy and sign-in logs. We blocked the sender domain at the email gateway and reset the second user's session as a precaution. No unauthorized account access has been seen so far. Next update at 13:00 UTC.

## 3. Visual dashboards

Dashboards help busy teams spot trends quickly instead of reading long spreadsheets. Good security dashboards usually:

- Focus on a few useful metrics (open high-severity alerts, mean time to triage, unpatched critical hosts, top blocked sources).
- Label axes, time ranges, and units clearly.
- Avoid overcrowding one screen with too many charts or misleading color scales.

## 4. Key point

Good security communication matches the level of detail to the reader so they can make a decision quickly.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
