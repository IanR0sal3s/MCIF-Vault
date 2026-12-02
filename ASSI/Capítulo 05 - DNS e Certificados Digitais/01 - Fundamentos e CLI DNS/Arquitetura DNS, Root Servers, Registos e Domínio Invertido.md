---
title: Arquitetura DNS, Root Servers, Registos e Domínio Invertido
tipo: conceito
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
  - arquitetura
  - root-servers
  - anycast
  - resource-records
  - soa
  - txt
  - caa
  - reverse-dns
aliases:
  - Arquitetura DNS
  - Servidores Root DNS
  - Registos de Recursos DNS
  - Domínio Invertido DNS
atualizado: 2026-11-30
---

# Arquitetura DNS, Root Servers, Registos e Domínio Invertido

O **Domain Name System (DNS)** (`RFC 920`, `RFC 1034`, `RFC 1035`; criado em 1983, 1.ª implementação em 1984) é uma base de dados distribuída e hierárquica (substituindo o ficheiro `hosts.txt` da ARPANET) que traduz nomes lógicos (**FQDN**) para endereços IP (IPv4/IPv6) e vice-versa, suportando ainda email (`MX`) e políticas de segurança (`TXT`, `CAA`).

> [!TIP] Lógica de Funcionamento e Valor Forense
> * **Porque existe (Sistema)**: O ficheiro centralizado `hosts.txt` (atualizado semanalmente por email) não escalou com a Internet; o DNS delega cada domínio (subárvore) à instituição responsável.
> * **Porque importa (Forense / Segurança)**: A leitura de registos (`NS`, `SOA`, `MX`, `TXT`, `CAA`, `PTR`) e a distinção entre respostas autoritativas e de cache são base para análise de logs, validação de infraestrutura e deteção de abusos.
> * **Pontos Críticos e Armadilhas para Exame**:
>   * **Limites em octetos** (não caracteres, por causa de Unicode/**IDN**): máx. **127 níveis**, **63 octetos** por etiqueta e **255 octetos** para o FQDN;
>   * **Servidor secundário (*Worker*)** é uma **réplica** do servidor primário (*Master*) via transferência de zona — **não** é um servidor de cache;
>   * **13 domínios de root** (`a` a `m.root-servers.net`): cabiam apenas 13 IPs IPv4 num datagrama UDP de **512 bytes** (hoje com IPv6 já não cabem todos), escalados globalmente via **Anycast + BGP**;
>   * Nos registos **`MX`**, **menor número = maior prioridade** (`0` > `10` > `20`); no **`CAA`**, `0 issue "ca.com"` restringe que CAs podem assinar certificados para o domínio.

---

## 1. Infraestrutura, Resolução e Transporte

### Tipos de Servidores DNS

| Tipo | Função |
| :--- | :--- |
| **Primário (*Master*)** | Detém e gere a cópia original de todos os registos de uma zona |
| **Secundário (*Worker*)** | Réplica da zona obtida periodicamente do *Master* via **transferência de zona** |
| **Servidor de Cache** | Guarda temporariamente respostas recebidas (de qualquer zona) até expirar o **TTL** |

* **Autoritativo vs. Não Autoritativo**: um servidor autoritativo responde diretamente pela sua própria zona (ex.: `a.dns.pt` para `.pt`); servidores públicos (`8.8.4.4`, `9.9.9.9`) devolvem *Non-authoritative answer* a partir de cache ou consultas remotas.
* **Resolução recursiva vs. iterativa**: na prática usa-se um modelo **dual** — o cliente faz um pedido **recursivo** ao DNS local (delegando a resposta), e o DNS local faz consultas **iterativas** (`.` → TLD → autoritativo). Ferramenta pedagógica: **DNS Tracer** (`dns-lookup.jvns.ca/trace.html`).
* **Protocolo (porto `53` UDP/TCP)**: usa preferencialmente **UDP** limitado a **512 octetos** (para evitar fragmentação IP). Se a resposta exceder 512 octetos, devolve resposta parcial indicando ao cliente que deve obter o resto via **TCP**. Formato da mensagem: *Cabeçalho, Pedidos, Respostas, Autoridade, Adicional*.

---

## 2. Servidores de Root e Anycast

* Existem **13 domínios de root** (`a.root-servers.net` a `m.root-servers.net`); a **VeriSign** gere os domínios **A** e **J** (além de `.com` e `.net`).
* **Anycast vs. Unicast**: com **Anycast** (sobre **BGP**), o mesmo IP é anunciado por múltiplos servidores distribuídos geograficamente, encaminhando cada pedido para o servidor mais próximo em **hops** (routers).

---

## 3. Registos de Recursos (RR — `RFC 1035`)

Estrutura binária representada como `[domínio] [ttl] [classe=IN] <tipo> <dados>`:

| Tipo | Significado / Uso | Exemplo / Armadilha |
| :--- | :--- | :--- |
| **`SOA`** | *Start of Authority* (único por zona): `MNAME` (master), `RNAME` (email com `.` em vez de `@`), `SERIAL` (`YYYYMMDD...`), `REFRESH`, `RETRY`, `EXPIRE`, `MINIMUM` (TTL) | Coordena transferências de zona e TTL mínimo |
| **`NS`** | Servidores de nomes da zona | Contém sempre **FQDN**, nunca IP |
| **`A` / `AAAA`** | Nome → IPv4 / Nome → IPv6 | `A` é o RR mais comum |
| **`PTR`** | Inverso: domínio invertido → nome | `9.9.9.9.in-addr.arpa IN PTR dns.quad9.net.` |
| **`CNAME`** | Alias (nome → nome) | `www.gmail.com. IN CNAME googlemail.l.google.com.` |
| **`MX`** | Servidores de email com preferência | **Menor valor = maior prioridade** (`0` antes de `10`) |
| **`TXT`** | Texto livre: verificação de posse, **SPF** (servidores autorizados a enviar email), **DKIM** (chaves públicas), **CIRCL `hashlookup`** (validar *well-known files* via `<hash>.dns.hashlookup.circl.lu`) | Em rede interna (ex.: ULO, Ficha 20), vistas separadas podem ocultar `TXT` externos |
| **`CAA`** | *Certification Authority Authorization* — restringe CAs autorizadas a emitir certificados | `dig +short yahoo.com. CAA` → `0 issue "digicert.com"`, `0 issue "globalsign.com"`; Google usa `pki.goog` |
| **`RP` / `SRV`** | Responsável pelo domínio / localização de serviços (SIP, etc.) | — |

---

## 4. Domínio Invertido e Servidores DNS Abertos

* **IPv4 (`in-addr.arpa`)**: octetos invertidos — `192.0.4.15` → `15.4.0.192.in-addr.arpa`.
* **IPv6 (`ip6.arpa`)**: 32 nibbles hexadecimais invertidos — `2001:abcd:e001:1::2` → `2.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.1.0.0.0.1.0.0.e.d.c.b.a.2.0.0.1.ip6.arpa`.
* **Servidores DNS públicos**: **OpenDNS** (`208.67.222.222`/`220.220`), **Cloudflare** (`1.1.1.1` padrão, `1.1.1.2` anti-malware, `1.1.1.3` *family-safe*), **Google** (`8.8.8.8`/`8.8.4.4`), **Quad9** (`9.9.9.9`, `149.112.112.112` — anti-malware, DNSSEC, ECS, DoH/DoT) e **DNS4EU** (`86.54.11.100` não filtrado, `.1` anti-malware, `.12` crianças, `.11`/`.13` spam/ads).

---

## Perguntas de revisão

1. **No contexto do DNS, o que é um servidor secundário de um domínio?**

> [!success]- Ver Resposta
> É um servidor que atua como **réplica do servidor principal (*Master*)**, obtendo e sincronizando periodicamente todos os registos da zona através de transferência de zona (não confundir com servidor de cache).

2. **Dada a saída `0 issue "globalsign.com"` e `0 issue "digicert.com"` de `dig +short yahoo.com. CAA`, o que significa?**

> [!success]- Ver Resposta
> Indica que os certificados digitais do domínio `yahoo.com` apenas podem ser emitidos/assinados pelas autoridades certificadoras **GlobalSign** e **DigiCert**.

3. **Porque existem exatamente 13 domínios de root (`a` a `m.root-servers.net`) e como suportam o tráfego global?**

> [!success]- Ver Resposta
> Historicamente, num pacote UDP de **512 bytes** apenas cabiam 13 endereços IPv4. A escala global é assegurada por **Anycast** (sobre **BGP**), onde múltiplos servidores físicos partilham o mesmo IP e respondem aos clientes mais próximos em *hops*.

---

## Navegação e Notas Relacionadas

| Percurso | Nota | Contexto |
| :--- | :--- | :--- |
| **Anterior** | [[Capítulo 5 - DNS e Certificados Digitais]] | Início do capítulo |
| **Seguinte** | [[Ferramentas Cliente DNS, Ficheiro hosts e Cache DNS]] | `mesmo bloco` |
| **Índice** | [[Capítulo 5 - DNS e Certificados Digitais]] · [[00 ASSI]] | `Bloco 01` |

### Conceitos Relacionados

* [[Governação da Internet - IXPs, Infraestrutura Submarina, DNS e RFCs]] · `SRC · Cap. 1`
* [[WHOIS, DNS, Networking Footprinting e Engenharia Social]] · `COD1 · Cap. 3`
* [[Enumeração SMTP, DNS, FTP, IPsec e VoIP (SIP)]] · `COD1 · Cap. 5`
