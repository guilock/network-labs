# Lab 04 — Observar o fluxo de tráfego em uma rede roteada (Packet Tracer 14.3.3)

Cisco Networking Academy — Fundamentos de Redes, Módulo 14.
Atividade: Packet Tracer — Observar o fluxo de tráfego em uma rede roteada (XYZ LLC). Concluída em 2026-12-20.

## Objetivo

Comparar, no Modo de Simulação, o fluxo de tráfego antes e depois de separar os departamentos em redes IPv4 próprias:

- **Parte 1:** observar o tráfego em uma LAN não roteada (uma única rede para todos).
- **Parte 2:** reconfigurar a rede para roteamento entre LANs.
- **Parte 3:** observar o tráfego de novo, já na rede roteada.

## Cenário

A XYZ LLC cresceu e a rede com uma única rede IP para todos os departamentos ficou ineficiente, com atrasos perceptíveis. A demonstração serve de base para propor um design com redes separadas por departamento. Na topologia simplificada: hosts de Accounting, Finance e Sales ligados a switches, e o roteador Edge roteando entre a LAN e a internet (nuvem ISP).

## Parte 1 — LAN não roteada

Cache ARP do Sales 1 limpo (`arp -a`, `arp -d` se preciso) e ping do Sales 2 para o Sales 1 no Modo de Simulação.

Primeira PDU observada (resposta registrada na atividade):

- MAC de origem: `00E0.8FA9.B373`
- MAC de destino: `FFFF.FFFF.FFFF` (broadcast)
- IP de origem: `192.168.1.3`
- IP de destino: `192.168.1.5`

O MAC de destino é broadcast porque, com o cache ARP vazio, o host precisa primeiro fazer uma solicitação ARP para descobrir o MAC de destino. *(Explicação técnica da cena observada; a pergunta específica sobre o motivo do broadcast ficou sem resposta registrada na exportação — não é uma resposta dele.)*

Quem precisou processar a solicitação ARP (resposta registrada): **Finance 1 e 2, Accounting 1 e 2, e o Router** — ou seja, todos os hosts e a interface do roteador, mesmo o destino sendo vizinho da origem.

A nova PDU criada em Sales 2 era do tipo **ICMP** (primeira solicitação de echo do ping).

## Parte 2 — Reconfiguração para roteamento entre LANs

- Cabo Accounting ↔ Finance religado do switch Accounting para o roteador Edge, porta GigabitEthernet 1/0.
- Mesmo procedimento no link Finance ↔ Sales, na outra porta GigabitEthernet disponível.
- `ipconfig /renew` nos quatro hosts de Finance e Sales para pegarem os novos endereços via DHCP do Edge. Accounting ficou em `192.168.1.0/24`.

Redes resultantes (respostas registradas):

- Finance: `192.168.2.0/24`
- Sales: `192.168.3.0/24`

## Parte 3 — Rede roteada

Ping do Sales 2 para o Sales 1 de novo, com cache ARP vazio, no Modo de Simulação.

Quem recebeu os broadcasts ARP desta vez (resposta registrada): **Somente o Sales 1 e o roteador**.

## Observações principais

- Numa única rede, o broadcast ARP é processado por todos os hosts — com ~150 dispositivos, isso consome recursos da rede com tráfego que não é de trabalho.
- Separando por departamento, o broadcast fica contido na rede dele: o ARP do Sales só chega ao Sales 1 e à interface do roteador daquela rede.
- Benefício registrado da atividade para várias redes/sub-redes: contenção do tráfego nas partes relevantes da rede, sem afetar o desempenho das outras partes. *(Pergunta final sem resposta minha registrada na exportação — texto do gabarito da atividade.)*

## Prints

### PDU ARP em broadcast no switch Sales

PDU Information no dispositivo Sales: quadro Ethernet II `00E0.8FA9.B373 >> FFFF.FFFF.FFFF`, ARP Packet Src. IP `192.168.1.3`, Dest. IP `192.168.1.1` na leitura da janela, portas FastEthernet1/1 (entrada) e FastEthernet0/1 + GigabitEthernet4/1 (saída):

![PDU ARP em broadcast no switch Sales](imagens/01-pdu-arp-broadcast-no-switch-sales.png)

### Topologia roteada e configuração do Edge

Os três departamentos ligados direto ao Edge, cada um na sua rede. Na janela do Edge, os avisos de conflito DHCP mostram os gateways `192.168.1.1`, `192.168.2.1` e `192.168.3.1`:

![Topologia roteada e configuração do roteador Edge](imagens/02-topologia-roteada-e-config-do-edge.png)

### Topologia da XYZ LLC e janela da atividade

Topologia completa com a nuvem ISP e a janela da atividade (83% de conclusão naquele momento):

![Topologia da XYZ LLC e janela da atividade](imagens/03-topologia-xyz-llc-e-janela-da-atividade.png)
