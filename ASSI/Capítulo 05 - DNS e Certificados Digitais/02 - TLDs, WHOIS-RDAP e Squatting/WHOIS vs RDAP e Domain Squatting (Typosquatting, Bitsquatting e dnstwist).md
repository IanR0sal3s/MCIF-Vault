---
title: WHOIS vs RDAP e Domain Squatting (Typosquatting, Bitsquatting e dnstwist)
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
  - whois
  - rdap
  - cybersquatting
  - typosquatting
  - bitsquatting
  - dnstwist
aliases:
  - WHOIS vs RDAP
  - Domain Squatting
  - Typosquatting e Bitsquatting
  - dnstwist
atualizado: 2026-11-30
---

# WHOIS vs RDAP e Domain Squatting (Typosquatting, Bitsquatting e dnstwist)

Os protocolos **WHOIS** e **RDAP** consultam os dados de registo de domínios, IPs e sistemas autónomos, enquanto o estudo de **cybersquatting, typosquatting e bitsquatting** (com **`dnstwist`**) permite identificar proativamente domínios semelhantes abusados para phishing ou interceção de tráfego.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: O registo de domínios requer contactos responsáveis consultáveis via WHOIS/RDAP; contudo, o DNS permite registar qualquer variação sintaticamente livre de marcas existentes.
> * **Porque importa (Forense / Segurança)**: Em investigação de incidentes e defesa de marca, WHOIS/RDAP apuram titularidade/datas de criação (dentro dos limites do **RGPD**) e `dnstwist -r` deteta domínios variantes ativos.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **WHOIS** (TCP `43`) devolve texto simples não estruturado, sem encriptação nem autenticação; **RDAP** (`RFC 7480–7484`) usa **HTTPS (TLS)**, **JSON normalizado**, autenticação e Unicode completo — mas ambos sofreram restrições de privacidade pelo **RGPD**;
>   * **Typosquatting** explora **erros humanos** (`facebok.com`), enquanto **Bitsquatting** explora **inversões de 1 bit (*bit flips*) em memória** (`i` `0x69` `0110.1001` → `a` `0x61` `0110.0001`: `ipleiria.pt` → `apleiria.pt`).

---

## 1. WHOIS vs. RDAP (*Registration Data Access Protocol*)

| Característica | WHOIS (`RFC 3912` / slides: `3812`) | RDAP (`RFC 7480–7484`) |
| :--- | :--- | :--- |
| **Protocolo / Porta** | TCP porta `43` | `HTTPS` |
| **Formato** | Texto simples (não estruturado) | `JSON` (normalizado) |
| **Segurança / Autenticação** | Nenhuma / Não | `TLS/SSL` / Sim |
| **Normalização / Processamento** | Baixa / Difícil | Alta / Fácil |
| **Unicode** | Limitado | Completo |

* **Ferramentas WHOIS**: `whois` (Sysinternals), **`WhoisThisDomain`** (NirSoft) e clientes web (`who.is`, `whois.net`, `whois.pir.org` — úteis quando a porta 43 está bloqueada na rede, como na Ficha 21).
* **Clientes RDAP**: `rdap.org` e CLI da ICANN (`github.com/icann/icann-rdap`). Uso prático ainda limitado.

---

## 2. Domain Squatting e Ferramentas de Deteção

* **Cybersquatting**: apropriação de domínios de marcas sem legitimidade para revenda inflacionada (EUA: **ACPA** — *AntiCybersquatting Consumer Protection Act*).
* **Typosquatting**: erros humanos de escrita (`yaho.com`, `yahooo.com`, `yhaoo.com`, `facebok.com`, `googgle.com`).
* **Homograph-squatting**: caracteres visualmente semelhantes de outro alfabeto (ex.: `a` cirílico em `apple.com`).
* **Sound-squatting**: sons similares (`utube.com`, `iahoo.com`).
* **Bitsquatting**: erro de 1 bit (*bit flip*) na memória do computador faz um pedido HTTP/HTTPS ir parar a um domínio registado pelo atacante (ex.: `www.ipleiria.pt` → `www.apleiria.pt`, `0x69` → `0x61`). Ferramenta dedicada: **`Bitsquat detector`** (`github.com/Jack-Barradell/bitsquat-detector`).

### Procedimento `dnstwist` (Python 3 — Ficha 21)

```cmd
:: Criar e ativar ambiente virtual Python (Windows)
python3 -m venv my_venv
my_venv\Scripts\activate.bat

:: Gerar todas as variantes vs. filtrar apenas variantes REGISTADAS (-r)
python3 dnstwist.py ipleiria.pt
python3 dnstwist.py -r ipleiria.pt
python3 dnstwist.py -r ulo.pt
```

---

## Perguntas de revisão

1. **Quais as principais diferenças entre WHOIS e RDAP em transporte, formato e segurança?**

> [!success]- Ver Resposta
> O **WHOIS** usa **TCP porta 43** em texto simples não estruturado, sem encriptação nem autenticação; o **RDAP** usa **HTTPS (TLS/SSL)**, devolve **JSON normalizado** (fácil de processar automaticamente), suporta autenticação e Unicode completo.

2. **Qual a diferença entre *typosquatting* e *bitsquatting*, e para que serve a opção `-r` no `dnstwist`?**

> [!success]- Ver Resposta
> O *typosquatting* explora erros humanos de digitação, enquanto o *bitsquatting* explora inversões de 1 bit (*bit flips*) em memória. No `dnstwist`, a opção `-r` mostra apenas os domínios variantes que estão **efetivamente registados**.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[TLDs, Punycode (IDN), Ataques Homográficos e TLDs Comerciais]] | `mesmo bloco` |
| **Seguinte** | [[Ataques ao DNS e Abuso por Malware]] | `muda para Bloco 03` |
| **Índice** | [[Capítulo 5 - DNS e Certificados Digitais]] · [[00 ASSI]] | `Bloco 02` |

### Conceitos Relacionados

* [[WHOIS, DNS, Networking Footprinting e Engenharia Social]] · `COD1 · Cap. 3`
* [[Sistemas de Numeração e Conversão entre Bases]] · `AFD1 · Cap. 3`
