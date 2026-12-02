---
title: Segurança e Privacidade no DNS (DNSSEC, DoT e DoH)
tipo: conceito
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
capitulo: 5
bloco: 3
relevancia_exame: 5
fonte_aula: 01_MCIF_ASSI_1S2026-27_cap05_DNS_v2.pdf
tags:
  - assi
  - dns
  - dnssec
  - dot
  - doh
  - privacidade
  - tls
  - https
aliases:
  - DNSSEC
  - DoT e DoH
  - DNS over TLS
  - DNS over HTTPS
atualizado: 2026-11-30
---

# Segurança e Privacidade no DNS (DNSSEC, DoT e DoH)

O DNS tradicional sobre UDP é transmitido em texto claro (expondo metadados de navegação) e sem assinatura (vulnerável a *spoofing* e MITM). O **DNSSEC** acrescenta **autenticidade/integridade** por assinatura digital, enquanto **DoT (*DNS-over-TLS*)** e **DoH (*DNS-over-HTTPS*)** cifram o canal de transporte para proteger a **privacidade**.

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: O DNS clássico gera enormes volumes de metadados expostos (em abril de 2015, o `8.8.8.8` da Google já processava ~$400 \times 10^9$ pedidos/dia, ~12% do tráfego global).
> * **Porque importa (Forense / Segurança)**: Em exame são frequentes perguntas comparando **DoT**, **DoH** e **DNS sobre UDP (DoU)** quanto a privacidade, recursos computacionais, vulnerabilidade a *IP spoofing* e facilidade de bloqueio em firewalls.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **DNSSEC NÃO cifra** os pedidos DNS — garante apenas autenticidade/integridade (protege contra *Cache Poisoning*, **não** contra espionagem);
>   * **DoT e DoH** exigem **mais recursos** que o DNS tradicional sobre UDP (por usarem TCP + TLS/HTTPS) e **não estão sujeitos a IP spoofing** como o UDP;
>   * **DoH NÃO garante privacidade total** (o fornecedor do servidor DoH continua a conhecer todos os pedidos do utilizador);
>   * **DoT (`853`)** é facilmente bloqueável na firewall; **DoH (`443`)** é mais resiliente porque bloquear HTTPS é pouco viável.

---

## 1. DNSSEC (*Domain Name System Security Extensions*)

* **Normas**: `RFC 4033`, `RFC 4034`, `RFC 4035` (1.ª versão em 1997); gestão de chaves em `RFC 8145` (2017).
* **Funcionamento**: assina criptograficamente as respostas DNS (chave pública/privada); clientes validam a autenticidade e descartam respostas inválidas/não assinadas.
* **O que resolve**: protege contra **DNS Cache Poisoning**.
* **Limitações**: **não oferece confidencialidade**; respostas assinadas ultrapassam os **512 bytes** em UDP (forçando **TCP** e criando problemas de escalabilidade); gestão de chaves complexa.

---

## 2. DNS em Canal Cifrado: `dnscrypt`, DoT e DoH

| Mecanismo | Norma | Transporte / Porto | Segurança, Bloqueio e Notas Práticas |
| :--- | :--- | :--- | :--- |
| **`dnscrypt`** | Sem RFC | Próprio | Clientes Windows/Linux/Android/iOS/OpenWRT (`dnscrypt.org`). |
| **DoT** (*DNS-over-TLS*) | `RFC 7858`, `RFC 8310` | **TCP/TLS porto `853`** | Cifra o canal (suportado por `8.8.8.8`, Cloudflare, Quad9 e *Private DNS* no Android 9+). **Facilmente bloqueável** filtrando o porto `853`. |
| **DoH** (*DNS-over-HTTPS*) | `RFC 8484` | **HTTPS porto `443`** | Encapsula DNS em HTTPS -> **resiliente a bloqueios** (bloquear 443 inviabiliza a web). Adoção em browsers gerou reação forte dos ISPs (perda de monetização de dados DNS). |

### Exemplo Prático DoH (`curl` — Cloudflare JSON)

```bash
curl -H 'accept: application/dns-json' \
  'https://cloudflare-dns.com/dns-query?name=example.com&type=AAAA'
```

* **App Cloudflare `1.1.1.1`** (Android 5+ / iOS): permite selecionar DoH ou DoT e oferece log local de pedidos DNS do smartphone; **limitação**: impede o uso simultâneo de VPN.

---

## Perguntas de revisão

1. **Porque é falso afirmar que o DoT é "muito superior em segurança ao DoH", ou que "exige menos recursos que o DNS over UDP", ou que "está sujeito a IP spoofing"?**

> [!success]- Ver Resposta
> Tanto o DoT como o DoH assentam em **TLS sobre TCP**, oferecendo nível criptográfico equivalente (a diferença principal é o porto: `853` vs. `443`). Ambos exigem **mais recursos** que o UDP (handshake TCP + TLS) e, por usarem TCP/TLS, **não estão sujeitos ao IP spoofing** típico do UDP.

2. **O DoH garante privacidade total dos pedidos DNS? E o DNSSEC?**

> [!success]- Ver Resposta
> **Não.** No **DoH**, o canal fica cifrado contra intermediários/ISPs, mas o servidor DoH de destino continua a ver todos os pedidos do utilizador. O **DNSSEC** não cifra o tráfego — garante apenas autenticidade e integridade.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Ataques ao DNS e Abuso por Malware]] | `mesmo bloco` |
| **Seguinte** | [[Certificate Stores, Revogação (OCSP, CRL, Bloom-CRLite) e Certificate Transparency]] | `muda para Bloco 04` |
| **Índice** | [[Capítulo 5 - DNS e Certificados Digitais]] · [[00 ASSI]] | `Bloco 03` |

### Conceitos Relacionados

* [[SSH (Secure Shell), Port Forwarding e TLS 1.3]] · `SRC · Cap. 2`
* [[Assinaturas Digitais, PKI e GnuPG]] · `Comum/`
