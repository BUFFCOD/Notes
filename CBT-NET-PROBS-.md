# Network Troubleshooting

## Debug

The `debug` command is used in privileged EXEC mode.

```text
debug <feature> <options>
```

| Command | Description |
| --- | --- |
| `debug spanning-tree events` | Displays STP events |
| `debug ip eigrp` | Displays EIGRP routing events |
| `debug ip packet` | Displays IP packet events (all Layer 3 packets) |
| `debug ip packet <access-list-number>` | Displays IP packet events that match the access list |
| `no debug all` or `undebug all` | Disables all debugging |

> **Warning:** Sending all packets to the console will slow down the router and cause it to drop packets. Use an access list to filter the packets you want to see.

---

## Traceroute

You can modify the `traceroute` command with the following options:

- TTL
- Probes
- Numeric

---

## SNMPv3

![Diagram of SNMPv3](images/snmpv3.png)

---

## Logging

Logging is the process of recording events that occur on the router. It can be used for troubleshooting and monitoring the router's performance.

| Type | Where messages go | Command |
| --- | --- | --- |
| Console | The console (CLI). Enabled by default. | `no logging console` (disables it) |
| Buffer | The router's RAM. View with `show logging`. | `logging buffered <size>` (size in bytes) |
| Terminal (monitor) | Your terminal session, over SSH or Telnet. | `terminal monitor` |
| Syslog server | An external syslog server. | `logging <syslog-server-ip>` |

### Syslog Severity

Set the severity level of messages sent to the syslog server:

```text
logging trap <severity-level>
```

The severity level is a number from 0 to 7, where 0 is the most severe and 7 is the least severe.
