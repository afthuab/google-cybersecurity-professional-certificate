# SIEM Querying with Splunk and Google Security Operations

## 1. Splunk Search Processing Language (SPL)

In **Splunk**, searches start by narrowing down time ranges, indexes, and sourcetypes, then chaining commands together with the pipe character (`|`).

### Core SPL building blocks

| Element | Purpose | Example |
|---|---|---|
| `index=` / `sourcetype=` | Restricts the search to a specific data repository and log format | `index=security sourcetype=linux_secure` |
| Wildcard (`*`) | Matches zero or more characters in field values or strings | `user=admin*` or `"Failed password*"` |
| Boolean operators | Combines conditions (`AND` is implied between terms; `OR` and `NOT` must be uppercase) | `action=failure NOT src_ip="10.0.0.0/8"` |
| `stats` | Aggregates events (`count`, `dc` for distinct count, `values`) | `| stats count by src_ip, user` |
| `table` | Displays selected fields in clean columns | `| table _time, user, src_ip, action` |
| `sort` / `head` | Orders results (`-` for descending) and limits output rows | `| sort - count | head 10` |

### Simulated SPL investigation examples

```spl
# 1. Count failed SSH login attempts by source IP and targeted user
index=main sourcetype=linux_secure "Failed password"
| stats count by src_ip, user
| where count >= 5
| sort - count

# 2. Check outbound web proxy requests to suspicious executable downloads
index=proxy sourcetype=web_proxy uri_path="*.exe" OR uri_path="*.ps1"
| table _time, src_ip, user, dest_host, uri_path, status
```

## 2. Google Security Operations (Chronicle) and YARA-L

**Google Security Operations (Chronicle)** normalizes ingested logs into the **Unified Data Model (UDM)**, giving fields consistent names such as `principal.ip`, `target.ip`, `principal.user.userid`, and `metadata.event_type`.

- **UDM Search:** Allows analysts to query normalized fields directly across large timeframes (for example, `metadata.event_type = "USER_LOGIN" AND security_result.action = "BLOCK"`).
- **YARA-L:** The detection rule language used in Chronicle to define single-event or multi-event correlation rules across UDM fields.

### Simulated YARA-L rule structure (illustrative)

```yaral
rule suspicious_powershell_encoded_command {
  meta:
    author = "SOC Portfolio Example"
    description = "Detects PowerShell execution with encoded command flag"
    severity = "HIGH"

  events:
    $process.metadata.event_type = "PROCESS_LAUNCH"
    $process.target.process.file.full_path = /powershell\.exe$/ nocase
    $process.target.process.command_line = /-enc|-encodedcommand/ nocase

  condition:
    $process
}
```

## 3. Key point

Filtering early by index, event type, and timeframe keeps SIEM queries fast, while aggregation commands (`stats count by`) surface abnormal patterns such as brute-force bursts or rare outbound connections.

## References

- [Splunk Search Reference](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference)
- [Google Security Operations – YARA-L 2.0 Language Syntax](https://cloud.google.com/chronicle/docs/detection/yara-l-2-0-overview)
