![network-labs — Networking labs · Cisco Packet Tracer](banner.png)

---

## `01` / ABOUT

This repository is the working record of my networking labs — most of them Cisco Networking Academy **networking basics** activities, run in **Cisco Packet Tracer**.

Each lab is documented the way I worked it: what I built, the checks I ran, and where I went wrong. Case notes from my own bench, not course material.

---

## `02` / LABS

| # | Lab | Tool | Concepts practiced | Status |
|:-:|:---|:---|:---|:-:|
| 01 | [Home network with a wireless router](01-rede-domestica/) | Packet Tracer | Cabling, DHCP, default gateway, Wi-Fi (SSID and WPA2) | ✅ Completed |
| 02 | [NAT on a wireless router](02-nat-roteador-sem-fio/) | Packet Tracer | NAT/PAT, public vs. private IP, DHCP, default gateway, DNS | ✅ Completed |
| 03 | [Identify MAC and IP Addresses](03-identify-mac-and-ip-addresses/) | Packet Tracer | MAC vs. IPv4 addressing, the ARP process, default gateway, PDU inspection in Simulation Mode | ✅ Completed |
| — | [Module 13 exam — Packet Tracer summary](module-13-exam-packet-tracer/) | Packet Tracer | Two-router topology, per-interface addressing, /30 point-to-point links | ✅ Completed |

> New labs are added to this table as I finish them.

---

## `03` / HOW EACH LAB IS DOCUMENTED

Each lab lives in its own folder, with two main files:

| File | What's in it |
|:---|:---|
| `README.md` | Quick summary, topology, what I did, the checks I ran and the problems I hit |
| `enunciado-da-atividade.md` | Summary, in my own words, of what the activity asked for and its level |

Repository structure:

```bash
network-labs/
├── README.md
├── 01-rede-domestica/
│   ├── README.md
│   ├── enunciado-da-atividade.md
│   ├── Topologia-Fisica.png
│   └── Configurar um Roteador sem fio e um cliente.pka
├── 02-nat-roteador-sem-fio/
    ├── README.md
    ├── enunciado-da-atividade.md
    ├── 01-status-roteador.png
    ├── 02-ipconfig-pc0.png
    ├── 03-pdu-complexa.png
    ├── 04-simulacao.png
    ├── 05-resultado.png
    └── Examinando o NAT em um roteador sem fio.pka
├── 03-identify-mac-and-ip-addresses/
│   ├── README.md
│   └── images/
│       ├── 01-pdu-info-echo-reply-at-remote-host.png
│       ├── 02-outbound-pdu-details-80211-frame.png
│       └── 03-simulation-mode-lab-topology.png
└── module-13-exam-packet-tracer/
    ├── README.md
    └── images/
        └── 01-exam-topology-two-routers.png
```

> The course's original texts and activity files are Cisco material and are not published here. The explanations, screenshots and conclusions are mine.

---

## `04` / ABOUT ME

I work in payments operations and I'm moving into networking and security. This repo is the networking side of that work — built, tested and documented by me. See more on [my profile](https://github.com/guilock).

```bash
$ echo "BUILD · TEST · VERIFY · DOCUMENT"
```
