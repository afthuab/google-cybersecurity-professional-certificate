# Course 06 – Sound the Alarm: Detection and Response

## Course overview

This course focuses on real-time security monitoring, alert triage, network packet inspection, intrusion detection rules, endpoint investigation, SIEM querying, and incident documentation. It connects the foundational networking, Linux, SQL, and risk concepts from earlier courses to day-to-day Tier 1 SOC workflows.

## What I learned

- Explain SOC analyst tiers, alert triage dispositions (true positive vs. false positive), and the NIST incident response lifecycle.
- Distinguish Indicators of Compromise (IoCs) from Indicators of Attack (IoAs) and maintain chain-of-custody records.
- Analyze network traffic captures and flow logs using Wireshark and `tcpdump` filters.
- Read and write Suricata IDS rules using actions, headers, and rule options (`msg`, `content`, `flow`, `sid`, `rev`).
- Investigate endpoint process trees, suspicious PowerShell commands, and file hashes safely.
- Query and correlate security logs in SIEM platforms using Splunk SPL and Google Security Operations (Chronicle) UDM / YARA-L.
- Document a complete incident timeline, containment plan, and lessons learned in an Incident Handler's Journal.

## Course modules

1. **Detect and respond to incidents** – SOC roles, alert triage, NIST incident response lifecycle, IoCs/IoAs, playbooks, and containment.
2. **Network monitoring and analysis** – Packet captures, NetFlow, port mirroring, Wireshark/tcpdump analysis, and network anomalies.
3. **Investigate and respond to security alerts** – IDS/IPS concepts, signature vs. anomaly detection, Suricata rules, and endpoint/malware triage.
4. **Use SIEM tools to protect organizations** – SIEM log ingestion and normalization, Splunk SPL queries, Google Security Operations (Chronicle) UDM and YARA-L, and incident documentation.

## Notes and activities

| File | Topic |
|---|---|
| [01 - Incident Response Lifecycle and SOC Operations](01-Incident-Response-Lifecycle-and-SOC-Operations.md) | SOC analyst tiers, alert triage dispositions, and NIST IR phases |
| [02 - Indicators, Documentation, and Containment](02-Indicators-Documentation-and-Containment.md) | IoCs vs. IoAs, playbooks, chain of custody, and containment actions |
| [03 - Network Monitoring and Packet Analysis](03-Network-Monitoring-and-Packet-Analysis.md) | PCAP, NetFlow, SPAN, Wireshark filters, and traffic anomalies |
| [04 - IDS, IPS, and Suricata Signatures](04-IDS-IPS-and-Suricata-Signatures.md) | NIDS/NIPS vs. HIDS/HIPS, detection methods, and Suricata rule syntax |
| [05 - Endpoint Detection and Malware Triage](05-Endpoint-Detection-and-Malware-Triage.md) | EDR process trees, suspicious command lines, and safe hash triage |
| [06 - SIEM Architecture and Log Sources](06-SIEM-Architecture-and-Log-Sources.md) | SIEM collection, normalization, correlation, and Windows/Linux/cloud logs |
| [07 - SIEM Querying with Splunk and Chronicle](07-SIEM-Querying-with-Splunk-and-Chronicle.md) | Splunk SPL queries and Google Security Operations UDM / YARA-L rules |
| [08 - Incident Handler's Journal Portfolio Activity](08-Incident-Handlers-Journal-Portfolio-Activity.md) | Official Module 4 portfolio activity: documenting a simulated security incident |
| [09 - Glossary](09-Glossary.md) | Key detection, SIEM, and incident response terms |

## Portfolio activity

The official portfolio activity for this course is **Document an incident in an incident handler's journal** (Module 4), which records the detection timeline, log/process correlation, containment, eradication, recovery, and recommendations for a simulated malicious download and script execution alert.

## Certificate

**Sound the Alarm: Detection and Response**  
Provider: Google Career Certificates  
[View Course 6 Certificate](https://coursera.org/share/9c7babe6e20ce63da0b7d3c5d63572b1)
