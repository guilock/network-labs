# Lab 01 · Rede doméstica com roteador sem fio

> Montar e configurar uma rede doméstica no Cisco Packet Tracer: cabeamento coaxial e Ethernet, um roteador Wi-Fi com DHCP e WPA2, e testes de conectividade até a "Internet".

**Origem:** atividade do curso de fundamentos de redes da Cisco Networking Academy (módulo 4.5). A documentação e as explicações abaixo foram escritas por mim.
**Ferramenta:** Cisco Packet Tracer
**Quer ver o que a atividade pedia?** Leia o [enunciado da atividade](enunciado-da-atividade.md).

---

## Resumo rápido

| | |
|:---|:---|
| **Objetivo** | Levar a internet de uma operadora de TV a cabo para dentro de uma casa, com 2 PCs cabeados, 1 laptop no Wi-Fi e uma TV |
| **O que eu fiz** | Conectei os dispositivos, configurei o roteador sem fio e testei o acesso a partir de cada dispositivo |
| **Conceitos praticados** | Cabos coaxial e Ethernet, DHCP, gateway padrão, WLAN (SSID), WPA2, boas práticas de senha |
| **Resultado** | Os dois PCs e o laptop alcançaram o servidor de teste, e a TV recebeu o sinal de vídeo |

## Topologia

![Topologia física da casa no Packet Tracer](Topologia-Fisica.png)

<!-- Se quiser, adicione também o print da visão Lógica do Packet Tracer:
![Topologia lógica](Topologia-Logica.png)
-->

---

## O que eu fiz

1. **Conectei os dispositivos.** O cabo coaxial da operadora passa por um divisor (splitter) que separa internet e TV. A internet vai para o modem a cabo, que se conecta ao roteador por um cabo Ethernet. Os dois PCs foram ligados ao roteador com cabos de rede.
2. **Configurei o roteador.** Abri a interface web no navegador, limitei o DHCP a 10 usuários e troquei a senha padrão de administração.
3. **Criei a rede Wi-Fi.** Ativei o rádio de 2,4 GHz, troquei o nome da rede (SSID) e protegi com WPA2 Personal.
4. **Testei a conectividade.** Conectei o laptop ao Wi-Fi e abri o servidor de teste nos três dispositivos.

> As senhas usadas no lab não são publicadas aqui de propósito. Em equipamento real, troco a senha padrão na instalação — ela é publicamente conhecida.

### Resultados dos testes

| Teste | Resultado |
|:---|:---|
| Laptop conectado ao Wi-Fi `MyHome` | ✅ Conectado ao ponto de acesso |
| Laptop alcança `skillsforall.srv` | ✅ Página carregou |
| PC do escritório alcança `skillsforall.srv` | ✅ Página carregou |
| PC do quarto recebe IP via DHCP e alcança `skillsforall.srv` | ✅ Página carregou |
| TV recebe o sinal de vídeo | ✅ Imagem exibida |

> O arquivo da atividade do Packet Tracer está neste mesmo diretório: `Configurar um Roteador sem fio e um cliente.pka` — a topologia e os testes acima vêm direto dele.

<details>
<summary><b>Detalhes: conexões e portas</b></summary>

<br/>

| Conexão | Tipo de cabo | Portas |
|:---|:---|:---|
| Divisor → Modem a cabo | Coaxial | Coaxial1 → Porta 0 |
| Divisor → TV | Coaxial | Coaxial2 → Porta 0 |
| Modem a cabo → Roteador | Ethernet (direto) | Porta 1 → Porta Internet |
| PC do escritório → Roteador | Ethernet (direto) | FastEthernet0 → GigabitEthernet 1 |
| PC do quarto → Roteador | Ethernet (direto) | FastEthernet0 → GigabitEthernet 2 |

</details>

<details>
<summary><b>Detalhes: endereçamento IP</b></summary>

<br/>

Os PCs e o laptop receberam os endereços automaticamente via DHCP, na faixa padrão da rede doméstica. Os endereços abaixo são os endereços típicos entregues pelo DHCP nessa ordem — o roteador fica com o primeiro endereço da rede e atua como gateway padrão para os demais dispositivos.

| Dispositivo | Conexão | Endereço IP | Máscara de sub-rede | Gateway padrão |
|:---|:---|:---|:---|:---|
| Roteador | - | 192.168.0.1 | 255.255.255.0 | - |
| PC do escritório | Cabeada | 192.168.0.2 | 255.255.255.0 | 192.168.0.1 |
| PC do quarto | Cabeada | 192.168.0.3 | 255.255.255.0 | 192.168.0.1 |
| Laptop | Wi-Fi | 192.168.0.4 | 255.255.255.0 | 192.168.0.1 |

> Rede: 192.168.0.0/24. O DHCP do roteador foi limitado a 10 endereços, então os dispositivos da casa recebem endereços dentro dessa faixa, sempre com gateway 192.168.0.1.

</details>

---

## Notas de trabalho

- Como a internet a cabo chega aos dispositivos, e por que o divisor separa o sinal de internet do sinal de vídeo.
- Que um roteador doméstico combina várias funções em um único aparelho: roteador, switch com portas cabeadas e ponto de acesso Wi-Fi.
- Como o **DHCP** entrega IP, máscara e gateway automaticamente, e o papel do **gateway padrão** para alcançar outras redes.
- Por que a segurança do Wi-Fi e a troca das senhas padrão importam, principalmente em áreas com muitas redes por perto.

## Problemas que encontrei

Não tive problemas técnicos para configurar a rede. Os erros apontados pelo verificador da atividade foram detalhes de digitação, como uma senha escrita diferente do que a atividade pedia. Corrigi e rodei o verificador de novo.

---

<sub>Da minha bancada de redes — os outros labs estão em [network-labs](../).</sub>
