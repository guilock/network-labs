# 07 — Uso do comando ping

> **TL;DR:** Atividade guiada do Módulo 17 (Utilitários de teste de rede) do curso Conceitos Básicos de Redes. Registro leve: configurar o endereçamento do PC2 e usar o `ping` pra confirmar que a rede inteira conversa — do PC até a "internet" simulada.

**Ferramenta:** Cisco Packet Tracer
**Status:** ✅ Concluído em 23/12/2026

---

## O que foi feito

Topologia: 4 PCs ligados a um roteador sem fio (PC1 e PC2 por Wi-Fi, PC3 e PC4 por cabo), e o roteador ligado à nuvem "The Internet".

- **IP estático no PC2** (interface Wireless0): `192.168.1.102/24`, gateway padrão `192.168.1.1` (o roteador sem fio) e servidor DNS configurado.

![Configuração de IP estático do PC2](images/01-config-ip-estatico-pc2.png)

- **Testes de conectividade com `ping`** entre os dispositivos da rede local e pro gateway, confirmando que cada trecho respondia.
- **Validação final no navegador do PC2:** acesso a `http://www.cisco.pka` carregou a página — ou seja, além do ping responder, o DNS resolveu o nome e o tráfego saiu pela rede até o destino.

![PC2 acessando www.cisco.pka pelo navegador](images/02-acesso-web-cisco-pka.png)

## O que fica dessa

- O `ping` testa o caminho em camadas: se o gateway responde mas o site não abre, o problema está além do roteador (rota ou DNS), não no PC.
- Pingar o IP e depois abrir pelo nome separa as falhas: IP responde + nome não abre = problema de DNS, não de conectividade.

## Arquivos

- `Uso_do_comando_ping.pka` — atividade do Módulo 17.
- `images/01-config-ip-estatico-pc2.png` — configuração de IP estático do PC2.
- `images/02-acesso-web-cisco-pka.png` — acesso web validando conectividade e DNS.

> Os textos originais e os arquivos de atividade do curso são material da Cisco. As explicações e as conclusões são minhas.
