# IDS, IPS, and Suricata Signatures

## 1. Intrusion Detection vs. Intrusion Prevention

| Feature | Intrusion Detection System (IDS) | Intrusion Prevention System (IPS) |
|---|---|---|
| Placement | Out-of-band (receives mirrored traffic copy) | Inline (traffic passes directly through the sensor) |
| Primary action | Generates alerts and logs suspicious activity | Actively drops malicious packets, blocks connections, and logs alerts |
| Operational risk | Does not block legitimate traffic if a false positive occurs | Aggressive false positives can interrupt legitimate business traffic |

Sensors can also be deployed at two levels:
- **NIDS / NIPS (Network-based):** Inspects network traffic across subnets or perimeter links.
- **HIDS / HIPS (Host-based):** Monitors system calls, file integrity, registry changes, and local logs on an individual endpoint.

## 2. Detection methods

- **Signature-based detection:** Compares traffic against known patterns (byte sequences, URI paths, headers, or CVE exploit signatures). Fast and accurate for known threats, but misses novel attacks until signatures are updated.
- **Anomaly-based detection:** Establishes a baseline of normal network or host behavior and alerts when activity deviates significantly (such as an unusual outbound data spike). Useful for spotting unknown threats, though it requires tuning to limit false positives.

## 3. Reading and writing Suricata rules

**Suricata** is a widely used open-source network threat detection engine capable of operating as an IDS, IPS, and network security monitoring sensor.

Every Suricata rule has three parts: **Action**, **Header**, and **Rule Options**.

```text
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"Simulated suspicious user-agent curl"; flow:established,to_server; http.user_agent; content:"curl/"; sid:1000001; rev:1;)
```

### Breakdown of rule components

| Component | Example | Meaning |
|---|---|---|
| **Action** | `alert` (or `drop`, `pass`, `reject`) | Tells Suricata what to do when traffic matches the rule |
| **Header** | `http $HOME_NET any -> $EXTERNAL_NET any` | Defines protocol, source IP/port, direction (`->` or `<>`), and destination IP/port |
| **Rule options** | `(msg:"..."; content:"..."; sid:1000001; rev:1;)` | Detailed inspection conditions and alert metadata enclosed in parentheses |

### Common Suricata rule keywords

- `msg`: Human-readable description shown in the alert log (`eve.json` or `fast.log`).
- `flow`: Tracks connection direction and state (such as `established,to_server`).
- `content`: Matches an exact ASCII string or hex byte sequence (`|4d 5a|` for Windows PE header) in the packet or protocol buffer.
- `nocase`: Makes the preceding `content` match case-insensitive.
- `pcre`: Matches complex patterns using Perl Compatible Regular Expressions.
- `sid`: Unique Signature ID identifying the rule (custom local rules typically use `1000000+`).
- `rev`: Revision number incremented whenever the rule is updated.

## 4. Key point

Understanding Suricata rule syntax helps a SOC analyst verify *why* an IDS alert fired—and tune out noisy false positives without blinding detection coverage.

## References

- [Suricata User Guide – Rules Format](https://docs.suricata.io/en/latest/rules/intro.html)
- [NIST SP 800-94 – Guide to Intrusion Detection and Prevention Systems (IDPS)](https://csrc.nist.gov/pubs/sp/800/94/final)
