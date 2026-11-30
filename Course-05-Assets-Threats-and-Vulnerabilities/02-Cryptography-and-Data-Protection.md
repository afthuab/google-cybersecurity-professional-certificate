# Cryptography and Data Protection

## 1. Role of cryptography in asset protection

Cryptography transforms readable information (**plaintext**) into an unreadable format (**ciphertext**) using mathematical algorithms and keys. In security operations, cryptography supports confidentiality, integrity, and authenticity across stored files and network connections.

## 2. Symmetric vs. asymmetric encryption

| Feature | Symmetric encryption | Asymmetric encryption |
|---|---|---|
| Keys used | Single shared secret key for both encryption and decryption | Key pair: a public key (shared openly) and a private key (kept secret) |
| Speed | Fast; suited for encrypting large files, disks, and bulk network traffic | Slower; suited for key exchange, authentication, and small payloads |
| Key distribution | Challenge: both parties must securely share the secret key beforehand | Easier: anyone can encrypt with the recipient's public key |
| Common algorithms | AES (Advanced Encryption Standard), 3DES (legacy) | RSA, Elliptic Curve Cryptography (ECC) |

In practice, protocols like **TLS** combine both approaches: asymmetric cryptography authenticates the server and exchanges a session key, and symmetric cryptography (such as AES) encrypts the ongoing session traffic.

## 3. Hashing and data integrity

A **cryptographic hash function** converts input data of any size into a fixed-length string called a **hash value** or **digest**.

- **One-way:** You cannot reverse a hash back into the original input.
- **Deterministic:** The same input always produces the exact same hash.
- **Avalanche effect:** Changing a single character completely changes the resulting hash.

| Algorithm | Output size | Security status |
|---|---|---|
| MD5 | 128-bit | Broken (collision vulnerabilities); only used for basic non-security checksums |
| SHA-1 | 160-bit | Deprecated for security signatures due to collision attacks |
| SHA-256 (SHA-2) | 256-bit | Current standard for file integrity verification and digital signatures |

### Salting passwords

When storing user passwords, systems add a unique random string (**salt**) to each password before hashing. Salting ensures two users with the same password end up with different hashes and defeats precomputed rainbow table lookups.

### Example: Verifying a file hash on Linux

```bash
# Generate a SHA-256 hash for a downloaded file
sha256sum installer.tar.gz

# Compare the output against the vendor's published checksum
echo "<expected_sha256_hash>  installer.tar.gz" | sha256sum -c -
```

## 4. Digital signatures and Public Key Infrastructure (PKI)

- **Digital signature:** Created by hashing a message and encrypting the digest with the sender's **private key**. Anyone with the sender's **public key** can verify that the message was not altered and came from the expected sender.
- **Public Key Infrastructure (PKI):** The framework of hardware, software, policies, and **Certificate Authorities (CAs)** that issues, validates, and revokes digital certificates (such as X.509 certificates used by HTTPS websites).

## 5. Key point

Encryption protects confidentiality, hashing verifies integrity, and digital certificates tie public keys to verified identities so users and systems can communicate safely.

## References

- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines)
- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
