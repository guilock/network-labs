# Prova do Módulo 13 — Atividade no Packet Tracer (Resumo Técnico)

Cisco Networking Academy — Fundamentos de Redes, prova de checkpoint do Módulo 13, tarefa prática no Packet Tracer.
Feita em 2026-12-18, na mesma sessão que fechou o Módulo 13.

## Topologia (como montada no arquivo da atividade)

- `PC0` (PC-PT) → `Switch0` (2960-24TT) → `R1` (Cisco 1841, Fa0/1)
- `R1` (Fa0/0) → `Switch2` (2960-24TT) → `R2` (Fa0/0)
- `R2` (Fa0/1) → `Switch1` (2960-24TT) → `Web Server` (Server-PT)

Dois segmentos roteados com um switch intermediário entre os roteadores — o endereçamento precisa ser lido por interface, não por dispositivo.

## Endereçamento lido do R2 durante a atividade

| Interface | Status | IPv4 | MAC |
|---|---|---|---|
| FastEthernet0/0 | Up | 10.0.1.2/30 | 0001.C972.4201 |
| FastEthernet0/1 | Up | 172.17.1.254/24 | 0001.C972.4202 |
| Vlan1 | Down | — | 0001.9756.6278 |

- O `/30` na Fa0/0 é um enlace no estilo ponto a ponto em direção ao R1 (dois endereços utilizáveis).
- `172.17.1.254/24` na Fa0/1 é o último endereço utilizável da LAN dele — a posição clássica de gateway para o segmento do Web Server.

## Print

Topologia final com a tabela de interfaces do R2 aberta, capturada no fim da atividade (2026-12-18):

![Topologia final da prova do Módulo 13 com dois roteadores e a tabela de interfaces do R2](images/01-exam-topology-two-routers.png)

## Observação

O arquivo `.pka` avaliado fica fora do repositório público (é um artefato de prova). Este resumo registra só a topologia e o endereçamento observados, para fins de estudo e revisão.
