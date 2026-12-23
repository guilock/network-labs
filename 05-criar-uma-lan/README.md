# Lab 05 — Criar uma LAN (Packet Tracer)

Cisco Networking Academy — Fundamentos de Redes.
Atividade: Packet Tracer — Criando uma LAN (nova filial / Branch Office). Concluída em 2026-12-20.

## Objetivo

- Conectar hosts e dispositivos de rede.
- Configurar dispositivos com endereçamento IPv4.
- Verificar a configuração dos dispositivos finais e a conectividade.
- Usar comandos de rede para exibir informações do host.

## Cenário

Uma nova filial está sendo aberta. Os dispositivos de rede já estão configurados; o trabalho é ligar e conectar os hosts, configurar o endereçamento IPv4 dos dispositivos finais e verificar o acesso a recursos locais e remotos.

## Tabela de endereçamento

| Dispositivo | Interface/Porta | Endereço IPv4 | Máscara |
|---|---|---|---|
| Admin PC | NIC | DHCP | N/D |
| Manager PC | NIC | DHCP | N/D |
| Printer | NIC | 192.168.1.100 | 255.255.255.0 |
| www.cisco.pt | NIC | 209.165.200.225 | N/D |

## Tabela de conexões

| Dispositivo | Interface/Porta | Conectado a | Interface/Porta |
|---|---|---|---|
| Office Router | G0/0 | ISP1 | G0/0 |
| Office Router | G0/1 | Switch | G0/1 |
| Admin PC | NIC (F/0) | Switch | F0/1 |
| Manager PC | NIC (F/0) | Switch | F0/2 |
| Printer | NIC (F/0) | Switch | F0/24 |

Cabos copper straight-through (diretos) em todas as conexões; luzes de link verdes após um breve intervalo.

## Parte 1 — Conectar e ligar

Dispositivos finais e o Office Router ligados pela guia Physical (botão liga/desliga; o modelo de switch usado não tem chave). Depois, cabeamento conforme a tabela acima.

## Parte 2 — Endereçamento IPv4

- Admin PC e Manager PC: IP Configuration em modo dinâmico — endereços via DHCP do Office Router, na rede `192.168.1.0/24` (`255.255.255.0`), com gateway padrão e DNS fornecidos.
- Printer: configuração manual/estática pela guia Config > FastEthernet0 — `192.168.1.100 / 255.255.255.0`. Impressora e servidor usam endereço fixo porque os outros dispositivos acessam eles por esse endereço.

Pergunta — por que os IPv4 são diferentes, mas máscara e gateway são iguais? Resposta registrada:

> Depende do dispositivo e da rede. Cada dispositivo deve ter seu IPV4 exclusivo. O Gateway padrão será o meio para comunicação com dispositivos fora da rede

Pergunta sobre o gateway da impressora — resposta registrada (versão atualizada da exportação, `Criar uma LAN(1).html`):

> Determinar verificando o endereço IP do roteador, ele será o Gateway padrão.

## Parte 3 — Verificação

- Ping dos dois PCs para a impressora: bem-sucedido — PCs e impressora ligados, conectados e endereçados.
- Navegador dos PCs para o servidor de internet, primeiro pelo IP e depois pela URL (`www.cisco.pt`, `209.165.200.225`).

Pergunta — conecta pelo IP, mas não pela URL: qual a causa? Resposta registrada:

> Problema no DNS

## Parte 4 — Comandos de rede

Pergunta — `ipconfig` vs. `ipconfig /all`: o que aparece a mais? Resposta registrada:

> No ipconfig /all vem algumas informações extras relacionadas ao DHCP

` tracert ` para a URL do servidor web — respostas registradas:

- Quantos roteadores no caminho? **2 roteadores identificados pelo IP.**
- Onde está o segundo roteador? **Na internet**

## Reflexão (resposta registrada)

Maior desafio ao configurar a rede de um escritório novo:

> - Cabeamento físico
> - Configurações de endereços IP

## Prints

### Vista física — ligando um host

Guia Physical de um host, com o botão liga/desliga em destaque (Parte 1):

![Vista física ligando um host](imagens/01-vista-fisica-ligando-host.png)

### Impressora com IP estático

Config > FastEthernet0 da Printer: Static, `192.168.1.100 / 255.255.255.0`, MAC `00D0.97E3.7797`. Ao fundo, a topologia Branch Office (Office Router, Switch, Admin PC, Manager PC, Printer e a nuvem Internet):

![Impressora configurada com IP estático 192.168.1.100](imagens/02-impressora-ip-estatico-192-168-1-100.png)

### Vista física do roteador

Guia Physical do roteador (Cisco 1941), módulos e botão liga/desliga (Parte 1):

![Vista física do roteador](imagens/03-vista-fisica-do-roteador.png)
