---
title: Certificate Stores, Revogação (OCSP, CRL, Bloom-CRLite) e Certificate Transparency
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
capitulo: 5
bloco: 4
relevancia_exame: 3
fonte_aula: 02_MCIF_ASSI_1S2026-27_cap05_Certificados_digitais_v2.pdf; Ficha 22
tags:
  - assi
  - certificados-digitais
  - x509
  - certificate-store
  - sigcheck
  - certutil
  - ocsp
  - crl
  - bloom-filter
  - crlite
  - certificate-transparency
  - crt-sh
aliases:
  - Windows Certificate Store
  - Revogação de Certificados
  - OCSP e OCSP Stapling
  - Filtros de Bloom e CRLite
  - Certificate Log Transparency
atualizado: 2026-11-30
---

# Certificate Stores, Revogação (OCSP, CRL, Bloom-CRLite) e Certificate Transparency

Assentando na infraestrutura **PKI / X.509** detalhada em [[Assinaturas Digitais, PKI e GnuPG]] (campos X.509, assinatura pela CA via hash cifrada com chave privada e hierarquia *Root CA* → *Intermediate CA*), a administração segura em ASSI foca-se na **auditoria de *Certificate Stores***, nos mecanismos de **revogação** (`OCSP`, `CRL`, **Filtros de Bloom / CRLite**) e na monitorização via **Certificate Log Transparency (`crt.sh`)**.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: Sem gestão de raízes confiáveis e verificação de revogação, certificados comprometidos, emitidos por erro (ex.: caso **CGA / `cgd.pt`** em 2023.08.01) ou Root CAs maliciosos permitem MITM silencioso sobre HTTPS.
> * **Porque importa (Forense / Segurança)**: `sigcheck -tv` deteta imediatamente Root CAs não autorizados pela Microsoft instalados no Windows, e `crt.sh` permite tanto descobrir subdomínios/serviços (OSINT) como auditar emissões indevidas.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * No Windows, os certificados residem no **Windows Registry** (**User Store**: `certmgr`; **System Store**: `certlm`). O **Firefox** usa a sua **própria *store*** (`about:preferences#`), enquanto o **Chrome** também usa a do Windows;
>   * Num **Filtro de Bloom**, **nunca existem falsos negativos** (1 bit a `0` = não existe garantido), mas **há falsos positivos** e **não é possível remover elementos**;
>   * O **OCSP Stapling** elimina a latência e a perda de privacidade do OCSP tradicional fazendo o **servidor web** anexar periodicamente a prova assinada na resposta TLS.

---

## 1. Certificate Stores e Auditoria CLI (Ficha 22)

* **Windows Certificate Store (Registry)**:
  * **User Store** (`certmgr` / `certmgr.msc`): certificados do utilizador corrente;
  * **System Store** (`certlm`): certificados da máquina local (todos os utilizadores/apps);
  * **Microsoft Root Certificate Program**: o Windows descarrega automaticamente Root CAs confiáveis quando necessários (navegação web ou validação de `.exe`).
* **Linux**: `/etc/ssl/certs`.
* **Ferramentas da aula**:
  * **`sigcheck`** (Sysinternals — também calcula hashes com `-h`):
    * `sigcheck -t -c` (System Store em CSV; `-ct` com tab);
    * `sigcheck -tu -c` (User Store em CSV);
    * **`sigcheck -tv -c`** (ou `/tv`): lista **Root CAs não autorizados pela Microsoft** (idealmente vazio).
  * **`certutil`** (nativo Windows): `certutil -dump alice.crt` (inspecionar certificado), `certutil -hashfile a.txt SHA256` (`MD5`/`SHA1`/`SHA512`) e `-encode`/`-decode`/`-encodehex`/`-decodehex` (Base64/Hex).
  * **`CertInfo`** (`github.com/RaymiiOrg/CertInfo`): analisa logs de Firefox, Chrome e Edge para listar Root/Intermediate CAs efetivamente usados vs. não usados na *store*.

---

## 2. Revogação: OCSP, OCSP Stapling, CRL e Filtros de Bloom (`CRLite`)

Motivos de revogação: perda da chave privada, emissão errada (ex.: **CGA** com certificado de **`cgd.pt`**, 2023.08.01 → erro *mismatch domain*), CA comprometida ou renovação (ex.: Cartão de Cidadão).

| Mecanismo | Funcionamento | Limitações / Vantagens |
| :--- | :--- | :--- |
| **OCSP** | Cliente consulta em tempo real o servidor OCSP da CA (ex.: `http://GEANT.ocsp.sectigo.com` para `www.ipleiria.pt`) → *válido*, *revogado* ou *desconhecido*. | Sobrecarga, **perda de privacidade** (CA sabe que sites visita), **latência** e ponto único de falha. |
| **OCSP Stapling** | O **servidor web** pede periodicamente prova de validade curta (horas/dias) ao servidor OCSP e **anexa-a** ao certificado no handshake TLS. | Resolve latência e privacidade do cliente face à CA. |
| **CRL** | Lista de certificados revogados **ainda dentro do prazo de validade** descarregada integralmente pelo cliente. | Ficheiros potencialmente enormes e lentos de descarregar. |
| **Filtro de Bloom / `CRLite`** | Vetor de bits inicialmente a `0`; múltiplas funções de hash ($h_1, h_2, \dots$) ativam bits a `1`. **0% falsos negativos**; admite **falsos positivos**; **sem remoção**. | **`CRLite`** (Mozilla Firefox): usa **filtros de Bloom em cascata** gerados na *cloud* para reduzir falsos positivos e compactar revogações. |

---

## 3. Certificate Log Transparency (CLT) e `crt.sh`

Exige que as CAs registem publicamente todos os certificados SSL/TLS emitidos para detetar emissões maliciosas ou acidentais:

1. **Certificate Logs**: serviço ***append-only* (*Merkle tree*)** — só permite acrescentar, nunca apagar. Devolve um **SCT (*Signed Certificate Timestamp*)** enviado pelo servidor durante o handshake **TLS**.
2. **Certificate Monitors**: vigiam os logs para detetar certificados ilegítimos ou com permissões anómalas (ex.: certificados CA).
3. **Certificate Auditors**: validam periodicamente a integridade criptográfica dos logs.

* **OSINT e Auditoria (`https://crt.sh`, `https://crt.sh/monitored-logs`)**: permite enumerar **subdomínios e serviços** de um domínio (`ipleiria.pt`, `ulo.pt`, bancos — Ficha 22, *Advanced Search* para apenas válidos) e importar em Google Sheets com `=IMPORTHTML("https://crt.sh?q=ipleiria.pt","table")` *(nota: `crt.sh` limita registos por custo SQL, podendo omitir os mais recentes em grandes organizações)*.

---

## Perguntas de revisão

1. **Que comando `sigcheck` deteta Root CAs não autorizados pela Microsoft instalados no Windows e onde ficam guardados os certificados do Windows?**

> [!success]- Ver Resposta
> O comando é `sigcheck -tv -c` (ou `sigcheck /tv`). No Windows, os certificados ficam armazenados no **Windows Registry** (*User Store* via `certmgr` e *System Store* via `certlm`).

2. **Num Filtro de Bloom, se todos os bits correspondentes às hashes de um certificado estiverem a `1`, isso prova com 100% de certeza que o certificado está revogado?**

> [!success]- Ver Resposta
> **Não.** Num Filtro de Bloom pode existir um **falso positivo** quando todos os bits estão a `1`. Apenas um bit a `0` dá 100% de certeza (de que o elemento **não** está no conjunto — 0% falsos negativos).

3. **Como é que o OCSP Stapling resolve os problemas de privacidade e latência do OCSP tradicional?**

> [!success]- Ver Resposta
> Em vez de o browser contactar a CA em cada visita, é o próprio **servidor web** que obtém periodicamente a prova assinada do servidor OCSP e a anexa ao certificado enviado ao cliente no handshake TLS.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Segurança e Privacidade no DNS (DNSSEC, DoT e DoH)]] | `muda de Bloco 03` |
| **Seguinte** | [[Cheat Sheet - DNS e Certificados Digitais]] | Fim do capítulo |
| **Índice** | [[Capítulo 5 - DNS e Certificados Digitais]] · [[00 ASSI]] | `Bloco 04` |

### Conceitos Relacionados

* [[Assinaturas Digitais, PKI e GnuPG]] · `Comum/`
* [[Estrutura e Hives do Windows Registry]] · `ASSI · Cap. 1`
* [[PKfail - Vulnerabilidade do UEFI Secure Boot]] · `ASSI · Cap. 1`
* [[Codificação Binário-para-Texto (Base16, Base64 e Base58)]] · `AFD1 · Cap. 3`
* [[SSH (Secure Shell), Port Forwarding e TLS 1.3]] · `SRC · Cap. 2`
