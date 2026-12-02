# Network Monitoring and Packet Analysis

## 1. Network telemetry sources

Network monitoring gives analysts visibility into traffic entering, leaving, and moving across internal segments.

| Data source | What it records | Typical SOC use case |
|---|---|---|
| Full Packet Capture (PCAP) | Complete packet headers and payloads | Deep forensic inspection of malware downloads, DNS tunneling, or cleartext protocols |
| NetFlow / IPFIX / VPC Flow Logs | Connection metadata (source/dest IP, ports, protocol, byte/packet counts, timestamps) | Spotting large outbound data transfers, port scans, or unusual internal east-west flows |
| DNS query logs | Domain lookups requested by internal hosts | Detecting command-and-control (C2) domains, DGA activity, or unauthorized resolvers |
| Web proxy logs | HTTP/HTTPS URLs, user agents, status codes, bytes transferred | Investigating phishing clicks, suspicious file downloads, and periodic C2 beaconing |

To capture traffic across a switch without disrupting live connections, network teams configure **port mirroring (SPAN)** or install a dedicated **network tap**.

## 2. Inspecting packets with Wireshark and tcpdump

Protocol analyzers decode raw packets layer by layer (Ethernet, IP, TCP/UDP, and application protocols).

### Useful Wireshark display filters

```text
# Filter traffic to or from a specific documentation IP address
ip.addr == 203.0.113.42

# Show only DNS queries and responses
dns

# Filter HTTP GET or POST requests
http.request.method == "GET" || http.request.method == "POST"

# Inspect TCP SYN packets without ACK (useful for spotting scans or SYN floods)
tcp.flags.syn == 1 && tcp.flags.ack == 0

# Follow a complete TCP conversation in Wireshark:
# Right-click a packet -> Follow -> TCP Stream
```

### Useful tcpdump commands

```bash
# Read a saved PCAP file without DNS/port name resolution (-nn)
tcpdump -nn -r suspicious_traffic.pcap

# Filter for outbound connections on port 4444
tcpdump -nn -r suspicious_traffic.pcap 'tcp port 4444'
```

## 3. Common network anomalies in packet captures

- **Beaconing:** Regular, periodic outbound HTTP/HTTPS or DNS connections at fixed intervals (such as every 60 seconds) indicating C2 check-ins.
- **Unusual DNS activity:** Very long subdomain strings (possible DNS tunneling) or high volumes of `NXDOMAIN` responses.
- **Plaintext credentials:** Usernames and passwords visible in HTTP Basic Auth, FTP, or Telnet streams.
- **Unexpected outbound ports:** Workstations initiating connections on non-standard ports (`4444`, `8081`, `6667`) or direct outbound SMB (`445/TCP`).

## 4. Key point

Flow logs help narrow down which hosts talked and how much data moved, while PCAP inspection confirms the exact protocol behavior and payload details.

## References

- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)
- [tcpdump Man Page](https://www.tcpdump.org/manpages/tcpdump.1.html)
