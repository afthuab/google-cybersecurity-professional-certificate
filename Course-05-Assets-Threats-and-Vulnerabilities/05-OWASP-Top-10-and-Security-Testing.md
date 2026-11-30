# OWASP Top 10 and Security Testing

## 1. OWASP Top 10 web application risks

The **Open Worldwide Application Security Project (OWASP)** publishes the **OWASP Top 10**, a widely referenced list of critical security risks affecting web applications.

| Category | What it means | Basic mitigation |
|---|---|---|
| Broken Access Control | Users can act outside their intended permissions (such as viewing another user's records by changing a URL ID) | Enforce server-side authorization checks and deny access by default |
| Cryptographic Failures | Sensitive data is transmitted in plaintext or encrypted with weak/outdated algorithms | Use TLS for data in transit and strong encryption (AES-256) for sensitive data at rest |
| Injection | Untrusted user input is interpreted as code or database commands (such as SQL injection) | Use parameterized queries (prepared statements) and strict input validation |
| Insecure Design | Missing or flawed security controls at the architecture and design stage | Apply threat modeling and secure design patterns early in development |
| Security Misconfiguration | Default credentials, unnecessary open ports/features, or overly detailed error messages | Harden configurations, disable unused features, and standardize baselines |
| Vulnerable and Outdated Components | Using unsupported frameworks, operating systems, or third-party libraries with known CVEs | Maintain a component inventory and apply timely security updates |
| Identification and Authentication Failures | Weak password rules, exposed session IDs, or missing brute-force protection | Enforce MFA, strong password policies, and secure session management |
| Software and Data Integrity Failures | Trusting unverified software updates, plugins, or CI/CD pipelines | Verify digital signatures and integrity hashes before deploying updates |
| Security Logging and Monitoring Failures | Missing logs or unmonitored alerts that delay detection of an intrusion | Log authentication and access-control events and forward them to a SIEM |
| Server-Side Request Forgery (SSRF) | A web application fetches a remote URL supplied by a user without validating the destination | Validate and allowlist destination domains/IPs and block internal metadata endpoints |

## 2. Vulnerability assessments and scanning

A **vulnerability assessment** is a systematic review of systems and configurations to identify and prioritize security weaknesses. Analysts often use automated **vulnerability scanners** (such as Nessus, OpenVAS, or Qualys) to compare installed software versions and settings against known CVE databases.

| Scan type | How it runs | Strengths and limitations |
|---|---|---|
| Unauthenticated (external) scan | Probes the target from the outside without login credentials | Shows what an external attacker sees, but misses missing local OS patches |
| Authenticated (credentialed) scan | Logs into the host using a dedicated read-only service account | Inspects installed packages, registry settings, and local configurations accurately |

## 3. Penetration testing

A **penetration test** is an authorized, simulated cyberattack performed to evaluate how effectively security controls withstand real exploitation attempts.

### Testing perspectives
- **Closed-box (black-box):** Tester receives no internal architecture details beforehand, simulating an external attacker.
- **Open-box (white-box):** Tester receives full network diagrams, source code, and credentials for thorough internal coverage.
- **Gray-box:** Tester receives partial knowledge (such as a standard user account) to simulate an insider or compromised credential scenario.

### Security testing teams
- **Red Team:** Simulates adversaries to test detection and response capabilities.
- **Blue Team:** Defends the environment, monitors alerts, hardens systems, and responds to incidents.
- **Purple Team:** Facilitates collaboration between offensive (Red) and defensive (Blue) teams to improve detection rules and controls.

## 4. Key point

Vulnerability scans identify known weaknesses broadly across assets, while authorized penetration tests validate whether those flaws can actually be chained together and exploited.

## References

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [NIST SP 800-115 – Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final)
