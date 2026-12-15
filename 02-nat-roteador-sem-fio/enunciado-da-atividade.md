# Activity brief (summary)

> Summary, in my own words, of what the activity asked for. The original text is part of the Cisco Networking Academy material and is not reproduced here.

[← Back to the lab summary](README.md)

---

## About the activity

| | |
|:---|:---|
| **Course** | Networking basics, Cisco Networking Academy |
| **Module** | 12, gateways to other networks (NAT) |
| **Tool** | Cisco Packet Tracer |
| **Level** | Guided activity: the router and the cloud are already in the topology; the student adds the PCs, configures DHCP and examines the traffic |
| **Deliverable** | HTTP traffic from PC0 to the server, with the NAT translation observed in the packet headers |

## Scenario

A local network with 4 PCs needs to reach a server on the internet. The PCs only have private addresses, which cannot cross the internet — so the wireless router has to translate those addresses (NAT) on the way out to the external network.

## Objectives

1. Examine the NAT configuration on a wireless router.
2. Configure 4 PCs to connect to a wireless router with DHCP.
3. Examine the traffic crossing the network using NAT.

---

## What the activity asked for

### Part 1 · Examine the configuration for reaching the external network
- [ ] Add 1 PC and connect it to the wireless router with a straight-through cable.
- [ ] Configure the PC to receive an IP via DHCP and note the default gateway address.
- [ ] Open the router's configuration page in the browser, using the gateway IP.
- [ ] See the IP address of the internet connection, assigned by the ISP.
- [ ] Answer: is that address public or private? **Answer: public.**

### Part 2 · Examine the local network settings
- [ ] See the local network information (Local Network) on the router's page.
- [ ] See the DHCP server information and the range of addresses it can assign.
- [ ] Answer: are those addresses public or private? **Answer: private.**

### Part 3 · Connect 3 PCs to the wireless router
- [ ] Add 3 more PCs and connect them to the router with straight-through cables.
- [ ] Configure each PC to receive an IP via DHCP.
- [ ] Check each device's IP configuration with `ipconfig /all`.
- [ ] Remember: these devices receive a private address, and private addresses cannot cross the internet — that's why the NAT translation has to happen.

### Part 4 · View the NAT translation on the wireless router
- [ ] Enter simulation mode and filter the events to show only TCP and HTTP.
- [ ] Create a complex PDU: HTTP, from PC0 to the `ciscolearn.nat.com` server, source port 1000, periodic every 120 seconds.
- [ ] Run the simulation and watch the traffic flow.

### Part 5 · View the packet header information
- [ ] Examine the packet headers between the PC and the web server.
- [ ] Compare the inbound and outbound PDU details and observe the change in the source IP address.
- [ ] Click Check Results to verify the work.

---

## Skills covered

- NAT: what it is, why it exists and how it translates private addresses into public ones
- Difference between public and private IP addresses
- DHCP and default gateway
- DNS (the server used by the PC to resolve names)
- Reading packet headers (source and destination IP)
- Creating a complex PDU and using Packet Tracer's simulation mode
- Connectivity testing to an external server

## Expected result

HTTP traffic from PC0 to the `ciscolearn.nat.com` server succeeding, with the NAT translation observed at the router: the private source IP is swapped for the public address on the way out. What I did and learned in this activity is in the [lab summary](README.md).
