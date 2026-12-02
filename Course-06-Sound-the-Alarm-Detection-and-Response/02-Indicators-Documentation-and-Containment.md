# Indicators, Documentation, and Containment

## 1. IoCs vs. IoAs

Analysts rely on technical clues to spot suspicious activity and trace how far an intrusion has spread.

| Concept | What it focuses on | Examples |
|---|---|---|
| **Indicator of Compromise (IoC)** | Observable artifacts left behind after or during an intrusion | Malicious file SHA-256 hashes, known C2 IP addresses, suspicious domain names, unauthorized registry keys |
| **Indicator of Attack (IoA)** | Behavioral patterns and intent while an attack is underway | Encoded PowerShell spawning from Word, rapid lateral SMB connections, credential dumping behavior |

IoCs are useful for blocking known bad artifacts quickly, while IoAs help catch new or modified attacks even when file hashes change.

## 2. Incident response documentation

Accurate records keep investigations organized and preserve accountability during handoffs or legal reviews.

- **Playbook:** Step-by-step checklist tailored to a specific alert type (such as phishing, malware infection, or suspicious login).
- **Standard Operating Procedure (SOP):** Standardized instructions for routine operational tasks (such as onboarding log sources or escalating tickets).
- **Incident Handler's Journal:** A chronological log kept by the analyst recording timestamps, systems checked, queries run, findings, and actions taken.
- **Chain of custody:** Documentation tracking who collected, accessed, transferred, and stored digital evidence so its integrity cannot be challenged.

## 3. Containment, eradication, and recovery actions

| Phase | Common operational actions (performed with authorization) |
|---|---|
| **Containment** | Isolate an infected workstation from the network via EDR, block malicious IPs/domains at the firewall or DNS sinkhole, disable compromised user accounts, revoke active sessions |
| **Eradication** | Remove malicious binaries, delete unauthorized scheduled tasks or persistence keys, reset compromised credentials, patch the exploited vulnerability |
| **Recovery** | Rebuild systems from trusted images or restore verified backups, re-enable network access gradually, monitor closely for any recurrence |

## 4. Key point

Containment stops an incident from spreading, but jumping straight to wiping a host before collecting logs and documenting chain of custody can destroy the evidence needed to understand the root cause.

## References

- [NIST SP 800-61 Rev. 2 – Handling an Incident](https://csrc.nist.gov/pubs/sp/800/61/r2/final)
- [CISA – Cybersecurity Incident & Vulnerability Response Playbooks](https://www.cisa.gov/sites/default/files/publications/Federal_Government_Cybersecurity_Incident_and_Vulnerability_Response_Playbooks_508C.pdf)
