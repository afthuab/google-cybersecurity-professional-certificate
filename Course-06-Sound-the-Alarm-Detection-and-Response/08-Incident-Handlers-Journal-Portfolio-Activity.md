# Portfolio Activity: Document an Incident in an Incident Handler's Journal

## 1. Purpose

This portfolio activity demonstrates how a SOC analyst records the timeline, technical indicators, investigation steps, containment actions, and post-incident recommendations for a security alert inside an **Incident Handler's Journal**.

This write-up is an independently documented learning example created for the official Course 6 portfolio activity (`Document an incident in an incident handler's journal`). All hostnames, user accounts, file hashes, and IP addresses below are fictional/documentation-only values and do not represent a real organization or investigation.

---

## 2. Incident Handler's Journal Entry

| Field | Entry |
|---|---|
| **Incident ID** | `INC-2026-1104` |
| **Date & Time (UTC)** | `2026-11-19 14:22 UTC` |
| **Analyst** | Tier 1 SOC Analyst (Portfolio Simulation) |
| **Alert Source / Tools Used** | SIEM (Splunk), EDR Console, Network IDS (Suricata), VirusTotal Hash Lookup |
| **Affected Host & User** | `WKS-FIN-014` (`198.51.100.42`, documentation-only IP) / User: `j.martinez` (Finance) |
| **Incident Category** | Malicious File Download & Unauthorized Script Execution |
| **Severity / Status** | High — Contained and Remediated (Simulated) |

---

## 3. Chronological Event Summary & Investigation Notes

### 14:22 UTC — Initial Alert Detection
- **Trigger:** SIEM correlation alert fired after Suricata IDS flagged an outbound HTTP executable download (`ET POLICY PE EXE or DLL Windows file download HTTP`) followed within 30 seconds by an EDR alert for `WINWORD.EXE` spawning `powershell.exe` on `WKS-FIN-014`.
- **Initial Triage:** Confirmed `WKS-FIN-014` belongs to `j.martinez` in the Finance department. No authorized software deployment was scheduled for this workstation.

### 14:29 UTC — Log and Process Correlation
- **Proxy & DNS Logs:** Reviewed web proxy logs in Splunk for `198.51.100.42`. At `14:20:41 UTC`, the host queried `invoice-portal-update.example` and downloaded `Invoice_Adjustments_2026.exe` from `203.0.113.77` (`80/TCP`).
- **EDR Process Tree:** Confirmed the user opened a macro-enabled document (`Remittance_Notice.docm`) from email attachments, which executed an obfuscated PowerShell command (`powershell.exe -nop -w hidden -enc ...`) to download and launch `Invoice_Adjustments_2026.exe` from `C:\Users\j.martinez\AppData\Local\Temp\`.
- **Hash Reputation Check:** Computed SHA-256 hash of `Invoice_Adjustments_2026.exe` (`e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` — placeholder/empty-file SHA-256 used for safe documentation). Threat intelligence lookup identified the payload family as a known info-stealer/loader trojan.
- **Outbound C2 Attempt:** Firewall logs showed two blocked outbound connection attempts from `198.51.100.42` to `203.0.113.91` on `8443/TCP`.

### 14:38 UTC — Containment
- Escalated to Tier 2 Incident Response and received approval to execute containment steps:
  1. Isolated `WKS-FIN-014` from the corporate network via the EDR console to prevent lateral movement.
  2. Blocked destination IPs `203.0.113.77` and `203.0.113.91` and domain `invoice-portal-update.example` at the perimeter firewall and DNS sinkhole.
  3. Temporarily disabled account `j.martinez` and revoked active SSO/VPN sessions.
  4. Queried SIEM proxy and email logs across all endpoints to confirm no other users downloaded the file or connected to the C2 indicators.

### 15:15 UTC — Eradication and Recovery
- **Eradication:** Removed the malicious binary and `.docm` attachment, deleted a newly created persistence registry entry under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, and ran a full EDR scan.
- **Credential Reset:** Reset password and re-enrolled MFA tokens for `j.martinez`.
- **Recovery:** Re-imaged `WKS-FIN-014` from the hardened corporate baseline image, restored user work files from verified clean cloud backups, and lifted network isolation while keeping the host under enhanced monitoring.

---

## 4. Lessons Learned & Recommendations

1. **Block macro execution from internet-sourced Office files:** Enforce Group Policy rules blocking VBA macros in documents downloaded from external email attachments.
2. **Tighten email attachment filtering:** Quarantine `.docm` and executable attachments from unverified external senders at the email gateway.
3. **Enhance SIEM correlation:** Maintain a high-priority detection rule alerting whenever an Office process (`WINWORD.EXE`, `EXCEL.EXE`) spawns a command interpreter (`cmd.exe`, `powershell.exe`).
4. **Targeted user awareness:** Conduct follow-up phishing refresher training with the Finance team using anonymized indicators from this incident.

## 5. Key learning

Keeping a structured Incident Handler's Journal with exact UTC timestamps, verified indicators, and clear separation between detection, containment, and recovery makes incident handoffs faster and supports post-incident hardening.

## References

- [NIST SP 800-61 Rev. 2 – Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final)
- [MITRE ATT&CK – User Execution: Malicious File (T1204.002)](https://attack.mitre.org/techniques/T1204/002/)
