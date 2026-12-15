# Lab 02 · NAT on a wireless router

> Four PCs with private addresses behind a wireless router, reaching a server on the internet: NAT translates the private source address into the router's public address on the way out — and does the reverse on the way back.

**Origin:** activity from the Cisco Networking Academy networking basics course (module 12, gateways to other networks). The documentation and explanations below were written by me.
**Tool:** Cisco Packet Tracer
**Date:** Dec 10, 2026
**Want to see what the activity asked for?** Read the [activity brief](enunciado-da-atividade.md).

---

## Quick summary

| | |
|:---|:---|
| **Goal** | Understand in practice how NAT lets several PCs with private IPs reach the internet using a single public IP |
| **What I did** | Connected 4 PCs to the wireless router with DHCP, checked the addresses they received and followed an HTTP packet to the `ciscolearn.nat.com` server in simulation mode, comparing the source IP before and after the router |
| **Concepts practiced** | NAT/PAT, public vs. private IP, DHCP, default gateway, DNS, packet headers (source and destination IP), complex PDU, simulation mode |
| **Result** | Activity completed at 20:57 — "Congratulations! You completed the activity." The HTTP traffic from PC0 to the server was marked Successful |

## Topology

![Topology in simulation mode: 4 PCs connected to the wireless router, which connects to the cloud (ISP) and to the ciscolearn.nat.com server](04-simulacao.png)

- **PC0, PC1, PC2 and PC3** connected to the wireless router over Ethernet cables.
- **Wireless Router** connected to the cloud (the ISP) and, through it, to the **ciscolearn.nat.com** web server (209.165.200.228).

---

## What I did

1. **Connected PC0 to the router and enabled DHCP.** The PC received the address **192.168.1.100**, mask 255.255.255.0, default gateway **192.168.1.1** and DNS **209.165.200.226** — checked with `ipconfig /all`.

   ![ipconfig /all on PC0: IPv4 192.168.1.100, gateway 192.168.1.1, DHCP server 192.168.1.1 and DNS 209.165.200.226](02-ipconfig-pc0.png)

2. **Opened the router's page** (`http://192.168.1.1`, with the lab's default credentials) and checked the **Status** tab: local network 192.168.1.1/24, DHCP server enabled, with a pool from **192.168.1.100 to 192.168.1.149**. I answered the activity's questions: the Internet port address, assigned by the ISP, is **public**; the local network addresses are **private**.

   ![Router Status page: IP 192.168.1.1, DHCP enabled, pool from 192.168.1.100 to 192.168.1.149](01-status-roteador.png)

3. **Connected 3 more PCs (PC1, PC2 and PC3)** to the router, all set to receive an IP via DHCP.

4. **Created a complex PDU in simulation mode:** HTTP, from PC0 to the `ciscolearn.nat.com` server (209.165.200.228), source port 1000, destination port 80, periodic every 120 seconds. I filtered the events to show only TCP and HTTP.

   ![Complex PDU creation: HTTP, destination 209.165.200.228, source port 1000, periodic every 120 s](03-pdu-complexa.png)

5. **Followed the traffic and examined the headers.** In the event list, the packet leaves PC0, passes through the router, crosses the cloud and reaches the server — and the reply comes back along the same path. Comparing the inbound and outbound PDU details at the router, the **source IP changes**: inside the local network it is the private 192.168.1.100; after the router, it is the public address assigned by the ISP. That is NAT translation happening.

   ![Result of the completed activity in Packet Tracer](05-resultado.png)

> The credentials used in the lab are deliberately not published here. On real equipment, the default password must be changed right at installation, because it is publicly known.

### Test results

| Test | Result |
|:---|:---|
| PC0 gets an IP via DHCP (192.168.1.100) | ✅ Address, gateway and DNS correct |
| PC0 opens the router's page (192.168.1.1) | ✅ Status and DHCP checked |
| PC1, PC2 and PC3 get IPs via DHCP | ✅ Connected to the router |
| HTTP PDU from PC0 to `ciscolearn.nat.com` | ✅ Successful (TCP) |
| NAT translation observed in the packet header | ✅ Source IP changes at the router |
| Activity completed | ✅ "Congratulations! You completed the activity." (20:57) |

> The Packet Tracer activity file is in this same directory: `Examinando o NAT em um roteador sem fio.pka`. Just open it in Packet Tracer to reproduce the topology and the tests above.

<details>
<summary><b>Details: IP addressing</b></summary>

<br/>

| Device | IP address | Subnet mask | Default gateway | Note |
|:---|:---|:---|:---|:---|
| Router (local network) | 192.168.1.1 | 255.255.255.0 | - | DHCP enabled, pool 192.168.1.100–192.168.1.149 |
| PC0 | 192.168.1.100 | 255.255.255.0 | 192.168.1.1 | Received via DHCP; DNS 209.165.200.226 |
| PC1, PC2 and PC3 | DHCP pool (192.168.1.100–149) | 255.255.255.0 | 192.168.1.1 | Received via DHCP |
| ciscolearn.nat.com | 209.165.200.228 | - | - | Destination web server |

> Local network: 192.168.1.0/24 (private addresses). The public address is the router's Internet port address, assigned by the ISP — it is the only one that shows up on the internet on behalf of the whole local network.

</details>

<details>
<summary><b>What I learned</b></summary>

<br/>

- **A private address doesn't cross the internet.** The 192.168.1.0/24 network only exists inside the LAN. Without NAT, PC0's packet would reach the internet with a source address that no outside router knows how to reply to — the answer would never come back.
- **The router is both gateway and translator.** All outbound traffic passes through it, and it swaps the private source IP for the public one on the way out (and undoes the swap on the reply). That's why a whole house browses with a single public IP.
- **DHCP and NAT work together.** The router hands the private IPs to the PCs and translates on the way out — the PC only needs the gateway and DNS to "be on the internet".
- **Simulation mode shows the translation happening.** Comparing the inbound PDU with the outbound PDU at the router makes the source address swap visible — that's the core point of the activity.

</details>
