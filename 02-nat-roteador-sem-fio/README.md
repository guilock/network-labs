# Lab 02 · NAT em um roteador sem fio

> Quatro PCs com endereços privados atrás de um roteador sem fio, alcançando um servidor na internet: o NAT traduz o endereço de origem privado para o endereço público do roteador na saída — e faz o inverso na volta.

**Origem:** atividade do curso de fundamentos de redes da Cisco Networking Academy (módulo 12, gateways para outras redes). A documentação e as explicações abaixo foram escritas por mim.
**Ferramenta:** Cisco Packet Tracer
**Data:** 10 dez 2026
**Quer ver o que a atividade pedia?** Leia o [enunciado da atividade](enunciado-da-atividade.md).

---

## Resumo rápido

| | |
|:---|:---|
| **Objetivo** | Entender na prática como o NAT permite que vários PCs com IPs privados alcancem a internet usando um único IP público |
| **O que eu fiz** | Conectei 4 PCs ao roteador sem fio com DHCP, conferi os endereços que eles receberam e acompanhei um pacote HTTP até o servidor `ciscolearn.nat.com` no modo de simulação, comparando o IP de origem antes e depois do roteador |
| **Conceitos praticados** | NAT/PAT, IP público vs. privado, DHCP, gateway padrão, DNS, cabeçalhos de pacote (IP de origem e de destino), PDU complexa, modo de simulação |
| **Resultado** | Atividade concluída às 20:57 — "Congratulations! You completed the activity." O tráfego HTTP do PC0 para o servidor foi marcado como Successful |

## Topologia

![Topologia no modo de simulação: 4 PCs conectados ao roteador sem fio, que se conecta à nuvem (ISP) e ao servidor ciscolearn.nat.com](04-simulacao.png)

- **PC0, PC1, PC2 e PC3** conectados ao roteador sem fio por cabos Ethernet.
- **Roteador sem fio** conectado à nuvem (o ISP) e, por meio dela, ao servidor web **ciscolearn.nat.com** (209.165.200.228).

---

## O que eu fiz

1. **Conectei o PC0 ao roteador e ativei o DHCP.** O PC recebeu o endereço **192.168.1.100**, máscara 255.255.255.0, gateway padrão **192.168.1.1** e DNS **209.165.200.226** — conferido com `ipconfig /all`.

   ![ipconfig /all no PC0: IPv4 192.168.1.100, gateway 192.168.1.1, servidor DHCP 192.168.1.1 e DNS 209.165.200.226](02-ipconfig-pc0.png)

2. **Abri a página do roteador** (`http://192.168.1.1`, com as credenciais padrão do lab) e conferi a aba **Status**: rede local 192.168.1.1/24, servidor DHCP ativado, com pool de **192.168.1.100 a 192.168.1.149**. Respondi às perguntas da atividade: o endereço da porta Internet, atribuído pelo ISP, é **público**; os endereços da rede local são **privados**.

   ![Página de Status do roteador: IP 192.168.1.1, DHCP ativado, pool de 192.168.1.100 a 192.168.1.149](01-status-roteador.png)

3. **Conectei mais 3 PCs (PC1, PC2 e PC3)** ao roteador, todos configurados para receber IP via DHCP.

4. **Criei uma PDU complexa no modo de simulação:** HTTP, do PC0 para o servidor `ciscolearn.nat.com` (209.165.200.228), porta de origem 1000, porta de destino 80, periódica a cada 120 segundos. Filtrei os eventos para mostrar só TCP e HTTP.

   ![Criação da PDU complexa: HTTP, destino 209.165.200.228, porta de origem 1000, periódica a cada 120 s](03-pdu-complexa.png)

5. **Acompanhei o tráfego e examinei os cabeçalhos.** Na lista de eventos, o pacote sai do PC0, passa pelo roteador, cruza a nuvem e chega ao servidor — e a resposta volta pelo mesmo caminho. Comparando os detalhes da PDU de entrada e de saída no roteador, o **IP de origem muda**: dentro da rede local ele é o privado 192.168.1.100; depois do roteador, é o endereço público atribuído pelo ISP. Isso é a tradução do NAT acontecendo.

   ![Resultado da atividade concluída no Packet Tracer](05-resultado.png)

> As credenciais usadas no lab não são publicadas aqui de propósito. Em equipamento real, troco a senha padrão na instalação — ela é publicamente conhecida.

### Resultados dos testes

| Teste | Resultado |
|:---|:---|
| PC0 recebe IP via DHCP (192.168.1.100) | ✅ Endereço, gateway e DNS corretos |
| PC0 abre a página do roteador (192.168.1.1) | ✅ Status e DHCP conferidos |
| PC1, PC2 e PC3 recebem IPs via DHCP | ✅ Conectados ao roteador |
| PDU HTTP do PC0 para `ciscolearn.nat.com` | ✅ Successful (TCP) |
| Tradução NAT observada no cabeçalho do pacote | ✅ IP de origem muda no roteador |
| Atividade concluída | ✅ "Congratulations! You completed the activity." (20:57) |

> O arquivo da atividade do Packet Tracer está neste mesmo diretório: `Examinando o NAT em um roteador sem fio.pka` — a topologia e os testes acima vêm direto dele.

<details>
<summary><b>Detalhes: endereçamento IP</b></summary>

<br/>

| Dispositivo | Endereço IP | Máscara de sub-rede | Gateway padrão | Observação |
|:---|:---|:---|:---|:---|
| Roteador (rede local) | 192.168.1.1 | 255.255.255.0 | - | DHCP ativado, pool 192.168.1.100–192.168.1.149 |
| PC0 | 192.168.1.100 | 255.255.255.0 | 192.168.1.1 | Recebido via DHCP; DNS 209.165.200.226 |
| PC1, PC2 e PC3 | Pool DHCP (192.168.1.100–149) | 255.255.255.0 | 192.168.1.1 | Recebidos via DHCP |
| ciscolearn.nat.com | 209.165.200.228 | - | - | Servidor web de destino |

> Rede local: 192.168.1.0/24 (endereços privados). O endereço público é o da porta Internet do roteador, atribuído pelo ISP — é o único que aparece na internet em nome de toda a rede local.

</details>

<details>
<summary><b>Notas de trabalho</b></summary>

<br/>

- **Um endereço privado não cruza a internet.** A rede 192.168.1.0/24 só existe dentro da LAN. Sem NAT, o pacote do PC0 chegaria à internet com um endereço de origem que nenhum roteador de fora saberia responder — a resposta nunca voltaria.
- **O roteador é gateway e tradutor ao mesmo tempo.** Todo o tráfego de saída passa por ele, e ele troca o IP de origem privado pelo público na saída (e desfaz a troca na resposta). É por isso que uma casa inteira navega com um único IP público.
- **DHCP e NAT trabalham juntos.** O roteador entrega os IPs privados aos PCs e traduz na saída — o PC só precisa do gateway e do DNS para "estar na internet".
- **O modo de simulação mostra a tradução acontecendo.** Comparar a PDU de entrada com a de saída no roteador torna visível a troca do endereço de origem — esse é o ponto central da atividade.

</details>
