---
title: Ferramentas Cliente DNS, Ficheiro hosts e Cache DNS
tipo: procedimento
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
capitulo: 5
bloco: 1
relevancia_exame: 5
fonte_aula: 01_MCIF_ASSI_1S2026-27_cap05_DNS_v2.pdf; Ficha 20
tags:
  - assi
  - dns
  - nslookup
  - host
  - dig
  - hosts
  - dnscache
aliases:
  - nslookup
  - Ficheiro hosts
  - Cache DNS Windows
  - host e dig Linux
atualizado: 2026-11-30
---

# Ferramentas Cliente DNS, Ficheiro hosts e Cache DNS

A interação prática com o DNS faz-se via utilitários CLI (`nslookup` em Windows/Unix; `host` e `dig` em Linux), enquanto a resolução local depende prioritariamente do **ficheiro `hosts`** e do serviço de cache **`dnscache`** no Windows.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: O ficheiro `hosts` fornece resolução estática local independente da rede e a cache DNS reduz latência; os clientes CLI permitem diagnosticar registos e interrogar servidores específicos.
> * **Porque importa (Forense / Segurança)**: O ficheiro `hosts` tem **prioridade sobre o DNS**, sendo alvo frequente de *DNS hijacking* local; a cache DNS (`ipconfig /displaydns`) é um artefacto volátil que expõe domínios resolvidos recentemente.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * Ao executar `nslookup -type=NS . 8.8.4.4`, o servidor DNS interrogado é **`8.8.4.4`** (`google-public-dns-b.google.com`) — o último argumento indica sempre o servidor DNS a consultar;
>   * No Windows, se o serviço **`dnscache`** estiver parado/desativado, **não existe cache DNS**; e mesmo após `ipconfig /flushdns`, o conteúdo de `hosts` é **sempre recarregado** na cache;
>   * Editar `hosts` no Windows exige privilégios de **Administrador** (auditável via `accesschk.exe hosts`), mas consultar DNS com `nslookup` **não** exige privilégios de administrador.

---

## 1. Utilitários CLI: `nslookup`, `host` e `dig`

### Windows / Unix — `nslookup`

| Objetivo | Comando |
| :--- | :--- |
| Consultar usando servidor DNS específico | `nslookup ulo.pt. 8.8.4.4` / `nslookup -type=MX ipleiria.pt. 9.9.9.9` |
| Obter os 13 *root servers* | `nslookup -type=NS . 1.1.1.1` (ou `8.8.4.4`) |
| Obter `SOA`, `MX`, `TXT`, `AAAA` ou combinado | `nslookup -q=SOA ipleiria.pt.` · `nslookup -type=NS,A a.root-servers.net` |
| Ver pacotes e cabeçalhos (*debug*) | `nslookup -debug ulo.pt.` |
| Modo interativo | `set type=soa` / `mx` / `A` / `AAAA` / `PTR` / `ANY` / `TXT` |

*(Ficha 20: o `nslookup` do Windows pode falhar em `TXT` em certas redes/configurações — usar `host` em Linux ou `nslookup.io`. Em `www.facebook.com`, o IPv6 contém o padrão `face:b00c`; em `www.google.com`, os IPs variam entre pedidos.)*

### Linux — `host` e `dig`

| Ferramenta | Comandos Essenciais |
| :--- | :--- |
| **`host`** | `host <nome>` (IP) · `host <IP>` (reverso) · `host -t <tipo> <domínio>` (`SOA`, `TXT`, `CAA`, `DNSKEY`) · `host -v <domínio>` (detalhado) · `host -la <domínio>` (*zone transfer*, geralmente bloqueado) · `host <domínio> <servidorDNS>` |
| **`dig`** | `dig [@<servidor>] [<nome>] [<tipo>]` (saída compatível com ficheiros `db`)<br/>Ex.: `dig @a.root-servers.net . ns` · `dig @9.9.9.9 google.com. CAA` · `dig +short yahoo.com. CAA` |

---

## 2. Ficheiro `hosts` e Cache DNS (`dnscache`)

* **Localização do ficheiro `hosts`** (por omissão apenas `127.0.0.1` e `::1` `localhost`):
  * **Windows (Vista/7/8/10/11)**: `%WinDir%\System32\Drivers\Etc\hosts` (edição requer Admin — `accesschk.exe hosts` mostra `RW` apenas para `SYSTEM` e `Administrators`; editável também via **PowerToys**);
  * **Linux**: `/etc/hosts`; **macOS**: `/private/etc/hosts`.
* **DNS Hijacking local**: adicionar `127.0.0.1 www.google.com` bloqueia ou desvia o domínio porque `hosts` tem **prioridade sobre o DNS**.
* **Cache DNS no Windows (`dnscache`)**:
  * Verificar estado do serviço: `sc queryex dnscache`
  * Inspecionar cache atual: `ipconfig /displaydns`
  * Limpar cache (recarregando `hosts`): `ipconfig /flushdns`

---

## Perguntas de revisão

1. **Na execução de `nslookup -type=NS . 8.8.4.4`, que servidor DNS foi empregue e o que devolve o comando?**

> [!success]- Ver Resposta
> Foi empregue o servidor DNS público da Google **`8.8.4.4`** (`google-public-dns-b.google.com`), indicado como último argumento. O comando devolve (como *Non-authoritative answer*) os 13 *root servers* (`a` a `m.root-servers.net`).

2. **Porque é que uma entrada maliciosa em `%WinDir%\System32\Drivers\Etc\hosts` persiste após `ipconfig /flushdns`?**

> [!success]- Ver Resposta
> Porque o ficheiro `hosts` tem prioridade sobre a resolução DNS externa e a cache do Windows (`dnscache`) é sempre recarregada com o conteúdo de `hosts` após a limpeza.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Arquitetura DNS, Root Servers, Registos e Domínio Invertido]] | `mesmo bloco` |
| **Seguinte** | [[TLDs, Punycode (IDN), Ataques Homográficos e TLDs Comerciais]] | `muda para Bloco 02` |
| **Índice** | [[Capítulo 5 - DNS e Certificados Digitais]] · [[00 ASSI]] | `Bloco 01` |

### Conceitos Relacionados

* [[Serviços Windows]] · `ASSI · Cap. 1`
* [[Diretrizes de Manuseamento - Identificação, Preservação, Isolamento e Correlação]] · `AFD1 · Cap. 1`
* [[WHOIS, DNS, Networking Footprinting e Engenharia Social]] · `COD1 · Cap. 3`
