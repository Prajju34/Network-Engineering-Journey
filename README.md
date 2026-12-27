# Network engineering home lab

I am working towards an entry-level network engineering or NOC role by November 2027. I use this log to record what I tested, what I observed and what I can explain.

## Networking foundations

**1 of 9 chapters complete (11.1%)** · 8 remaining

This checklist tracks the nine chapters in my networking workbook. I count a chapter after completing its practical and recording what the results show.

- [x] **01 · Network fundamentals** — [Verify Ethernet disconnection and recovery](#lab-01-ethernet-link-recovery)
- [ ] **02 · IPv4 and subnetting** — Calculate the network ID, host range and broadcast address for two subnets.
- [ ] **03 · MAC and ARP** — Compare an ARP cache with a switch forwarding table.
- [ ] **04 · DHCP and manual addressing** — Identify lease evidence and plan addresses for a two-PC LAN.
- [ ] **05 · Ping and routing** — Compare loopback, gateway replies and the default route.
- [ ] **06 · DNS, TCP and UDP** — Interpret a lookup and trace the ports in a conversation.
- [ ] **07 · Wireshark** — Match an echo request with its reply and calculate the round-trip time.
- [ ] **08 · VLANs** — Test connectivity before, during and after a simulated VLAN change.
- [ ] **09 · Network support** — Diagnose a fault and write a ticket with evidence and limitations.

## Lab 01 Ethernet link recovery

24 December 2026 · Physical lab · Windows 11 and PowerShell

### Which Windows field tracks a cable change?

A Windows 11 laptop used a USB Fast Ethernet adapter and one cable to a Digisol switch. Wi-Fi stayed connected to a phone hotspot.

I first saw the Ethernet adapter disappear from an IP configuration listing. That left two possible explanations. The cable could have lost its link, or the USB adapter itself might have become unavailable. I kept the USB adapter plugged in and changed only the Ethernet cable connection.

```powershell
Get-NetAdapter | Format-Table Name,Status,LinkSpeed
```

| Step | Cable | Ethernet status | Reported link speed |
| --- | --- | --- | --- |
| 1 | Connected | Up | 100 Mbps |
| 2 | Removed | Disconnected | 100 Mbps |
| 3 | Reconnected | Up | 100 Mbps |

**All three link states matched my predictions.** The adapter still reported 100 Mbps with the cable removed. The Status field tracked the actual cable change.

I ran `ping 127.0.0.1` twice. Each run returned four replies with zero loss. Loopback traffic stayed inside Windows.

This test verified link detection. To verify forwarding between switch ports, I would need another wired endpoint.

## Next exercise

For Chapter 02, use the practice addresses below. Calculate each answer by hand and check it against the workbook before updating the checklist.

| Practice address | Network ID | First and last usable hosts | Broadcast |
| --- | --- | --- | --- |
| `192.168.10.73/26` | Pending | Pending | Pending |
| `192.168.10.141/27` | Pending | Pending | Pending |

<details>
<summary>How I update this log</summary>

1. Add a dated lab entry with the question, setup, command, prediction, observation and conclusion. Label simulated or paper exercises clearly.
2. Remove private addresses, account details, full MAC addresses, credentials and packet captures before sharing.
3. Change the finished chapter from `[ ]` to `[x]` in the Markdown source. Update the count and percentage manually. Divide completed chapters by 9 and multiply by 100.
4. Save the change with a short commit message such as `Lab 02 - Verify subnet calculations`.

</details>
