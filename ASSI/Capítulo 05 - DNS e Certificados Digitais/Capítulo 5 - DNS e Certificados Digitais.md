---
title: Capítulo 5 - DNS e Certificados Digitais
tipo: indice
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
capitulo: 5
fonte_aula: 01_MCIF_ASSI_1S2026-27_cap05_DNS_v2.pdf; 02_MCIF_ASSI_1S2026-27_cap05_Certificados_digitais_v2.pdf; Fichas 20, 21 e 22
tags:
  - moc
  - assi
  - dns
  - certificados-digitais
  - pki
  - whois
  - rdap
  - dnssec
  - ocsp
  - crlite
aliases:
  - Capítulo 5 ASSI
  - MOC Capítulo 5 ASSI
  - DNS e Certificados Digitais ASSI
atualizado: 2026-11-30
---

# Capítulo 5 — DNS e Certificados Digitais

Mapa de estudo do **Capítulo 5** de [[00 ASSI|ASSI]] (Prof. Patrício Domingues), cobrindo **188 diapositivos** (Parte 1 — DNS: 144 slides; Parte 2 — Certificados Digitais: 44 slides) e as **Fichas Práticas 20, 21 e 22**, sintetizados em **7 notas essenciais** e **1 Cheat Sheet de revisão rápida** (com ponte direta para [[Assinaturas Digitais, PKI e GnuPG]] em `Comum/`).

> [!TIP] Guia de Consulta Rápida
> Para limites/portos DNS, registos (`SOA`, `MX`, `TXT`, `CAA`), comandos (`nslookup`, `host`, `dig`, `dnstwist`, `sigcheck`, `certutil`) e armadilhas de exame num só ecrã, consulta a **[[Cheat Sheet - DNS e Certificados Digitais]]**.

```mermaid
flowchart LR
    B1["Bloco 01<br/>Fundamentos, Registos<br/>e CLI/hosts"] --> B2["Bloco 02<br/>TLDs, WHOIS/RDAP<br/>e Domain Squatting"]
    B2 --> B3["Bloco 03<br/>Ataques DNS, Malware<br/>e DNSSEC/DoT/DoH"]
    B3 --> B4["Bloco 04<br/>Certificados, Stores,<br/>OCSP/CRLite e CT"]
```

---

## 1. Fundamentos e CLI DNS (`01 - Fundamentos e CLI DNS`)

| Nota | Slides / Fichas | Foco Principal |
| :--- | :---: | :--- |
| [[Arquitetura DNS, Root Servers, Registos e Domínio Invertido]] | P1: 1–45, 78–83; F20 | Limites em octetos (`127`/`63`/`255`), primário/secundário/cache, recursiva vs. iterativa, UDP/TCP `53` (`512 B`), 13 *root servers*/Anycast, registos (`SOA`, `NS`, `A`/`AAAA`, `PTR`, `CNAME`, `MX`, `TXT`/`hashlookup`, `CAA`), domínio invertido e DNS abertos (`DNS4EU`, Quad9). |
| [[Ferramentas Cliente DNS, Ficheiro hosts e Cache DNS]] | P1: 30–36, 42, 84–91; F20 | `nslookup`, `host`, `dig`, ficheiro `hosts` (Win/Linux/macOS, `accesschk`) e `dnscache` (`sc queryex`, `ipconfig /displaydns`, `/flushdns`). |

---

## 2. TLDs, WHOIS-RDAP e Squatting (`02 - TLDs, WHOIS-RDAP e Squatting`)

| Nota | Slides / Fichas | Foco Principal |
| :--- | :---: | :--- |
| [[TLDs, Punycode (IDN), Ataques Homográficos e TLDs Comerciais]] | P1: 47–62; F21 | Lista IANA, alargamento 2014, IDN/Punycode (`XN--`), ataques homográficos (Cirílico/Unicode), perigos `.zip` (`@`), e ccTLDs `.tv`, `.ai`, `.io`, `.tk`. |
| [[WHOIS vs RDAP e Domain Squatting (Typosquatting, Bitsquatting e dnstwist)]] | P1: 63–77; F21 | WHOIS (TCP `43`) vs. RDAP (`HTTPS`/`JSON`), RGPD, `whois`/`WhoisThisDomain`, cybersquatting, typosquatting, bitsquatting (*bit flip*) e `dnstwist -r`. |

---

## 3. Segurança e Abuso de DNS (`03 - Segurança e Abuso de DNS`)

| Nota | Slides | Foco Principal |
| :--- | :---: | :--- |
| [[Ataques ao DNS e Abuso por Malware]] | P1: 92–124, 128–132 | Cache Poisoning ($2^{32}$, 2020 ICMP, `CVE-2025-40780`), amplificação UDP, NXDOMAIN, Hijacking (`coinhive`, BGP, `nic.br`), DGA (`Sunburst`), túneis/exfiltração (`Invoke-DNSteal`, `DNSExfiltrator`, `ViperSoftX`), `polyfill.io`, DNS Passivo e Cache Probing (`RD=0`, Pegasus). |
| [[Segurança e Privacidade no DNS (DNSSEC, DoT e DoH)]] | P1: 125–127, 133–140 | DNSSEC (autenticidade sem cifração, `>512 B`), `dnscrypt`, DoT (`853`) vs. DoH (`443`, `curl`), limitações de privacidade e app `1.1.1.1`. |

---

## 4. Certificados Digitais (`04 - Certificados Digitais`)

| Nota | Slides / Fichas | Foco Principal |
| :--- | :---: | :--- |
| [[Assinaturas Digitais, PKI e GnuPG]] *(em `Comum/`)* | P2: 1–11 | Fundamentos transversais X.509, par de chaves, assinatura pela CA e hierarquia *Root CA* → *Intermediate CA*. |
| [[Certificate Stores, Revogação (OCSP, CRL, Bloom-CRLite) e Certificate Transparency]] | P2: 12–44; F22 | Windows Certificate Store (`certmgr`, `certlm`, Registry), `/etc/ssl/certs`, Firefox vs. Chrome, `sigcheck -t/-tu/-tv`, `certutil`, `CertInfo`, caso `CGA/cgd.pt`, OCSP vs. Stapling, CRL, **Filtros de Bloom / `CRLite`** e **CLT / `crt.sh`**. |

---

## Navegação

* [[00 ASSI|Voltar ao MOC Geral de ASSI]]
* [[Cheat Sheet - DNS e Certificados Digitais|Ir para a Cheat Sheet do Capítulo 5]]
* [[Capítulo 4 - Logs|Recuar para o Capítulo 4 de ASSI]]
* [[Home|Voltar ao Hub Central do MCIF]]
