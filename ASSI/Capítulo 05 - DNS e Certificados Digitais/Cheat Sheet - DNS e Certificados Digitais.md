---
title: Cheat Sheet - DNS e Certificados Digitais
tipo: cheatsheet
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
capitulo: 5
fonte_aula: 01_MCIF_ASSI_1S2026-27_cap05_DNS_v2.pdf; 02_MCIF_ASSI_1S2026-27_cap05_Certificados_digitais_v2.pdf; Fichas 20–22
tags:
  - assi
  - cheatsheet
  - dns
  - certificados-digitais
  - pki
  - whois
  - rdap
  - dnssec
  - ocsp
  - crlite
aliases:
  - Cheat Sheet Capítulo 5 ASSI
  - Cheat Sheet DNS e Certificados Digitais
atualizado: 2026-11-30
---

# Cheat Sheet — DNS e Certificados Digitais (ASSI Cap. 5)

Guia de consulta rápida do [[Capítulo 5 - DNS e Certificados Digitais]] (188 slides + Fichas 20–22).

> [!IMPORTANT] Foco Prioritário para Exame (Época Normal — Provas 2023–24)
> * **Incidência Crítica (Nível 5)**: **Arquitetura DNS** (servidor principal vs. secundário vs. cache, 13 *root servers* `a..m.root-servers.net`, registos `NS`, `MX`, `CAA` — já saiu em Grupo II); **Clientes CLI** (`nslookup -type=...`, `dig +short`); **DoH e DoT** (segurança, MITM, sobrecarga face a UDP); **Abuso de DNS** (serviço não bloqueável e **exfiltração de dados via DNS** — já saiu em Grupo II).

---

## 1. Limites, Portos e Protocolos

| Protocolo / Mecanismo | Porto / Limite | Regra de Exame |
| :--- | :---: | :--- |
| **DNS (Clássico)** | UDP / TCP `53` | Limite UDP `512` octetos (fallback para TCP se maior) |
| **Hierarquia DNS** | `127` níveis / `63` B nó / `255` B FQDN | Medido em **octetos** (devido a **IDN/Unicode**) |
| **Root Servers** | `13` (`a`–`m.root-servers.net`) | 13 IPs IPv4 cabiam em `512 B` UDP; escalados via **Anycast + BGP** |
| **WHOIS** / **RDAP** | TCP `43` / `HTTPS` (`443`) | WHOIS = texto simples sem TLS · RDAP = **JSON** normalizado + TLS + Unicode |
| **DoT** / **DoH** | TCP/TLS `853` / `HTTPS` `443` | DoT fácil de bloquear; DoH resiliente; **ambos gastam mais recursos que UDP** e DoH **não dá privacidade total** |
| **DNSSEC** | UDP / TCP `53` | Garante **autenticidade/integridade**; **NÃO cifra** (respostas `>512 B` → TCP) |

---

## 2. Registos DNS (`RFC 1035`) e Domínio Invertido

| Tipo | Função | Armadilha |
| :--- | :--- | :--- |
| **`SOA`** | Autoridade única da zona (`MNAME`, `RNAME`, `SERIAL`, `REFRESH`, `RETRY`, `EXPIRE`, `MINIMUM`) | Apenas **1 por zona**; `RNAME` troca `@` por `.` |
| **`NS`** | Servidores de nomes da zona | Contém sempre **FQDN**, nunca IP |
| **`A` / `AAAA` / `CNAME`** | IPv4 / IPv6 / Alias (nome → nome) | `A` é o RR mais comum |
| **`PTR`** | Inverso: IP → Nome | IPv4: `in-addr.arpa` · IPv6: `ip6.arpa` (32 nibbles invertidos) |
| **`MX`** | Servidores de email | **Menor número = maior prioridade** (`0` > `10`) |
| **`TXT`** | SPF, DKIM, posse de domínio, `hashlookup.circl.lu` | Usado como C2 por malware (`ViperSoftX`) |
| **`CAA`** | CAs autorizadas a assinar certificados do domínio | Ex.: `dig +short yahoo.com. CAA` → `0 issue "digicert.com"` |

---

## 3. Comandos Essenciais

| Ferramenta | Comando-Chave | Objetivo |
| :--- | :--- | :--- |
| **`nslookup`** | `nslookup -type=NS . 8.8.4.4` | Listar 13 *root servers* usando o servidor DNS `8.8.4.4` |
| **`nslookup`** | `nslookup -type=MX ipleiria.pt. 9.9.9.9` · `-debug` | Consultar `MX` via Quad9 / depurar resposta |
| **`host` / `dig`** | `host -t CAA google.com. 1.1.1.1` · `dig @a.root-servers.net . ns` | Consultas DNS em Linux (`dig +short ... CAA`) |
| **Cache DNS Win** | `sc queryex dnscache` · `ipconfig /displaydns` · `/flushdns` | Estado do serviço / ver cache / limpar (recarrega `hosts`) |
| **`dnstwist`** | `python3 dnstwist.py -r ipleiria.pt` | Listar apenas variantes **registadas** (em `venv`) |
| **DoH (`curl`)** | `curl -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=example.com&type=AAAA'` | Consulta DoH em JSON |
| **Cert Stores** | `certmgr` (User) · `certlm` (System) · `/etc/ssl/certs` (Linux) | Windows guarda certificados no **Registry**; Firefox usa store própria |
| **`sigcheck`** | `sigcheck -t -c` · `-tu -c` · **`-tv -c`** | System Store / User Store / **Root CAs não autorizados pela Microsoft** |
| **`certutil`** | `certutil -dump a.crt` · `-hashfile f SHA256` · `-encode`/`-decode` | Inspecionar certificado, hashes e Base64/Hex |

---

## 4. Armadilhas Frequentes de Exame

1. **Servidor secundário vs. cache**: o **secundário** é réplica da zona do primário (transferência de zona); **não** é um servidor de cache.
2. **Ficheiro `hosts`**: `%WinDir%\System32\Drivers\Etc\hosts` (Win), `/etc/hosts` (Linux) — tem **prioridade sobre o DNS** e persiste na cache após `ipconfig /flushdns`.
3. **TLDs e Phishing**: `XN--` = Punycode (ataques homográficos); `.zip` + `@` (`github.com/.../@v15.zip` → host **`v15.zip`**); `.tv` (Tuvalu), `.ai` (Anguilla), `.io` (BIOT), `.tk` (Tokelau/Freenom).
4. **Bitsquatting**: *bit flip* em memória (`i` `0x69` → `a` `0x61`), diferente de erro humano (*typosquatting*).
5. **Ataques DNS**: Cache Poisoning ($2^{32}$ → 2020 ICMP $2^{16}+2^{16}$ → 2025 `CVE-2025-40780` BIND); DNS não pode ser bloqueado → exfiltração (`Invoke-DNSteal`, `DNSExfiltrator`, `ViperSoftX`); **Cache Probing** usa **`RD = 0`** (Pegasus).
6. **Revogação e CT**: **OCSP Stapling** evita latência e fuga de privacidade do OCSP; **Filtro de Bloom / `CRLite`** tem **0% falsos negativos**, admite falsos positivos e não remove elementos; **CT** usa logs *append-only* (*Merkle tree*) + **SCT** + `crt.sh`.

---

## Navegação

* [[Capítulo 5 - DNS e Certificados Digitais|Voltar ao MOC do Capítulo 5]]
* [[00 ASSI|Voltar ao MOC Geral de ASSI]]
* [[Home|Voltar ao Hub Central do MCIF]]
