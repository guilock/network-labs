![network-labs — Labs de redes · Cisco Packet Tracer](banner.png)

---

## `01` / SOBRE

Este repositório é o registro de trabalho dos meus labs de redes — a maioria, atividades de **fundamentos de redes** da Cisco Networking Academy, executadas no **Cisco Packet Tracer**.

Cada lab é documentado do jeito que eu trabalhei nele: o que eu construí, as verificações que eu fiz e onde eu errei. Notas de caso da minha própria bancada, não material de curso.

---

## `02` / LABS

| # | Lab | Ferramenta | Conceitos praticados | Status |
|:-:|:---|:---|:---|:-:|
| 01 | [Rede doméstica com roteador sem fio](01-rede-domestica/) | Packet Tracer | Cabeamento, DHCP, gateway padrão, Wi-Fi (SSID e WPA2) | ✅ Concluído |
| 02 | [NAT em um roteador sem fio](02-nat-roteador-sem-fio/) | Packet Tracer | NAT/PAT, IP público vs. privado, DHCP, gateway padrão, DNS | ✅ Concluído |
| 03 | [Identificar endereços MAC e IP](03-identify-mac-and-ip-addresses/) | Packet Tracer | Endereçamento MAC vs. IPv4, o processo ARP, gateway padrão, inspeção de PDU no Modo de Simulação | ✅ Concluído |
| — | [Prova do módulo 13 — resumo no Packet Tracer](module-13-exam-packet-tracer/) | Packet Tracer | Topologia com dois roteadores, endereçamento por interface, enlaces ponto a ponto /30 | ✅ Concluído |

> Novos labs entram nesta tabela conforme eu os concluo.

---

## `03` / COMO CADA LAB É DOCUMENTADO

Cada lab fica na própria pasta, com dois arquivos principais:

| Arquivo | O que tem |
|:---|:---|
| `README.md` | Resumo rápido, topologia, o que eu fiz, as verificações e os problemas que encontrei |
| `enunciado-da-atividade.md` | Resumo, nas minhas palavras, do que a atividade pedia e do nível dela |

Estrutura do repositório:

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

> Os textos originais e os arquivos de atividade do curso são material da Cisco e não são publicados aqui. As explicações, os prints e as conclusões são meus.

---

## `04` / SOBRE MIM

Trabalho com operação de pagamentos e estou migrando para redes e segurança. Este repositório é o lado de redes desse trabalho — construído, testado e documentado por mim. Veja mais no [meu perfil](https://github.com/guilock).

```bash
$ echo "CONSTRUIR · TESTAR · VERIFICAR · DOCUMENTAR"
```
