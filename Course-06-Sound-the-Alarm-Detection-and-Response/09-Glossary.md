# Course 6 – Detection and Response Glossary

| Term | Meaning |
|---|---|
| Alert triage | Reviewing and prioritizing security alerts to separate true threats from false positives |
| Anomaly-based detection | Detecting suspicious activity by identifying deviations from an established normal baseline |
| Chain of custody | Formal documentation tracking the collection, transfer, and storage of digital evidence |
| Containment | Actions taken to limit the spread and impact of an active security incident |
| Detection rule | Logic defined in an IDS or SIEM to identify specific suspicious events or patterns |
| EDR | Endpoint Detection and Response; tools that monitor endpoint activity and support remote isolation |
| Eradication | Removing malware, unauthorized accounts, and persistence mechanisms from affected systems |
| False positive | An alert triggered by benign, authorized activity rather than an actual threat |
| HIDS / HIPS | Host-based Intrusion Detection / Prevention System monitoring activity on an individual endpoint |
| Incident Handler's Journal | A chronological record of observations, evidence, and actions documented during an investigation |
| Indicator of Attack (IoA) | Evidence of the tactics and behaviors an attacker uses while an intrusion is in progress |
| Indicator of Compromise (IoC) | Observable forensic artifacts (hashes, IPs, domains) indicating a system may have been breached |
| Log normalization | Converting logs from diverse sources into a consistent field structure for unified SIEM analysis |
| NetFlow | A network protocol for collecting IP traffic metadata such as source/destination IPs, ports, and byte counts |
| NIDS / NIPS | Network-based Intrusion Detection / Prevention System monitoring traffic across network segments |
| Packet capture (PCAP) | Recording full network packets traversing an interface for detailed protocol analysis |
| Playbook | A documented step-by-step response checklist for handling a specific type of security alert |
| Port mirroring (SPAN) | Configuring a switch to send a copy of network packets from one port to a monitoring sensor |
| Recovery | Restoring affected systems and services safely back into normal production operation |
| SIEM | Security Information and Event Management; platform for centralized log collection, correlation, and alerting |
| Signature-based detection | Identifying known threats by matching traffic or files against predefined patterns or rules |
| SPL | Search Processing Language; the query language used to search and analyze data in Splunk |
| Suricata | An open-source network intrusion detection, prevention, and security monitoring engine |
| True positive | An alert that accurately detects genuine malicious or unauthorized activity |
| UDM | Unified Data Model; the standardized schema used by Google Security Operations (Chronicle) |
| YARA-L | A detection rule language used in Google Security Operations (Chronicle) to search and correlate UDM logs |
