---
title: TLDs, Punycode (IDN), Ataques Homográficos e TLDs Comerciais
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
capitulo: 5
bloco: 2
relevancia_exame: 2
fonte_aula: 01_MCIF_ASSI_1S2026-27_cap05_DNS_v2.pdf; Ficha 21
tags:
  - assi
  - dns
  - tld
  - idn
  - punycode
  - homografico
  - phishing
  - zip-tld
aliases:
  - Top Level Domains
  - Punycode e IDN
  - Ataques Homográficos IDN
  - Perigos do TLD .zip
atualizado: 2026-11-30
---

# TLDs, Punycode (IDN), Ataques Homográficos e TLDs Comerciais

Os **Top-Level Domains (TLDs)** são o último segmento do FQDN. Desde o alargamento de 2014 (~1 500 TLDs; lista diária da IANA em `https://data.iana.org/TLD/tlds-alpha-by-domain.txt`, criação a pedido ~`\$185 000`), a combinação de novos TLDs (`.zip`), **IDN/Punycode** (`XN--`) e ccTLDs comercializados (`.tv`, `.ai`, `.io`, `.tk`) criou novos vetores de **phishing** e fraude.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: Segmenta o topo da hierarquia DNS em TLDs genéricos (`.com`, `.org`, `.gov`, etc.) e códigos de país ISO 3166 de duas letras (`.pt`, `.tv`, `.ai`). O **Punycode** (`RFC 3490`/`3492`) codifica caracteres Unicode em ASCII **LDH** (*Letters, Digits, Hyphen*).
> * **Porque importa (Forense / Segurança)**: Em triagem de phishing, verificar a forma Punycode (`xn--`) expõe ataques homográficos com alfabeto cirílico ou Unicode, e inspecionar o operador `@` deteta redirecionamentos maliciosos sobre o TLD `.zip`.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Todos os TLDs de duas letras** correspondem a países/territórios (**ISO 3166**);
>   * O prefixo **`XN--`** (*ACE prefix*) identifica um domínio **IDN** codificado em **Punycode**;
>   * Num URL, `username@host` faz com que `https://github.com/postgres/postgres/tags/@v15.zip` aponte na verdade para o domínio **`v15.zip`**.

---

## 1. IDN, Punycode (`XN--`) e Ataques Homográficos

* **Punycode (`RFC 3490` IDNA / `RFC 3492` Punycode)**: representa nomes Unicode usando o prefixo **`XN--`** + caracteres ASCII **LDH** (ferramenta: `punycoder.com`).
  * Exemplos: `XN--CLCHC0EA0B2G2A9GCD` → `சிங்கப்பூர்` (Singapura em tâmil); `XN--VERMGENSBERATUNG-PWB` (Ficha 21) → `vermögensberatung` (consultoria patrimonial em alemão).
* **Ataques homográficos**: substituição de letras latinas por caracteres visualmente semelhantes (ex.: alfabeto **Cirílico** `а`, `е`, `о` ou latim estendido):
  * `xn--ali-wyy` → `alḍi` (`U+1E0D` *d with dot below*) ou `đ` (`U+0111` *d with stroke*);
  * `xn--frsightsecurity-ulm.com` → `fаrsightsecurity.com` (`U+0430` Cirílico `a`);
  * `xn--80ak6aa92e.com` → `аррӏе.com` (todos cirílicos, imitando `apple.com`).

---

## 2. Os Perigos do TLD `.zip`

O operador **`@`** num URL define credenciais (`username@URL`):
* **Legítimo**: `https://github.com/postgres/postgres/tags/v15.zip` (download de ficheiro no GitHub);
* **Phishing**: `https://github.com/postgres/postgres/tags/@v15.zip` — `github.com/.../` é tratado como *username* e o browser navega para o domínio **`v15.zip`** (podendo o `@` ser disfarçado em fonte reduzida).

---

## 3. ccTLDs como Fonte de Receitas (Ficha 21)

| TLD | Território (ISO 3166) | Factos Destacados na Aula |
| :--- | :--- | :--- |
| **`.tv`** | **Tuvalu** (26 km², ~11 810 hab.) | Arrendado em 2000 por `\$50M` (12 anos); gera ~`\$1,5M/ano` (ex.: `twitch.tv`). |
| **`.ai`** | **Anguilla** (~16 000 hab.) | Rendeu **`\$39M` USD em 2024** (`you.ai` `\$700k`, `cloud.ai` `\$600k`, `law.ai` `\$350k`). |
| **`.io`** | **BIOT** (Arquipélago de Chagos) | Administrado pelo Reino Unido (acordo de out. 2024 referido nos slides como tendo ficado sem efeito). |
| **`.tk`** | **Tokelau** (3 ilhas, 10 km², ~1 450 hab.) | Gerido pela **Freenom** até **2023**. Domínios gratuitos muito abusados para **SPAM e phishing**; em 2014 foi o **2.º TLD** mundial (>25M registos, atrás do `.com`). |

---

## Perguntas de revisão

1. **O que significa o prefixo `XN--` num TLD ou nome de domínio e que ataque explora a sua representação visual?**

> [!success]- Ver Resposta
> O prefixo `XN--` (*ACE prefix*) indica um domínio **IDN** codificado em **Punycode** (ASCII LDH). A sua apresentação visual em Unicode é explorada por **ataques homográficos** (uso de caracteres visualmente idênticos de outros alfabetos, como o cirílico).

2. **Para que anfitrião aponta efetivamente `https://github.com/postgres/postgres/tags/@v15.zip`?**

> [!success]- Ver Resposta
> Aponta para o domínio **`v15.zip`**, porque o operador `@` separa o `username` (tudo o que antecede `@`) do servidor de destino.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Ferramentas Cliente DNS, Ficheiro hosts e Cache DNS]] | `muda de Bloco 01` |
| **Seguinte** | [[WHOIS vs RDAP e Domain Squatting (Typosquatting, Bitsquatting e dnstwist)]] | `mesmo bloco` |
| **Índice** | [[Capítulo 5 - DNS e Certificados Digitais]] · [[00 ASSI]] | `Bloco 02` |

### Conceitos Relacionados

* [[Educação de Utilizadores, Phishing, Spear-Phishing e Reforço Positivo]] · `ASSI · Cap. 2`
* [[Codificação de Caracteres - ASCII, Latin-1 e Unicode]] · `AFD1 · Cap. 3`
* [[WHOIS, DNS, Networking Footprinting e Engenharia Social]] · `COD1 · Cap. 3`
