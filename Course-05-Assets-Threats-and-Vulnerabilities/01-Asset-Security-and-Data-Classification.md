# Asset Security and Data Classification

## 1. What is asset security?

An **asset** is any item, system, or piece of information that holds value for an organization. Asset security focuses on identifying what the organization owns, classifying how sensitive it is, and applying appropriate controls across its lifecycle—from creation and storage to sharing and disposal.

You cannot protect systems or records effectively if you do not know where they live or who can access them.

## 2. Digital and physical assets

| Asset type | Examples | Common risks |
|---|---|---|
| Digital assets | Customer databases, source code, intellectual property, employee records, cloud buckets, system logs | Data breaches, unauthorized modification, ransomware, accidental exposure |
| Physical assets | Laptops, servers, network switches, USB drives, mobile phones, printed documents, access badges | Theft, loss, physical tampering, unauthorized facility entry |

## 3. Asset management and inventory

**Asset management** is the ongoing process of tracking hardware, software, cloud resources, and data stores along with the risks affecting them. A practical asset inventory usually records:

- Asset name or identifier (such as hostname or serial number)
- Asset owner (the team or manager responsible for decisions about the asset)
- Location (office, data center, or cloud region)
- Data classification level
- Software version and patch status

## 4. Data classification levels

**Asset classification** labels data based on its sensitivity and the business impact if it were exposed, altered, or lost.

| Classification level | Description | Example |
|---|---|---|
| Public | Approved for open release outside the organization | Marketing brochures, public website pages, press releases |
| Internal-only | Intended for employees and authorized contractors, not the general public | Internal policy memos, staff directory, org charts |
| Confidential | Sensitive business or personal data that could cause harm if disclosed | Customer PII, employee payroll, vendor contracts |
| Restricted | Highest-sensitivity records requiring strict access controls and encryption | Authentication secrets, encryption keys, medical or payment card data |

## 5. Data states and handling controls

Data needs different technical safeguards depending on its state:

- **Data at rest:** Stored on hard drives, SSDs, databases, backups, or cloud object storage. Protected using full-disk encryption, database encryption, and strict file/bucket permissions.
- **Data in transit:** Moving across local networks, Wi-Fi, or the internet. Protected using encrypted protocols such as TLS (HTTPS), SSH, SFTP, and IPsec VPNs.
- **Data in use:** Actively loaded in system RAM or being processed by an application. Protected using access controls, memory isolation, and session timeouts.

## 6. Regulatory compliance and privacy

Organizations handling regulated personal or financial data must meet legal and industry standards:

- **GDPR (General Data Protection Regulation):** Protects personal data and privacy rights of individuals in the European Union / EEA.
- **HIPAA (Health Insurance Portability and Accountability Act):** Sets safeguards for protected health information (PHI) in the United States.
- **PCI DSS (Payment Card Industry Data Security Standard):** Defines security requirements for organizations that store, process, or transmit cardholder data.

## 7. Key point

Classifying assets by sensitivity and tracking them in an inventory helps security teams apply stronger encryption and access controls where a breach would cause the greatest harm.

## References

- [NIST SP 1800-5 – IT Asset Management](https://www.nccoe.nist.gov/projects/it-asset-management)
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework)
