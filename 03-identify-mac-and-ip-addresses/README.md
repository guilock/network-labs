# Lab 03 — Identificar endereços MAC e IP (Packet Tracer 13.1.3)

Cisco Networking Academy — Fundamentos de Redes, Módulo 13 (O processo ARP).
Atividade: Packet Tracer 13.1.3 — Identificar endereços MAC e IP. Concluída em 2026-12-18.

## Objetivo

Acompanhar quadros Ethernet e pacotes IPv4 salto a salto no Modo de Simulação do Packet Tracer e registrar como o endereçamento da Camada 2 (MAC) e da Camada 3 (IPv4) se comporta em dois casos:

- **Parte 1:** comunicação dentro da mesma rede local (sem gateway envolvido).
- **Parte 2:** comunicação com uma rede remota (por meio do gateway padrão).

Nenhuma configuração de dispositivo foi necessária. O trabalho é inspeção de PDU — abas OSI Model e PDU Details — em cada salto.

## Endereçamento usado na atividade

- LAN local `172.16.31.0/24` — host de origem `172.16.31.3` (MAC `0060.7036.2849`), destino local `172.16.31.2`.
- LAN remota `10.10.10.0/24` — host remoto `10.10.10.2`, alcançado por meio do roteador. A interface do roteador voltada para a LAN local é a FastEthernet1/0, MAC `00D0:BA8E:741A`.

## Parte 1 — Comunicação local (`ping 172.16.31.3` → `172.16.31.2`)

| No dispositivo | MAC de origem | MAC de destino | IPv4 de origem | IPv4 de destino |
|---|---|---|---|---|
| 172.16.31.3 | 0060.7036.2849 | 000C:85CC:1DA7 | 172.16.31.3 | 172.16.31.2 |
| Switch 2 | 0060.7036.2849 | 000C:85CC:1DA7 | N/A | N/A |
| 172.16.31.2 (entrada) | 000C:85CC:1DA7 | 000C:85CC:1DA7 | 172.16.31.3 | 172.16.31.2 |
| 172.16.31.2 (saída) | 0060.7036.2849 | 0060.7036.2849 | 172.16.31.2 | 172.16.31.3 |

Observações:

- O switch encaminha o quadro sem mudar nenhum endereço. Os campos IPv4 aparecem como N/A no switch porque ele não processa o pacote da Camada 3.
- Pergunta de acompanhamento (passo f): nos Detalhes da PDU de Saída no destino, os endereços de origem e destino estão trocados tanto no quadro quanto no pacote, porque aquela PDU é a resposta do echo ICMP voltando para 172.16.31.3. *(Resposta registrada na atividade.)*

## Parte 2 — Comunicação remota (`ping 172.16.31.3` → `10.10.10.2`)

Pergunta do passo d: qual dispositivo e interface são donos do MAC de destino `00D0:BA8E:741A` mostrado no host de origem? **O roteador, interface FastEthernet1/0** — para um destino remoto, o quadro é endereçado ao gateway padrão, não ao host final. *(Resposta registrada na atividade.)*

Caminho da requisição de echo:

| No dispositivo | MAC de origem | MAC de destino | IPv4 de origem | IPv4 de destino |
|---|---|---|---|---|
| 172.16.31.3 | 0060.7036.2849 | 00D0:BA8E:741A | 172.16.31.3 | 10.10.10.2 |
| Switch 2 | 0060.7036.2849 | 00D0:BA8E:741A | N/A | N/A |
| Roteador (entrada) | 0060.7036.2849 | 00D0:BA8E:741A | 172.16.31.3 | 10.10.10.2 |
| Roteador (saída) | 00D0:588C:2401 | 0060:2F84:4AB6 | 172.16.31.3 | 10.10.10.2 |
| Switch 1 | 00D0:588C:2401 | 0060:2F84:4AB6 | N/A | N/A |
| Access Point | N/A | N/A | N/A | N/A |
| 10.10.10.2 (entrada) | 0060:2F84:4AB6 | 00D0:588C:2401 | 10.10.10.2 | 172.16.31.3 |

Caminho da resposta de echo:

| No dispositivo | MAC de origem | MAC de destino | IPv4 de origem | IPv4 de destino |
|---|---|---|---|---|
| 10.10.10.2 | 0060:2F84:4AB6 | 00D0:588C:2401 | 10.10.10.2 | 172.16.31.3 |
| Access Point | N/A | N/A | N/A | N/A |
| Switch 1 | 0060:2F84:4AB6 | 00D0:588C:2401 | 10.10.10.2 | 172.16.31.3 |
| Roteador (entrada) | 0060:2F84:4AB6 | 00D0:588C:2401 | 10.10.10.2 | 172.16.31.3 |
| Roteador (saída) | 00D0.BA8E.741A | 0060.7036.2849 | 10.10.10.2 | 172.16.31.3 |
| Switch 2 | 00D0.BA8E.741A | 0060.7036.2849 | N/A | N/A |
| 172.16.31.3 | 00D0.BA8E.741A | 0060.7036.2849 | 10.10.10.2 | 172.16.31.3 |

> **Nota de leitura:** a página exportada do curso mistura um gabarito desatualizado (versões antigas da atividade, 5.3.1.3 / 9.1.3) nas últimas linhas destas tabelas — por exemplo, host de origem `172.16.31.5` e MAC `00D0:D311:C788`, e os dispositivos do caminho de ida repetidos no fim da tabela de volta. As tabelas acima usam os valores realmente observados nesta execução: host de origem `172.16.31.3` (MAC `0060.7036.2849`) e, no caminho de volta, o quadro sai do roteador para o **Switch 2** e termina em **172.16.31.3**.

## Observações principais

- Os endereços MAC são reescritos no roteador; o IPv4 de origem e de destino permanece o mesmo de ponta a ponta.
- O roteador é o único ponto onde o endereçamento MAC muda entre as redes 10.10.10.0/24 e 172.16.31.0/24.
- Switches não mudam nenhum endereço. Na captura simplificada, a linha do Access Point é N/A; no lado sem fio, ele reempacota os quadros como 802.11.
- Na resposta de echo ("pong"), os endereços de origem e destino trocam.

## Perguntas de reflexão (respostas como registradas na atividade)

1. **Quais tipos de mídia foram usados para conectar os dispositivos?** Cabo de par trançado, Wi-Fi/sem fio, Serial DTE.
2. **Os cabos mudaram a forma como as PDUs foram tratadas?** Não.
3. **O Access Point sem fio fez alguma coisa com as PDUs que recebeu?** Resposta registrada truncada na exportação ("Não, …").
4. **O Access Point mudou o endereçamento da PDU?** Não.
5. **Qual foi a camada OSI mais alta que o Access Point usou?** Camada 3. *(Como registrado — vale revisar antes de publicar.)*
6. **Em qual camada OSI os cabos e os Access Points operam?** Camada 1.
7. **Na aba PDU Details, qual endereço MAC apareceu primeiro: origem ou destino?** Origem. *(Como registrado — vale revisar antes de publicar.)*
8. **O que significam os X vermelhos e os checks verdes nas PDUs?** Não registrado na exportação.
9. **Onde os endereços MAC mudaram de repente quando a PDU cruzou entre as redes 10 e 172?** No roteador.
10. **Qual dispositivo usa endereços MAC que começam com 00D0:BA?** Resposta registrada: 10.10.10.2. *(Como registrado — vale revisar: na Parte 2, o endereço 00D0:BA8E:741A pertence à FastEthernet1/0 do roteador.)*
11. **A quem pertencem os demais endereços MAC?** Aos dispositivos finais.
12. **Os endereços IPv4 de envio/recebimento foram mudados em alguma das PDUs?** Não registrado na exportação.
13. **Depois da resposta do ping ("pong"), o que acontece com os endereços de origem e destino?** Eles trocam.
14. **Por que as interfaces do roteador fazem parte de duas redes IP diferentes?** Para conectar redes diferentes.
15. **Quais redes IP o roteador conecta?** Não registrado na exportação.

## Prints

### Informações da PDU em 10.10.10.2 (Echo Request e Reply do ICMP)

Requisição de echo ICMP de entrada (Tipo 8, de `172.16.31.3`) e resposta de echo de saída (Tipo 0, de volta para `172.16.31.3`) lado a lado na aba OSI Model:

![Informações da PDU em 10.10.10.2 mostrando a requisição de echo ICMP de entrada e a resposta de echo de saída](images/01-pdu-info-echo-reply-at-remote-host.png)

### Detalhes da PDU de Saída no salto sem fio (quadro 802.11)

Endereços do quadro 802.11 e cabeçalho IPv4 (origem `10.10.10.2`, destino `172.16.31.3`, TTL 128, protocolo ICMP):

![Detalhes da PDU de Saída no salto sem fio mostrando o quadro 802.11 e o cabeçalho IPv4](images/02-outbound-pdu-details-80211-frame.png)

### Topologia do lab no Modo de Simulação

Capturando PDUs salto a salto nas duas LANs:

![Topologia do lab no Modo de Simulação durante a captura de PDUs salto a salto](images/03-simulation-mode-lab-topology.png)
