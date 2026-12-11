![network-labs — Laboratórios de redes · Cisco Packet Tracer](banner.png)

<div align="center">
# `network-labs`
 
**Laboratórios de redes, documentados passo a passo.**
 
[![Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-0D1117?style=for-the-badge&logo=cisco&logoColor=7CFF9B)](https://www.netacad.com/)
[![Labs](https://img.shields.io/badge/LABS-2-0D1117?style=for-the-badge&logoColor=7CFF9B&labelColor=173D26&color=0D1117)](#-laboratórios)
[![Status](https://img.shields.io/badge/STATUS-EM%20ANDAMENTO-0D1117?style=for-the-badge&labelColor=173D26&color=0D1117)](#-laboratórios)
 
</div>
---
 
## `01` / SOBRE
 
Este repositório reúne os laboratórios práticos que faço enquanto estudo redes. A maioria parte de atividades do curso de **conceitos básicos de redes** da Cisco Networking Academy, feitas no **Cisco Packet Tracer**.
 
Meu objetivo é registrar não só o que funcionou, mas **o que eu fiz, o que aprendi e onde errei**, de um jeito que qualquer pessoa consiga ler rápido.
 
---
 
## `02` / LABORATÓRIOS
 
| # | Laboratório | Ferramenta | Conceitos praticados | Status |
|:-:|:---|:---|:---|:-:|
| 01 | [Rede doméstica com roteador sem fio](01-rede-domestica/) | Packet Tracer | Cabeamento, DHCP, gateway padrão, Wi-Fi (SSID e WPA2) | ✅ Concluído |
| 02 | [NAT em um roteador sem fio](02-nat-roteador-sem-fio/) | Packet Tracer | NAT/PAT, IP público x privado, DHCP, gateway padrão, DNS | ✅ Concluído |
 
> Novos laboratórios entram nesta tabela conforme eu for concluindo.
 
---
 
## `03` / COMO CADA LAB É DOCUMENTADO
 
Cada laboratório fica em uma pasta própria, com dois arquivos principais:
 
| Arquivo | O que tem |
|:---|:---|
| `README.md` | Resumo rápido, topologia, o que eu fiz, o que aprendi e os problemas encontrados |
| `enunciado-da-atividade.md` | Resumo, com minhas palavras, do que a atividade pedia e do nível dela |
 
Estrutura do repositório:
 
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
 
> Os textos originais e os arquivos de atividade do curso são material da Cisco e não são publicados aqui. As explicações, os prints e as conclusões são minhas.
 
---
 
## `04` / SOBRE MIM
 
Estou construindo minha carreira na área de redes e segurança, estudando na prática e documentando tudo. Veja mais no [meu perfil](https://github.com/Guilock).
 
<div align="center">
```bash
$ echo "BUILD · TEST · LEARN · DOCUMENT"
```
 
</div>
