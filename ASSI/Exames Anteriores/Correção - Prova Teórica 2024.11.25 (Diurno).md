---
title: Correção - Prova Teórica 2024.11.25 (Diurno)
tipo: exercicio
mestrado: Cibersegurança e Informática Forense
uc: Administração Segura de Sistemas Informáticos
sigla_uc: ASSI
tags:
  - assi
  - exame
  - correcao
  - revisao
aliases:
  - Prova Teórica ASSI 2024.11.25
  - Exame ASSI 2024-25 Diurno
fonte_aula: MCIF_ASSI_D_prova_TEORICA_2024.11.25---V1.pdf
atualizado: 2026-12-05
---

# Correção — Prova Teórica 2024.11.25 (Regime Diurno)

Resolução comentada da **1.ª Prova Escrita (Enunciado A, 2024/25 — Regime Diurno)** com ligações diretas às notas do vault onde cada resposta é fundamentada. **100% da prova cobre os Capítulos 1 a 4** (âmbito exato da 1.ª prova teórica).

> [!NOTE] Estrutura e Cotação
> * **Grupo I (16 valores)**: 16 perguntas de escolha múltipla (`+1.00` certa, `-0.25` errada, `0.00` em branco).
> * **Grupo II (4 valores)**: 2 alíneas de resposta aberta (**WER** e **7-Zip / MOTW**).

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **b)** | **c)** | **d)** | **b)** | **b)** | **a)** | **b)** | **b)** | **c)** | **b)** | **c)** | **b)** | **d)** | **c)** | **a)** | **c)** |

---

## Grupo I — Escolha Múltipla (16 valores)

### 1. Ferramenta para analisar ficheiros *prefetch* no Windows
> [!success]- Ver Resposta
> **Opção correta**: **b) `PECmd`**
> **Resposta**: `PECmd` (Eric Zimmerman) descodifica ficheiros `.pf` de Prefetch. (`USBDeview` analisa USBs e `streams` analisa NTFS ADS).
> * **Nota de referência**: [[Análise Forense e Criação a Pedido do Prefetch]]

### 2. Codificação usada nas chaves `UserAssist` do Registry
> [!success]- Ver Resposta
> **Opção correta**: **c) `ROT13`**
> **Resposta**: Os nomes dos executáveis em `UserAssist` são ofuscados com a cifra de substituição simples **ROT13**.
> * **Nota de referência**: [[Artefacto Forense UserAssist]]

### 3. Nome do ficheiro da base de dados do SRUM
> [!success]- Ver Resposta
> **Opção correta**: **d) `SRUDB.dat`**
> **Resposta**: Base de dados ESE do SRUM (`%WINDIR%\System32\sru\SRUDB.dat`). (`ActivitiesCache.db` é da Activity Timeline).
> * **Nota de referência**: [[System Resource Usage Monitor (SRUM) - Arquitetura e Base ESE]]

### 4. Afirmação correta sobre o Serviço de Pesquisa do Windows (*Windows Search*)
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Utiliza um índice assente numa base de dados (`Windows.edb` / `Windows.db`) para fornecer resultados rápidos de pesquisa de ficheiros, aplicações e definições. Está ativo por predefinição.
> * **Nota de referência**: [[Windows Search]]

### 5. Principal razão para desativar adequadamente hardware / memória persistente no fim de vida (*Decommissioning*)
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Garantir a **proteção de dados sensíveis** através da eliminação segura/sanitização antes do descarte ou reutilização.
> * **Nota de referência**: [[Decommissioning de Equipamentos, Destruição de Papel (P-1 a P-7) e Enquadramento Legal UE]]

### 6. O que é o *Smishing*
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: *Phishing* realizado através de **mensagens de texto (SMS)**.
> * **Nota de referência**: [[Smishing, Estações SMS Blaster (Downgrade 2G) e Quishing (Códigos QR)]]

### 7. Marca temporal `133767081900000000` num ficheiro Windows 11
> [!success]- Ver Resposta
> **Opção correta**: **b) Microsoft Filetime64**
> **Resposta**: Inteiro de **18 dígitos** iniciado por `133...` (intervalos de $100\text{ ns}$ desde `1601-01-01`). Um UNIX Timestamp teria **10 dígitos**.
> * **Nota de referência**: [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]]

### 8. Principal característica da autenticação multifator baseada em TOTP
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Gera palavras-passe únicas (códigos temporários) baseadas no **tempo** e num **segredo partilhado** entre servidor e cliente.
> * **Nota de referência**: [[Autenticação 2FA (Protocolo TOTP RFC 6238) e Passkeys (FIDO2 - WebAuthn e CTAP)]]

### 9. O que é o `CTAP2`
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Um protocolo de autenticação (*Client to Authenticator Protocol 2*, parte do **FIDO2 / Passkeys**) que utiliza **chaves criptográficas** entre o dispositivo cliente e o autenticador.
> * **Nota de referência**: [[Autenticação 2FA (Protocolo TOTP RFC 6238) e Passkeys (FIDO2 - WebAuthn e CTAP)]]

### 10. O que é o `Argon2`
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Um **algoritmo de *hashing* de senhas** (*memory-hard* / *key stretching*, recomendado para armazenamento seguro de passwords).
> * **Nota de referência**: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]]

### 11. Função do YARA
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Ferramenta para **identificar e classificar amostras de malware** (e ficheiros) com base em padrões específicos (strings de texto, hexadecimais, regex e condições).
> * **Nota de referência**: [[YARA - Introdução, Estrutura de Regras, Metadados e Condições]]

### 12. O que são *Alternate Data Streams (ADS)*
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: **Fluxos de dados ocultos** (no sistema de ficheiros NTFS) que permitem associar dados adicionais a um ficheiro sem alterar o seu conteúdo principal.
> * **Nota de referência**: [[Alternate Data Streams (ADS) no NTFS - Arquitetura, Manipulação em CMD e PowerShell]]

### 13. Principal função dos ficheiros `EVTX`
> [!success]- Ver Resposta
> **Opção correta**: **d)**
> **Resposta**: Guardar os **registos de eventos** gerados pelo sistema operativo e pelas aplicações (*Windows Event Log*).
> * **Nota de referência**: [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]]

### 14. Função do comando `wevtutil` no Windows
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Ferramenta de linha de comandos para **gerir registos de eventos do Windows**, permitindo operações como listar, consultar, arquivar, limpar e exportar eventos.
> * **Nota de referência**: [[Ferramentas Nativas e CLI para EVTX (WEVTUtil, psloglist e PowerShell)]]

### 15. O que são regras `SIGMA`
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Regras de deteção de ameaças baseadas em linguagem própria (YAML genérico) para **análise de logs**.
> * **Nota de referência**: [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]

### 16. Principal finalidade do `Sysmon` da Sysinternals
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Fornecer **registos detalhados em formato EVTX** (criação de processos com hashes, ligações de rede, alterações de ficheiros/Registry) para monitorizar e detetar comportamentos maliciosos no sistema.
> * **Nota de referência**: [[Monitorização Avançada com Sysmon (Sysinternals)]]

---

## Grupo II — Desenvolvimento (4 valores)

### a) Como é que os dados recolhidos pelo *Windows Error Reporting (WER)* podem ser utilizados para identificar e corrigir problemas em aplicações? Justifique.
> [!success]- Ver Tópicos de Resposta
> * Sempre que uma aplicação falha (*crash* ou bloqueio), o WER recolhe automaticamente **metadados técnicos** (nome/versão da aplicação, módulo em falha, código de exceção, versão do SO) e, quando configurado, ***memory dumps* (`.dmp`)** com o estado da memória/pilha no instante do erro.
> * Estes relatórios (ficheiros `.wer` e dumps) podem ser analisados localmente por administradores/programadores ou enviados à Microsoft/fabricantes, permitindo **reproduzir o defeito, localizar a função/módulo causador do erro, priorizar os problemas mais frequentes e desenvolver correções (*patches*)**.
> * **Nota de referência**: [[Memory Dumps (.dmp) e Windows Error Reporting (WER)]]

### b) Por omissão, o 7-Zip para Windows não propaga o *"Mark of the Web"*. O que significa e quais os eventuais perigos? Justifique.
> [!success]- Ver Tópicos de Resposta
> * **Significado**: Quando um ficheiro compactado (ex.: `.zip`, `.7z`, `.iso`) é descarregado da Internet, o Windows anexa-lhe a ADS `Zone.Identifier` (*Mark of the Web* — MOTW) indicando origem externa (`ZoneId=3`). Ao extrair o conteúdo com o **7-Zip** (na configuração por omissão), essa marca **não é copiada para os ficheiros extraídos**.
> * **Perigos**: Os ficheiros extraídos passam a ser tratados pelo Windows como se fossem **locais e confiáveis**, contornando mecanismos defensivos críticos como o **Microsoft Defender SmartScreen**, a **Vista Protegida (*Protected View*)** do Office e o bloqueio automático de macros provenientes da Internet — facilitando a execução silenciosa de malware entregue em arquivos compactados.
> * **Notas de referência**: [[Exceções à MOTW (Ficheiros Compactados, 7-Zip, certutil LOLBin) e Microsoft Defender SmartScreen]] · [[Mark of the Web (MOTW) e Zone.Identifier - Formato, Zonas URLZONE e Verbosidade dos Browsers]]

---

## Navegação

* [[00 ASSI]] · [[Correção - Exame Normal 2024.01.12 (D+PL)]] · [[Correção - Prova Teórica 2024.12.14 (Pós-Laboral)]]
