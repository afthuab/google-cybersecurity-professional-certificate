# Identity and Access Management (IAM)

## 1. What is IAM?

**Identity and Access Management (IAM)** is the set of policies, processes, and technical controls that ensure the right people and services have the right level of access to resources—and nothing more.

## 2. The AAA framework

Access control systems rely on three core functions:

| Component | Question answered | Example |
|---|---|---|
| **Authentication** | Who are you? | Verifying a username, password, and MFA code at sign-in |
| **Authorization** | What are you allowed to do? | Checking whether an authenticated user can read or edit a database table |
| **Accounting** | What did you do and when? | Recording login timestamps, accessed files, and admin actions in audit logs |

## 3. Authentication factors and MFA

**Multi-Factor Authentication (MFA)** requires a user to present two or more independent types of verification before granting access:

1. **Knowledge factor (something you know):** Password, PIN, or security passphrase.
2. **Ownership factor (something you have):** Hardware security key (FIDO2/U2F), authenticator app TOTP code, or smart card.
3. **Inherence factor (something you are):** Fingerprint, facial recognition, or voice pattern.

Using two passwords is not MFA because both belong to the same knowledge category.

## 4. Single Sign-On (SSO) and federation

**Single Sign-On (SSO)** allows a user to authenticate once with a trusted identity provider (IdP) and access multiple connected applications without re-entering credentials for each one.

- **Security benefit:** Reduces password fatigue and password reuse across business apps, and lets security teams revoke access centrally when someone leaves the company.
- **Common standards:** SAML (Security Assertion Markup Language), OAuth 2.0, and OpenID Connect (OIDC).

## 5. Access control models and least privilege

| Concept / Model | How access is decided | Example |
|---|---|---|
| Principle of least privilege | Users and services get only the minimum permissions needed for their job | A Tier 1 SOC analyst has read access to SIEM logs without admin rights to delete indexes |
| Role-Based Access Control (RBAC) | Permissions are assigned to roles (such as `SOC_Analyst` or `DB_Admin`), and users are placed into roles | Adding a new hire to the `Finance_Readers` group |
| Separation of duties | Critical tasks are split across multiple people so no single person can abuse the full process | One engineer writes firewall changes and another approves them |
| Privilege audits | Periodic reviews of user accounts, group memberships, and admin permissions | Removing stale accounts and revoking temporary elevated privileges |

## 6. Privacy vs. security

Although closely related, privacy and security serve distinct goals:

- **Security** focuses on protecting systems and information from unauthorized access, alteration, or disruption.
- **Privacy** focuses on giving individuals control over how their personal information is collected, used, stored, and shared.

## 7. Key point

Strong authentication (MFA and SSO) combined with least privilege and regular privilege audits limits the damage an attacker can do even if a single password is compromised.

## References

- [NIST SP 800-63 – Digital Identity Guidelines](https://pages.nist.gov/800-63-3/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
