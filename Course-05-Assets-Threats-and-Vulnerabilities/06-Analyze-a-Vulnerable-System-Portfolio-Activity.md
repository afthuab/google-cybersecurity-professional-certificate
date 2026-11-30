# Portfolio Activity: Analyze a Vulnerable System for a Small Business

## 1. Purpose

This portfolio activity demonstrates how to conduct a structured vulnerability assessment for a small business system, evaluate the risks associated with each finding, and propose prioritized remediation steps.

This write-up is an original learning example created for the Course 5 portfolio activity (`Analyze a vulnerable system for a small business`). The organization name, system inventory, and findings below are simulated and do not represent a real company or unauthorized test.

## 2. Assessment scope and system overview

**Organization:** Cedar Ridge Goods (fictional small retail business)  
**Target system:** On-premises customer order and inventory database server (`db-prod-01`, `198.51.100.30` — documentation-only address)  
**System description:** A Linux server running an outdated relational database engine and an internal web admin panel used by staff to process customer orders, store contact details, and track supplier invoices.

### Assets identified in scope

| Asset | Sensitivity level | Primary CIA impact if compromised |
|---|---|---|
| Customer PII table (names, emails, shipping addresses) | Confidential | Confidentiality and Integrity |
| Order and payment reference records | Restricted | Confidentiality, Integrity, and Availability |
| Database server (`db-prod-01`) and web admin portal | Confidential | Availability and Integrity |

## 3. Identified vulnerabilities and risk analysis

| ID | Vulnerability | Affected component | Severity | Potential threat / exploit |
|---|---|---|---|---|
| **V-01** | Outdated database server software with unpatched remote code execution and privilege escalation CVEs | Database engine on `db-prod-01` | Critical | An attacker exploits known public CVEs to gain administrative control over the database and exfiltrate customer records. |
| **V-02** | Unencrypted HTTP (`80/TCP`) used for the internal web administration portal | Web admin interface | High | Anyone sniffing traffic on the local network can capture administrator session cookies and credentials in plaintext. |
| **V-03** | Shared administrator account without Multi-Factor Authentication (MFA) | Admin login portal & SSH | High | Credential stuffing or password guessing gives an attacker direct privileged access with no audit trail of individual users. |
| **V-04** | Database port (`3306/TCP`) and SSH (`22/TCP`) exposed to the entire internal office subnet without firewall restrictions | Host firewall / network ACL | Medium | A compromised employee workstation or guest device can directly probe and brute-force the database and SSH services. |
| **V-05** | Application queries concatenate raw user input into SQL statements without parameterization | Order lookup form | High | An attacker submits crafted SQL input (SQL injection) to bypass authentication or dump entire database tables. |

## 4. Prioritized remediation plan

### Priority 1: Immediate actions (0–7 days)

1. **Patch the database engine (Addresses V-01):** Back up the database, test the vendor security update in a staging environment, and upgrade `db-prod-01` to a supported, patched version.
2. **Enforce HTTPS with TLS (Addresses V-02):** Install a valid TLS certificate on the web administration portal and redirect all `80/TCP` HTTP traffic to `443/TCP` HTTPS.
3. **Eliminate shared admin logins and enable MFA (Addresses V-03):** Create individual named accounts for each administrator, disable shared credentials, and require MFA for both web portal and remote administrative access.

### Priority 2: Short-term hardening (7–30 days)

4. **Restrict network access via firewall rules (Addresses V-04):** Configure the host firewall (`ufw`/`iptables`) and network ACLs so `3306/TCP` only accepts connections from the authorized application server IP, and `22/TCP` is restricted to a dedicated administrative jump host using SSH keys.
5. **Implement parameterized queries and input validation (Addresses V-05):** Update the order lookup application code to use prepared statements (parameterized queries) and validate expected input formats.

### Priority 3: Ongoing monitoring and verification

6. **Enable centralized logging and recurring vulnerability scans:** Forward authentication, database, and firewall logs to a SIEM platform, and schedule monthly authenticated vulnerability scans to verify that patches remain current.

## 5. Key learning

A useful vulnerability assessment connects technical findings (such as unpatched software, plaintext HTTP, and missing MFA) directly to business impact and gives system owners a realistic, prioritized remediation order.

## References

- [NIST SP 800-30 Rev. 1 – Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [OWASP Top 10 – Injection and Cryptographic Failures](https://owasp.org/www-project-top-ten/)
- [MITRE CVE Database](https://www.cve.org/)
