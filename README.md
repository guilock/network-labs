![network-labs — Networking labs · Cisco Packet Tracer](banner.png)

---

## `01` / ABOUT

This repository collects the hands-on labs I do while studying networking. Most of them come from activities in the Cisco Networking Academy **networking basics** course, done in **Cisco Packet Tracer**.

My goal is to record not just what worked, but **what I did, what I learned and where I went wrong**, in a way anyone can read quickly.

---

## `02` / LABS

| # | Lab | Tool | Concepts practiced | Status |
|:-:|:---|:---|:---|:-:|
| 01 | [Home network with a wireless router](01-rede-domestica/) | Packet Tracer | Cabling, DHCP, default gateway, Wi-Fi (SSID and WPA2) | ✅ Completed |
| 02 | [NAT on a wireless router](02-nat-roteador-sem-fio/) | Packet Tracer | NAT/PAT, public vs. private IP, DHCP, default gateway, DNS | ✅ Completed |

> New labs are added to this table as I finish them.

---

## `03` / HOW EACH LAB IS DOCUMENTED

Each lab lives in its own folder, with two main files:

| File | What's in it |
|:---|:---|
| `README.md` | Quick summary, topology, what I did, what I learned and the problems I ran into |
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
└── 02-nat-roteador-sem-fio/
    ├── README.md
    ├── enunciado-da-atividade.md
    ├── 01-status-roteador.png
    ├── 02-ipconfig-pc0.png
    ├── 03-pdu-complexa.png
    ├── 04-simulacao.png
    ├── 05-resultado.png
    └── Examinando o NAT em um roteador sem fio.pka
```

> The course's original texts and activity files are Cisco material and are not published here. The explanations, screenshots and conclusions are mine.

---

## `04` / ABOUT ME

I'm building my career in networking and security, studying hands-on and documenting everything. See more on [my profile](https://github.com/Guilock).

<div align="center">
```bash
$ echo "BUILD · TEST · LEARN · DOCUMENT"
```

</div>
