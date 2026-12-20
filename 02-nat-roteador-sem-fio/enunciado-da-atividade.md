# Enunciado da atividade (resumo)

> Resumo, nas minhas palavras, do que a atividade pedia. O texto original faz parte do material da Cisco Networking Academy e não é reproduzido aqui.

[← Voltar ao resumo do lab](README.md)

---

## Sobre a atividade

| | |
|:---|:---|
| **Curso** | Fundamentos de redes, Cisco Networking Academy |
| **Módulo** | 12, gateways para outras redes (NAT) |
| **Ferramenta** | Cisco Packet Tracer |
| **Nível** | Atividade guiada: o roteador e a nuvem já estão na topologia; o aluno adiciona os PCs, configura o DHCP e examina o tráfego |
| **Entrega** | Tráfego HTTP do PC0 até o servidor, com a tradução NAT observada nos cabeçalhos do pacote |

## Cenário

Uma rede local com 4 PCs precisa alcançar um servidor na internet. Os PCs só têm endereços privados, que não cruzam a internet — então o roteador sem fio precisa traduzir esses endereços (NAT) na saída para a rede externa.

## Objetivos

1. Examinar a configuração de NAT em um roteador sem fio.
2. Configurar 4 PCs para conectar a um roteador sem fio com DHCP.
3. Examinar o tráfego que cruza a rede usando NAT.

---

## O que a atividade pedia

### Parte 1 · Examinar a configuração de acesso à rede externa
- [ ] Adicionar 1 PC e conectá-lo ao roteador sem fio com um cabo direto.
- [ ] Configurar o PC para receber IP via DHCP e anotar o endereço do gateway padrão.
- [ ] Abrir a página de configuração do roteador no navegador, usando o IP do gateway.
- [ ] Ver o endereço IP da conexão de internet, atribuído pelo ISP.
- [ ] Responder: esse endereço é público ou privado? **Resposta: público.**

### Parte 2 · Examinar as configurações da rede local
- [ ] Ver as informações da rede local (Local Network) na página do roteador.
- [ ] Ver as informações do servidor DHCP e a faixa de endereços que ele pode atribuir.
- [ ] Responder: esses endereços são públicos ou privados? **Resposta: privados.**

### Parte 3 · Conectar 3 PCs ao roteador sem fio
- [ ] Adicionar mais 3 PCs e conectá-los ao roteador com cabos diretos.
- [ ] Configurar cada PC para receber IP via DHCP.
- [ ] Conferir a configuração de IP de cada dispositivo com `ipconfig /all`.
- [ ] Lembrar: esses dispositivos recebem um endereço privado, e endereços privados não cruzam a internet — é por isso que a tradução NAT precisa acontecer.

### Parte 4 · Ver a tradução NAT no roteador sem fio
- [ ] Entrar no modo de simulação e filtrar os eventos para mostrar só TCP e HTTP.
- [ ] Criar uma PDU complexa: HTTP, do PC0 para o servidor `ciscolearn.nat.com`, porta de origem 1000, periódica a cada 120 segundos.
- [ ] Rodar a simulação e observar o fluxo do tráfego.

### Parte 5 · Ver as informações do cabeçalho do pacote
- [ ] Examinar os cabeçalhos do pacote entre o PC e o servidor web.
- [ ] Comparar os detalhes da PDU de entrada e de saída e observar a mudança no endereço IP de origem.
- [ ] Clicar em Check Results para verificar o trabalho.

---

## Habilidades cobertas

- NAT: o que é, por que existe e como traduz endereços privados em públicos
- Diferença entre endereços IP públicos e privados
- DHCP e gateway padrão
- DNS (o servidor usado pelo PC para resolver nomes)
- Leitura de cabeçalhos de pacote (IP de origem e de destino)
- Criação de PDU complexa e uso do modo de simulação do Packet Tracer
- Teste de conectividade com um servidor externo

## Resultado esperado

O tráfego HTTP do PC0 até o servidor `ciscolearn.nat.com` funcionando, com a tradução NAT observada no roteador: o IP de origem privado é trocado pelo endereço público na saída. O que eu fiz e aprendi nesta atividade está no [resumo do lab](README.md).
