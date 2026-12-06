---
title: ASSI — Administração Segura de Sistemas Informáticos
tipo: indice
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
tags:
  - moc
  - assi
aliases:
  - ASSI
  - 00 ASSI
  - Administração Segura de Sistemas Informáticos
atualizado: 2026-11-30
---

# Administração Segura de Sistemas Informáticos (ASSI)

Unidade curricular do **Mestrado em Cibersegurança e Informática Forense (MCIF)** da **Escola Superior de Tecnologia e Gestão (ESTG)** do **Politécnico de Leiria**.

* **Docente**: Patrício Domingues (Departamento de Engenharia Informática - DEI)
* **Semestre**: 1.º Semestre

---

## 📖 Programa e Capítulos

| Capítulo | Designação | Estado / Cobertura |
| :--- | :--- | :--- |
| **[[Capítulo 1 - Sistemas Operativos, Serviços e Artefactos Forenses]]** | **Sistemas Operativos, Serviços e Artefactos Forenses no Windows**<br/>• **Parte 1**: Arranque, UEFI/PKfail, Processos, Serviços, UWP, Registry e Dispositivos USB (170 slides)<br/>• **Parte 2**: VSS, Prefetch, ShimCache, AmCache, Jump Lists, LNK, Caches Gráficas, Timeline, SRUM, Bloco de Notas W11 e Matriz Forense (158 slides) | Concluído (328 slides mapeados, 47 notas temáticas + 4 Fichas Práticas + 2 Cheat Sheets) |
| **[[Capítulo 2 - Administração de Sistemas]]** | **Administração de Sistemas (*System and Data Management & Access Control*)**<br/>• **Parte A (*System and Data Management*)**: Decommissioning, destruição de papel (`P-1`–`P-7`), *Evil Maid*/*Burner Phones*, sanitização de HDDs e SSDs/NVMe, gestão de ativos, segurança USB (`VeraCrypt`, `BadUSB`, `ValiDrive` — Ficha 11), Hardening, `YellowKey`, CVE/CVSS/CWE, licenciamento e fugas `SAS Tokens` (62 slides)<br/>• **Parte B (*Access Control*)**: Engenharia social (*phishing*, *smishing*, `SMS Blaster`, *quishing*, BEC/*deepfake*), diretrizes NIST `SP 800-63-4`, `bcrypt` (`Okta`), `FortiBleed`, entropia (`Coldcard`), higiene e `KeePassXC` (Ficha 10), `SS7`/`SIM-Jacking`, `TOTP`, `Passkeys` (Ficha 11), *salting*, *key stretching* e `hashcat` (119 slides) | Concluído (181 slides mapeados, 25 notas atómicas + 1 Cheat Sheet + 1 Questionário) |
| **[[Capítulo 3 - YARA - MOTW - Strings]]** | **YARA, LOKI, Alternate Data Streams (ADS), Mark of the Web (MOTW) e Utilitários de Extração de Strings**<br/>• **Bloco 01**: Pesquisa de Padrões, Malware e IOCs (`YARA`, `yarac`, `YARA-X` / `yr`, `LOKI` Python e `Loki-RS` em Rust — 35 slides, Ficha 14)<br/>• **Bloco 02**: Fluxos Alternativos NTFS (`ADS`), caso `WastedLocker`, `Mark of the Web (MOTW)` / `Zone.Identifier`, exceções (`7-Zip`, `certutil`) e `SmartScreen` (25 slides, Ficha 15)<br/>• **Bloco 03**: Extração e Pesquisa de Strings (`strings` Unix/Linux, Sysinternals `strings.exe`, `sfk strings` e `bstrings` de Eric Zimmerman — 16 slides) | Concluído (76 slides mapeados, 13 notas atómicas + 1 Cheat Sheet + 1 Questionário) |
| **[[Capítulo 4 - Logs]]** | **Logs no Windows, Threat Hunting e Logs Ad-Hoc**<br/>• **Parte 1 (EVTX & Threat Hunting)**: Retenção legal, `.evt` vs. `.evtx`, Event IDs críticos, `WEVTUtil`, `psloglist`, `Get-WinEvent`, `evtx_dump`+`jq`, Ficha 16 (`FullEventLogView`, `EvtxECmd`), casos USB/PowerShell/Task Scheduler/Crashes, regras `SIGMA`, `APT-Hunter`, `Chainsaw`, `Hayabusa` e `Sysmon` (93 slides, Fichas 16 e 17)<br/>• **Parte 2 (Logs Ad-Hoc)**: Memory dumps (`.dmp`), `WER` e caso **Storm-0558**, `ETL` / Delivery Optimization (`ExternalIPAddress`), OneDrive (`.odl`/SQLite/`OneDriveExplorer`) e privacidade em veículos (34 slides, Ficha 18) | Concluído (127 slides mapeados, 10 notas essenciais + 1 Cheat Sheet) |
| **[[Capítulo 5 - DNS e Certificados Digitais]]** | **Domain Name System (DNS) e Certificados Digitais (PKI)**<br/>• **Parte 1 (DNS)**: Arquitetura, 13 *root servers*/Anycast, registos (`SOA`, `NS`, `A`/`AAAA`, `PTR`, `CNAME`, `MX`, `TXT`/`hashlookup`, `CAA`), `nslookup`/`host`/`dig`, `hosts`/`dnscache`, TLDs/Punycode/`.zip`, WHOIS vs. RDAP, squatting (`dnstwist`), ataques DNS (`CVE-2025-40780`, DGA `Sunburst`, túneis/`ViperSoftX`, `polyfill.io`, Cache Probing `Pegasus`), DNSSEC, DoT e DoH (144 slides, Fichas 20 e 21)<br/>• **Parte 2 (Certificados Digitais)**: Ponte com [[Assinaturas Digitais, PKI e GnuPG]] (`Comum/`), *Certificate Stores* (`certmgr`, `certlm`, `sigcheck -tv`, `certutil`, `CertInfo`), revogação (`OCSP`/Stapling, `CRL`, Filtros de Bloom/`CRLite`) e *Certificate Transparency* (`crt.sh`) (44 slides, Ficha 22) | Concluído (188 slides mapeados, 7 notas essenciais + 1 Cheat Sheet) |

### 📑 Folhas de Consulta Rápida (Cheat Sheets de Apoio)

* **[[Cheat Sheet - Registry e Forense]]**: Guia de bolso para Hives lógicos/físicos, UserAssist, ShellBags, USBSTOR, Timestamps e comandos CLI.
* **[[Cheat Sheet - Artefactos de Execução e Sistema no Windows]]**: Guia de bolso para VSS, Prefetch (MAM), ShimCache, AmCache (SHA-1/SQLite), Jump Lists (CFB), LNKs, Thumbnails, Timeline, SRUM (ESE) e Linha do Tempo de Ativação.
* **[[Cheat Sheet - Administração de Sistemas e Controlo de Acessos]]**: Guia de bolso do Capítulo 2 para sanitização (HDD/SSD/NVMe), segurança USB, Hardening/`YellowKey`, CVE/CVSS/CWE, NIST, Entropia, `TOTP`/`Passkeys`, `hashcat` e os 31 casos de estudo.
* **[[Cheat Sheet - YARA, MOTW e Extração de Strings]]**: Guia de bolso do Capítulo 3 para sintaxe YARA/`yr`, scanners LOKI/`Loki-RS`, ADS em CMD/PowerShell, `WastedLocker`, `Zone.Identifier`, exceções `7-Zip`/`certutil` e comparativo `strings`/`sfk`/`bstrings`.
* **[[Cheat Sheet - Logs no Windows e Threat Hunting]]**: Guia de bolso do Capítulo 4 para prazos de retenção, caminhos forenses, Event IDs críticos, comandos CLI/Threat Hunting (`wevtutil`, `psloglist`, `jq`, `Chainsaw`, `Hayabusa`, `Sysmon`, `tracerpt`) e armadilhas de exame.
* **[[Cheat Sheet - DNS e Certificados Digitais]]**: Guia de bolso do Capítulo 5 para limites/portos DNS, registos (`SOA`, `MX`, `TXT`, `CAA`), comandos (`nslookup`, `host`, `dig`, `dnstwist`, `sigcheck`, `certutil`), ataques DNS, `OCSP`/`CRLite` e *Certificate Transparency*.

### 🧪 Fichas Práticas e Questionários de Consolidação

* **[[Ficha Prática e Questionário - Serviços e Windows Search]]**: Capítulo 1 (Lab 1) — Serviços, Processos, CLI e Windows Search (`sidr`).
* **[[Ficha Prática e Questionário - Windows Registry e Artefactos Forenses]]**: Capítulo 1 (Lab Registry) — Hives, WOW64, UserAssist (ROT13), ShellBags e USB.
* **[[Ficha Prática e Questionário - Execução e Compatibilidade (Prefetch, ShimCache e AmCache)]]**: Capítulo 1 (Fichas 3–5) — VSS, Prefetch (`PECmd`), ShimCache, AmCache e Regra de Ouro.
* **[[Ficha Prática e Questionário - Shell, Atividade e Matriz Forense]]**: Capítulo 1 (Fichas 6–10) — LNKs (`LECmd`), Jump Lists, Thumbcache, SRUM, Notepad W11, uLEB128 e Reconstituição Temporal.
* **[[Questionário de Consolidação - Administração de Sistemas e Controlo de Acessos]]**: Capítulo 2 — Sanitização HDD/SSD, segurança USB, Hardening/`YellowKey`, CVE/CVSS, NIST, entropia, `TOTP`/Passkeys, *salting*/*key stretching* e `hashcat`.
* **[[Questionário de Consolidação - YARA, MOTW e Strings]]**: Capítulo 3 — Regras YARA/`YARA-X`, scanners `LOKI`/`Loki-RS`, NTFS `ADS`/`WastedLocker`, `Zone.Identifier`/exceções MOTW e `strings`/`sfk`/`bstrings`.

### 📝 Provas Anteriores Corrigidas e Simulados (`Exames Anteriores/`)

* **[[Simulado 1 - Prova Teórica ASSI (Capítulos 1-4)]]**: Prova Modelo A (16 MC + Prefetch vs. ShimCache e Armazenamento de Passwords).
* **[[Simulado 2 - Prova Teórica ASSI (Capítulos 1-4)]]**: Prova Modelo B (16 MC + Sanitização de SSDs e ADS/MOTW).
* **[[Simulado 3 - Prova Teórica ASSI (Capítulos 1-4)]]**: Prova Modelo C (16 MC + Salt vs. Pepper e Investigação EVTX/PowerShell/Serviços).
* **[[Simulado 4 - Prova Teórica ASSI (Capítulos 1-4)]]**: Prova Modelo D (16 MC + Correlação Forense USB/PDF e YARA vs. SIGMA).
* **[[Simulado 5 - Prova Teórica ASSI (Capítulos 1-4)]]**: Prova Modelo E (16 MC + SMS/TOTP vs. Passkeys e `certutil`/MOTW/EVTX).
* **[[Simulado 6 - Prova Teórica ASSI (Capítulos 1-4)]]**: Prova Modelo F (16 MC + Windows Registry/Hives e Decommissioning HDD/SSD/Papel).
* **[[Correção - Prova Teórica 2024.11.25 (Diurno)]]**: 1.ª Prova Teórica 2024/25 (Diurno) — Capítulos 1 a 4 (16 MC + WER e 7-Zip/MOTW).
* **[[Correção - Prova Teórica 2024.12.14 (Pós-Laboral)]]**: 1.ª Prova Teórica 2024/25 (Pós-Laboral) — Capítulos 1 a 4 (16 MC + Jump Lists e YARA Hex).
* **[[Correção - Prova Teórica 2023.11.22 (Diurno)]]**: 1.ª Prova Teórica 2023/24 (Diurno) — Capítulos 1 a 5 (15 MC + Windows Registry).
* **[[Correção - Prova Teórica 2023.12.15 (Pós-Laboral)]]**: 1.ª Prova Teórica 2023/24 (Pós-Laboral) — Capítulos 1 a 5 (15 MC + DNS/`nslookup`/Root Servers).
* **[[Correção - Exame Normal 2024.01.12 (D+PL)]]**: Exame Normal 2023/24 (D+PL) — Capítulos 1 a 5 (15 MC + WER e Exfiltração DNS).

---

## 🔗 Recursos e Fontes Oficiais

* **Moodle da UC**: Materiais oficiais, guiões práticos, anúncios e apresentações disponibilizados pelo docente na plataforma institucional de e-learning do Politécnico de Leiria.
* **Apresentações de Apoio (Capítulo 1)**:
  * Parte 1: `01_FA_services+WSearch+Registry---2026-27_ULO_v2.pdf` (170 páginas / slides 1–171).
  * Parte 2: `Artefactos Windows OS` (158 slides).
* **Apresentações de Apoio (Capítulo 2)**:
  * Parte A: `System Administration — System and Data Management` (62 slides — Ficha 11 Validrive).
  * Parte B: `System Administration — Access Control` (119 slides — Ficha 10 keepassXC + entropy; Ficha 11 2FA, PassKey).
* **Apresentações de Apoio (Capítulo 3)**:
  * Bloco 01: `YARA & LOKI` (35 slides — Ficha de trabalho 14).
  * Bloco 02: `Microsoft's Mark Of The Web (MOTW) / Alternate Data Stream (ADS)` (25 slides — Ficha 15).
  * Bloco 03: `"strings" utilities` (16 slides).
* **Apresentações de Apoio (Capítulo 4)**:
  * Parte 1: `EI_ASSI_1S2026-27_cap04_v01_LOGs_parte01_v1---ULO.pdf` (93 slides — Fichas 16 e 17).
  * Parte 2: `EI_ASSI_1S2026-27_cap04_v01_LOGs_parte02_v1.pdf` (34 slides — Ficha 18).
* **Apresentações de Apoio (Capítulo 5)**:
  * Parte 1: `01_MCIF_ASSI_1S2026-27_cap05_DNS_v2.pdf` (144 slides — Fichas 20 e 21).
  * Parte 2: `02_MCIF_ASSI_1S2026-27_cap05_Certificados_digitais_v2.pdf` (44 slides — Ficha 22).
* **Fichas Laboratoriais Mapeadas**: Fichas 1 a 10 integradas no Capítulo 1; Fichas 10 e 11 integradas no Capítulo 2; Fichas 14 e 15 referenciadas no Capítulo 3; Fichas 16, 17 e 18 integradas no Capítulo 4; Fichas 20, 21 e 22 integradas no Capítulo 5.

---

## 🧭 Navegação

* [[Home|Voltar ao Hub Central do MCIF]]

