# SIEM Architecture and Log Sources

## 1. How a SIEM works

A **Security Information and Event Management (SIEM)** platform centralizes security logs from across an organization so analysts can search events, correlate activity across systems, and investigate alerts from one console.

| Pipeline stage | What happens | Why it matters |
|---|---|---|
| **1. Collection (Ingestion)** | Agents, forwarders, or APIs collect raw logs from endpoints, servers, firewalls, and cloud services | Brings scattered telemetry into a single repository |
| **2. Parsing and normalization** | Raw logs are broken into structured fields (such as `src_ip`, `dest_ip`, `user`, `action`) using a common schema | Allows one query to search across different vendor log formats |
| **3. Indexing and storage** | Normalized events are indexed for fast search and retained according to compliance policies | Enables rapid historical queries during incident investigations |
| **4. Correlation and alerting** | Detection rules evaluate incoming events for suspicious patterns and trigger alerts on dashboards | Automatically flags multi-step threats such as brute-force logins followed by privilege changes |

## 2. High-value SIEM log sources

| Log source | Key events recorded |
|---|---|
| Windows Security Event Logs | Logon successes/failures (`4624`, `4625`), privilege assignment (`4672`), process creation (`4688`), user account changes (`4720`) |
| Linux system and auth logs | SSH logins and `sudo` usage (`/var/log/auth.log` or `/var/log/secure`), system service events (`/var/log/syslog`) |
| Firewall and VPN logs | Allowed/blocked connections, source/destination IPs and ports, remote VPN authentication |
| DNS and web proxy logs | Domain resolutions, HTTP requests, user agents, blocked categories, download sizes |
| Cloud audit logs | IAM policy updates, API calls, storage bucket permission changes (such as AWS CloudTrail or GCP Audit Logs) |

## 3. Common SIEM platforms

- **Splunk:** Enterprise log analytics and SIEM platform using the Search Processing Language (**SPL**) for searching, transforming, and visualizing machine data.
- **Google Security Operations (Chronicle):** Cloud-native security analytics platform that normalizes telemetry into a **Unified Data Model (UDM)** and uses **YARA-L** for detection rules.
- **Microsoft Sentinel:** Cloud-native SIEM and SOAR platform integrated with Azure and Microsoft 365 using Kusto Query Language (**KQL**).

## 4. Key point

A SIEM is only as reliable as its log ingestion and normalization—missing time synchronization (NTP) or unparsed custom logs can hide critical steps in an attack timeline.

## References

- [NIST SP 800-92 – Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)
- [Splunk Documentation – About the SIEM Process](https://docs.splunk.com/)
