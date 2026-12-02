# Incident Response Lifecycle and SOC Operations

## 1. Security Operations Center (SOC) structure

A **Security Operations Center (SOC)** is the team and centralized facility responsible for monitoring an organization's systems, detecting suspicious activity, investigating alerts, and coordinating incident response.

| Role | Typical responsibilities |
|---|---|
| Tier 1 SOC Analyst (Alert Triage) | Monitors SIEM queues, validates alerts, filters false positives, collects initial context, and escalates confirmed incidents |
| Tier 2 SOC Analyst (Incident Responder) | Performs deeper host/network investigation, leads containment and eradication steps, and coordinates with IT teams |
| Tier 3 SOC Analyst / Threat Hunter | Proactively searches for stealthy threats, analyzes complex malware, and tunes detection rules |
| SOC Manager | Oversees team operations, escalation workflows, reporting, and communication with leadership |

## 2. Alert triage workflow

When a detection rule fires, an analyst works through a consistent triage routine before deciding how to act:

1. **Receive and acknowledge the alert:** Check alert title, severity, timestamp, and affected host or user.
2. **Gather context:** Inspect related authentication, endpoint, DNS, and firewall logs around the event window.
3. **Determine true vs. false positive:** Compare the activity against expected user behavior, scheduled tasks, or authorized admin work.
4. **Prioritize and escalate:** Document findings clearly and escalate confirmed or high-impact threats according to the SOC playbook.

| Disposition | Meaning | Example |
|---|---|---|
| True positive | Alert accurately identified genuine malicious or unauthorized activity | Repeated external brute-force logins followed by unauthorized privilege changes |
| False positive | Alert triggered on legitimate, authorized activity | Vulnerability scanner traffic flagged as a port scan |
| Benign true positive | Alert matched a real technical condition that is policy-compliant or low risk | Employee signing in from a personal device while traveling with approved MFA |

## 3. NIST incident response lifecycle

NIST SP 800-61 organizes incident handling into four connected phases:

1. **Preparation:** Build readiness before an incident happens—maintain asset inventories, deploy logging and EDR agents, write playbooks, and train staff.
2. **Detection and analysis:** Monitor alerts, correlate logs, confirm whether an incident occurred, determine scope, and document evidence.
3. **Containment, eradication, and recovery:** Limit further damage (containment), remove malware or unauthorized access (eradication), and restore systems safely to normal operation (recovery).
4. **Post-incident activity:** Hold a lessons-learned review, update detection rules and playbooks, and complete final incident reports.

## 4. Key point

Consistent triage and clear documentation keep Tier 1 analysts from chasing false alarms while ensuring real incidents reach responders with accurate evidence.

## References

- [NIST SP 800-61 Rev. 2 – Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final)
- [NIST NICE Workforce Framework](https://www.nist.gov/itl/applied-cybersecurity/nice/nice-framework-resource-center)
