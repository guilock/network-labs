# 06 — Serviços FTP e acesso remoto: Telnet × SSH

> **TL;DR:** Duas atividades guiadas do Módulo 16 (Serviços da Camada de Aplicação) do curso Conceitos Básicos de Redes. Registro leve, de propósito: foram atividades de seguir instrução e observar a saída — o valor está no que elas mostram, não em troubleshooting.

**Ferramenta:** Cisco Packet Tracer
**Status:** ✅ Concluído em 22/12/2026

---

## O que foi feito

**Usando serviços FTP** — servidor FTP em 209.165.200.226 (`ftp.pka`):

- Login no servidor a partir do prompt do PC (`ftp 209.165.200.226`), usuário `student`.
- `put sampleFile.txt` — upload de um arquivo pro servidor.
- `get` — download do arquivo de volta, com renomeação local.
- `delete` — remoção do arquivo do servidor.
- No log da conexão aparecem os códigos do protocolo: `220` (servidor pronto), `331` (pede a senha), `230` (login aceito). A conexão de controle é a porta 21; a transferência viaja pela conexão de dados (porta 20 no modo ativo; a atividade roda em modo passivo).

**Uso do Telnet e SSH** — roteador HQ em 64.100.1.1:

- Verificação de IP por DHCP (`ipconfig`) e ping pro roteador.
- `telnet 64.100.1.1` → **conexão fechada pelo host** (`[Connection to 64.100.1.1 closed by foreign host]`). O roteador não aceita Telnet.
- `ssh -l admin 64.100.1.1` → acesso aceito, prompt `HQ#`.

## O que fica dessas duas

- **Telnet e FTP são da mesma geração: texto puro, sem criptografia.** O lab de SSH mostra a resposta prática — o equipamento simplesmente recusa o protocolo inseguro e só aceita o criptografado.
- Os códigos numéricos do FTP (220/331/230) são a "conversa" da conexão de controle: dá pra diagnosticar onde uma conexão travou só lendo essa sequência.

## Arquivos

- `Usando_servi_os_FTP.pka` — atividade do servidor FTP.
- `Uso_do_Telnet_e_SSH.pka` — atividade de acesso remoto.

> Os textos originais e os arquivos de atividade do curso são material da Cisco. As explicações e as conclusões são minhas.
