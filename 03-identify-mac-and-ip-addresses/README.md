# Lab 03 — Identify MAC and IP Addresses (Packet Tracer 13.1.3)

Cisco Networking Academy — Networking Basics, Module 13 (The ARP Process).
Activity: Packet Tracer 13.1.3 — Identify MAC and IP Addresses. Completed on 2026-12-18.

## Objective

Follow Ethernet frames and IPv4 packets hop by hop in Packet Tracer Simulation Mode and record how Layer 2 (MAC) and Layer 3 (IPv4) addressing behave in two cases:

- **Part 1:** communication inside the same local network (no gateway involved).
- **Part 2:** communication with a remote network (through the default gateway).

No device configuration was required. The work is PDU inspection — OSI Model and PDU Details tabs — at each hop.

## Addressing used in the activity

- Local LAN `172.16.31.0/24` — source host `172.16.31.3` (MAC `0060.7036.2849`), local target `172.16.31.2`.
- Remote LAN `10.10.10.0/24` — remote host `10.10.10.2`, reached through the router. The router interface facing the local LAN is FastEthernet1/0, MAC `00D0:BA8E:741A`.

## Part 1 — Local communication (`ping 172.16.31.3` → `172.16.31.2`)

| At Device | Source MAC | Destination MAC | Source IPv4 | Destination IPv4 |
|---|---|---|---|---|
| 172.16.31.3 | 0060.7036.2849 | 000C:85CC:1DA7 | 172.16.31.3 | 172.16.31.2 |
| Switch 2 | 0060.7036.2849 | 000C:85CC:1DA7 | N/A | N/A |
| 172.16.31.2 (in) | 000C:85CC:1DA7 | 000C:85CC:1DA7 | 172.16.31.3 | 172.16.31.2 |
| 172.16.31.2 (out) | 0060.7036.2849 | 0060.7036.2849 | 172.16.31.2 | 172.16.31.3 |

Notes:

- The switch forwards the frame without changing any address. The IPv4 fields read N/A at the switch because it does not process the Layer 3 packet.
- Follow-up question (step f): in the Outbound PDU Details at the destination, the source and destination addresses are swapped in both the frame and the packet, because that PDU is the ICMP echo reply travelling back to 172.16.31.3. *(Answer recorded in the activity.)*

## Part 2 — Remote communication (`ping 172.16.31.3` → `10.10.10.2`)

Step d question: which device and interface own the destination MAC `00D0:BA8E:741A` shown at the source host? **The router, interface FastEthernet1/0** — for a remote destination, the frame is addressed to the default gateway, not to the final host. *(Answer recorded in the activity.)*

Echo request path:

| At Device | Source MAC | Destination MAC | Source IPv4 | Destination IPv4 |
|---|---|---|---|---|
| 172.16.31.3 | 0060.7036.2849 | 00D0:BA8E:741A | 172.16.31.3 | 10.10.10.2 |
| Switch 2 | 0060.7036.2849 | 00D0:BA8E:741A | N/A | N/A |
| Router (in) | 0060.7036.2849 | 00D0:BA8E:741A | 172.16.31.3 | 10.10.10.2 |
| Router (out) | 00D0:588C:2401 | 0060:2F84:4AB6 | 172.16.31.3 | 10.10.10.2 |
| Switch 1 | 00D0:588C:2401 | 0060:2F84:4AB6 | N/A | N/A |
| Access Point | N/A | N/A | N/A | N/A |
| 10.10.10.2 (in) | 0060:2F84:4AB6 | 00D0:588C:2401 | 10.10.10.2 | 172.16.31.3 |

Echo reply path:

| At Device | Source MAC | Destination MAC | Source IPv4 | Destination IPv4 |
|---|---|---|---|---|
| 10.10.10.2 | 0060:2F84:4AB6 | 00D0:588C:2401 | 10.10.10.2 | 172.16.31.3 |
| Access Point | N/A | N/A | N/A | N/A |
| Switch 1 | 0060:2F84:4AB6 | 00D0:588C:2401 | N/A | N/A |
| Router (in) | 0060:2F84:4AB6 | 00D0:588C:2401 | 10.10.10.2 | 172.16.31.3 |
| Router (out) | 00D0.BA8E.741A | 0060.7036.2849 | 10.10.10.2 | 172.16.31.3 |
| Switch 2 | 00D0.BA8E.741A | 0060.7036.2849 | N/A | N/A |
| 172.16.31.3 | 00D0.BA8E.741A | 0060.7036.2849 | 10.10.10.2 | 172.16.31.3 |

> **Reading note:** the exported course page mixes an outdated answer key (older activity versions 5.3.1.3 / 9.1.3) into the last rows of these tables — e.g. source host `172.16.31.5` and MAC `00D0:D311:C788`, and the forward-path devices repeated at the end of the reply table. The tables above use the values actually observed in this run: source host `172.16.31.3` (MAC `0060.7036.2849`), and on the return path the frame leaves the router to **Switch 2** and ends at **172.16.31.3**.

## Key observations

- MAC addresses are rewritten at the router; the IPv4 source and destination stay the same end to end.
- The router is the only point where the MAC addressing changes between the 10.10.10.0/24 and 172.16.31.0/24 networks.
- Switches do not change any address. In the simplified capture the Access Point row is N/A; on the wireless side it repackages frames as 802.11.
- On the echo reply ("pong"), source and destination addresses swap.

## Reflection questions (answers as recorded in the activity)

1. **What media types were used to connect the devices?** Twisted-pair cable, Wi-Fi/wireless, Serial DTE.
2. **Did the cables change how the PDUs were handled?** No.
3. **Did the Wireless Access Point do anything with the PDUs it received?** Recorded answer truncated in the export ("No, …").
4. **Did the Access Point change the PDU addressing?** No.
5. **What was the highest OSI layer the Access Point used?** Layer 3. *(As recorded — worth a review before publishing.)*
6. **At which OSI layer do cables and Access Points operate?** Layer 1.
7. **In the PDU Details tab, which MAC address appeared first: source or destination?** Source. *(As recorded — worth a review before publishing.)*
8. **What do the red X marks and green check marks on PDUs mean?** Not recorded in the export.
9. **Where did the MAC addresses suddenly change as the PDU crossed between the 10 and 172 networks?** At the router.
10. **Which device uses MAC addresses starting with 00D0:BA?** Recorded answer: 10.10.10.2. *(As recorded — worth a review: in Part 2 the 00D0:BA8E:741A address belongs to the router's FastEthernet1/0.)*
11. **Who do the other MAC addresses belong to?** End devices.
12. **Were the sending/receiving IPv4 addresses changed in any of the PDUs?** Not recorded in the export.
13. **Following the ping reply ("pong"), what happens to the source and destination addresses?** They swap.
14. **Why are the router interfaces part of two different IP networks?** To connect different networks.
15. **Which IP networks does the router connect?** Not recorded in the export.

## Screenshots

### PDU Information at 10.10.10.2 (ICMP Echo Request & Reply)

Inbound ICMP echo request (Type 8, from `172.16.31.3`) and outbound echo reply (Type 0, back to `172.16.31.3`) side by side in the OSI Model tab:

![PDU Information at 10.10.10.2 showing inbound ICMP echo request and outbound echo reply](images/01-pdu-info-echo-reply-at-remote-host.png)

### Outbound PDU Details on the wireless hop (802.11 frame)

802.11 frame addresses and IPv4 header (src `10.10.10.2`, dst `172.16.31.3`, TTL 128, protocol ICMP):

![Outbound PDU Details on the wireless hop showing 802.11 frame and IPv4 header](images/02-outbound-pdu-details-80211-frame.png)

### Lab topology in Simulation Mode

Capturing PDUs hop by hop across both LANs:

![Lab topology in Simulation Mode while capturing PDUs hop by hop](images/03-simulation-mode-lab-topology.png)
