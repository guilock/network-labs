# Lab 01 · Home network with a wireless router

> Building and configuring a home network in Cisco Packet Tracer: coaxial and Ethernet cabling, a Wi-Fi router with DHCP and WPA2, and connectivity tests all the way to the "Internet".

**Origin:** activity from the Cisco Networking Academy networking basics course (module 4.5). The documentation and explanations below were written by me.
**Tool:** Cisco Packet Tracer
**Want to see what the activity asked for?** Read the [activity brief](enunciado-da-atividade.md).

---

## Quick summary

| | |
|:---|:---|
| **Goal** | Bring internet from a cable TV provider into a house, with 2 wired PCs, 1 laptop over Wi-Fi and a TV |
| **What I did** | Connected the devices, configured the wireless router and tested access from each device |
| **Concepts practiced** | Coaxial and Ethernet cables, DHCP, default gateway, WLAN (SSID), WPA2, password best practices |
| **Result** | Both PCs and the laptop reached the test server, and the TV received the video signal |

## Topology

![Physical topology of the house in Packet Tracer](Topologia-Fisica.png)

<!-- If you want, also add the screenshot of the Packet Tracer Logical view:
![Logical topology](Topologia-Logica.png)
-->

---

## What I did

1. **Connected the devices.** The provider's coaxial cable runs through a splitter that separates internet and TV. The internet goes to the cable modem, which connects to the router over an Ethernet cable. Both PCs were wired to the router with network cables.
2. **Configured the router.** I opened the web interface in the browser, limited DHCP to 10 users and changed the default admin password.
3. **Created the Wi-Fi network.** I enabled the 2.4 GHz radio, changed the network name (SSID) and secured it with WPA2 Personal.
4. **Tested connectivity.** I connected the laptop to the Wi-Fi and opened the test server on all three devices.

> The passwords used in the lab are deliberately not published here. On real equipment, the default password must be changed right at installation, because it is publicly known.

### Test results

| Test | Result |
|:---|:---|
| Laptop connected to the `MyHome` Wi-Fi | ✅ Connected to the access point |
| Laptop reaches `skillsforall.srv` | ✅ Page loaded |
| Office PC reaches `skillsforall.srv` | ✅ Page loaded |
| Bedroom PC gets an IP via DHCP and reaches `skillsforall.srv` | ✅ Page loaded |
| TV receives the video signal | ✅ Image displayed |

> The Packet Tracer activity file is in this same directory: `Configurar um Roteador sem fio e um cliente.pka`. Just open it in Packet Tracer to reproduce the topology and the tests above.

<details>
<summary><b>Details: connections and ports</b></summary>

<br/>

| Connection | Cable type | Ports |
|:---|:---|:---|
| Splitter → Cable Modem | Coaxial | Coaxial1 → Port 0 |
| Splitter → TV | Coaxial | Coaxial2 → Port 0 |
| Cable Modem → Router | Ethernet (straight-through) | Port 1 → Internet port |
| Office PC → Router | Ethernet (straight-through) | FastEthernet0 → GigabitEthernet 1 |
| Bedroom PC → Router | Ethernet (straight-through) | FastEthernet0 → GigabitEthernet 2 |

</details>

<details>
<summary><b>Details: IP addressing</b></summary>

<br/>

The PCs and the laptop received their addresses automatically via DHCP, in the home network's default range. The addresses below are the typical addresses handed out by DHCP in that order — the router takes the first address in the network and acts as the default gateway for the other devices.

| Device | Connection | IP address | Subnet mask | Default gateway |
|:---|:---|:---|:---|:---|
| Router | - | 192.168.0.1 | 255.255.255.0 | - |
| Office PC | Wired | 192.168.0.2 | 255.255.255.0 | 192.168.0.1 |
| Bedroom PC | Wired | 192.168.0.3 | 255.255.255.0 | 192.168.0.1 |
| Laptop | Wi-Fi | 192.168.0.4 | 255.255.255.0 | 192.168.0.1 |

> Network: 192.168.0.0/24. The router's DHCP was limited to 10 addresses, so the house devices receive addresses within that range, always with gateway 192.168.0.1.

</details>

---

## What I learned

- How cable internet reaches the devices, and why the splitter separates the internet signal from the video signal.
- That a home router combines several functions in a single device: router, switch with wired ports, and Wi-Fi access point.
- How **DHCP** hands out IP, mask and gateway automatically, and the role of the **default gateway** in reaching other networks.
- Why Wi-Fi security and changing default passwords matter, especially in areas with many nearby networks.

## Problems I ran into

I had no technical problems configuring the network. The errors flagged by the activity checker were typing details, like a password written differently from what the activity asked for. I fixed them and ran the checker again.

---

<sub>Lab done as part of my networking studies. See the other labs in [network-labs](../).</sub>
