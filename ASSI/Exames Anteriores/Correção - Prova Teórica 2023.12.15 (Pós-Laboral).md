---
title: Correção - Prova Teórica 2023.12.15 (Pós-Laboral)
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
  - Prova Teórica ASSI 2023.12.15
  - Exame ASSI 2023-24 Pós-Laboral
fonte_aula: MCIF_ASSI_PL_prova_TEORICA_2023.12.15---V1.pdf
atualizado: 2026-12-05
---

# Correção — Prova Teórica 2023.12.15 (Regime Pós-Laboral)

Resolução comentada da **1.ª Prova Escrita (Enunciado B, 2023/24 — Regime Pós-Laboral)** com ligações diretas às notas do vault onde cada resposta é fundamentada.

> [!NOTE] Estrutura e Cotação
> * **Grupo I (15 valores)**: 15 perguntas de escolha múltipla (`+1.00` certa, `-0.25` errada, `0.00` em branco).
> * **Grupo II (5 valores)**: 3 alíneas de resposta aberta sobre **DNS (`nslookup` e Root Servers)** *(Cap. 5 — Época Normal no ano atual)*.
> * **Aviso de Âmbito**: A questão `14` e o **Grupo II** pertencem ao **Capítulo 5 (DNS)**.

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **c)** | **a)** | **d)** | **b)** | **d)** | **d)** | **d)** | **c)** | **a)** | **d)** | **a)** | **c)** | **a)** | **d)** | **c)** |

---

## Grupo I — Escolha Múltipla (15 valores)

### 1. Boas práticas de armazenamento de credenciais num serviço web
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Empregar uma função de *hashing* robusta e **computacionalmente ineficiente** (*key stretching*, ex.: Argon2, bcrypt, PBKDF2) acrescida de ***salt***, armazenando o resultado do *hash* (nunca cifragem reversível).
> * **Nota de referência**: [[Armazenamento Seguro de Passwords (Salting e Key Stretching) e Casos RockYou e LastPass]]

### 2. Ficheiros `Windows.edb`, `Windows.db`, `Windows-gather.db` e `Windows-usn.db`
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Estão associados ao serviço de indexação de ficheiros **Windows Search (`WSearch`)**.
> * **Nota de referência**: [[Windows Search]]

### 3. Utilitário `reg` no Windows
> [!success]- Ver Resposta
> **Opção correta**: **d) Todas as outras**
> **Resposta**: Permite obter valores de chaves (`reg query`), é um utilitário CLI executado em consola (`cmd.exe`) e permite exportar chaves e valores em formato `.reg` (`reg export`).
> * **Nota de referência**: [[Ferramentas de Análise e Extração do Registry]]

### 4. Termo `WOW6432NODE`
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Está associado ao **Windows Registry** (redirecionamento de aplicações 32 bits em sistemas 64 bits).
> * **Nota de referência**: [[Arquitetura 32 vs 64 bits no Registry e Executáveis (WOW6432Node)]]

### 5. Windows Shadow Copy Service
> [!success]- Ver Resposta
> **Opção correta**: **d) Todas as outras**
> **Resposta**: É também conhecido por **VSS** (a), pode ser gerido via **`vssadmin`** (b) e é usado para criar **pontos de restauro** / snapshots do sistema (c).
> * **Notas de referência**: [[Volume Shadow Service (VSS) - Arquitetura e Funcionamento]] · [[Gestão e Manipulação de VSS (CLI, PowerShell e Permissões)]]

### 6. Protocolo TOTP (*Time-based One-Time Password*)
> [!success]- Ver Resposta
> **Opção correta**: **d) Todas as outras opções**
> **Resposta**: Servidor e cliente partilham uma chave secreta (a), o relógio deve estar sincronizado (b) e recomenda-se guardar códigos de recuperação caso se perca o dispositivo (c).
> * **Nota de referência**: [[Autenticação 2FA (Protocolo TOTP RFC 6238) e Passkeys (FIDO2 - WebAuthn e CTAP)]]

### 7. Entropia calculada com `ent`: `4.546874 bits per byte`
> [!success]- Ver Resposta
> **Opção correta**: **d) Nenhuma das outras**
> **Resposta**: `4.55 bits/byte` é uma entropia **média/moderada** (típica de texto simples), **não** elevada (~`7.5–8.0`), pelo que não aponta para um ficheiro compactado nem cifrado.
> * **Nota de referência**: [[Entropia de Passwords e Entropia de Ficheiros (ent e Detect It Easy)]]

### 8. Utilitário LOKI
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Executa um conjunto de regras YARA (entre outros indicadores de comprometimento) nas diretorias configuradas. Não serve para criar nem compilar regras YARA (isso é do `yarac`).
> * **Nota de referência**: [[Scanner de IOCs LOKI (Versão Python) - Métodos de Deteção e Configuração]]

### 9. Leitura de regra YARA (`$magic_bytes = { 4D 5A }` e `$section_text`)
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: A condição `($magic_bytes at 0 and $section_text)` exige a sequência de **bytes** `4D 5A` (`MZ`) na posição `0` (início do ficheiro) **e** a string `"This program cannot be run in DOS mode."` em qualquer posição. (As opções b e c confundem bytes hexadecimais com a string literal `"4D5A"` e ignoram `at 0`.)
> * **Notas de referência**: [[YARA - Introdução, Estrutura de Regras, Metadados e Condições]] · [[YARA - Tipos de Strings, Modificadores, Formato Hexadecimal, Base64 e Regex]]

### 10. Principal função da ferramenta `wevtutil`
> [!success]- Ver Resposta
> **Opção correta**: **d)**
> **Resposta**: Gerir configurações e exportar/importar/listar/limpar registos de eventos do Windows (*Windows Event Log*).
> * **Nota de referência**: [[Ferramentas Nativas e CLI para EVTX (WEVTUtil, psloglist e PowerShell)]]

### 11. Linha de comando para listar eventos ID `1001` do log `application`
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: `psloglist -i 1001 application` (`-i` filtra por Event ID).
> * **Nota de referência**: [[Ferramentas Nativas e CLI para EVTX (WEVTUtil, psloglist e PowerShell)]]

### 12. Utilitário *Timeline Explorer*
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Serve para carregar, filtrar e analisar ficheiros CSV do tipo *timeline* (com marcadores temporais na 1.ª coluna), muito usado com as ferramentas de Eric Zimmerman.
> * **Nota de referência**: [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]

### 13. O que é *SIM hijacking*
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Quando um atacante consegue redirecionar maliciosamente as comunicações (chamadas e SMS) de um número de telemóvel para um cartão SIM sob o seu controlo.
> * **Nota de referência**: [[Falhas de Autenticação por SMS - Protocolo SS7, SIM-Jacking, Vishing e StingRay]]

### 14. DNS Over TLS (DoT) *(Cap. 5)*
> [!success]- Ver Resposta
> **Opção correta**: **d) Nenhuma das anteriores**
> **Resposta**: Oferece segurança equivalente ao DoH (ambos usam TLS, a falsa), exige **mais** recursos que DNS sobre UDP (b falsa) e usa TCP+TLS pelo que **não** está sujeito a *IP Spoofing* como o UDP (c falsa).
> * **Nota de referência**: [[Segurança e Privacidade no DNS (DNSSEC, DoT e DoH)]]

### 15. Artefacto Windows associável a uma sessão de utilizador
> [!success]- Ver Resposta
> **Opção correta**: **c) JumpLists**
> **Resposta**: As **Jump Lists** residem no perfil de cada utilizador (`%APPDATA%`), permitindo atribuir atividade à conta. Tanto o **Prefetch** como a **ShimCache** são artefactos globais de sistema e não identificam o utilizador.
> * **Notas de referência**: [[Jump Lists - Arquitetura, AppIDs e Carving]] · [[Taxonomia dos Artefactos de Execução no Windows]]

---

## Grupo II — Desenvolvimento (5 valores) *(Cap. 5 — DNS)*

### a) No comando `nslookup -type=NS . 8.8.4.4`, qual foi o servidor DNS empregue? Justifique.
> [!success]- Ver Tópicos de Resposta
> * Foi o servidor **`8.8.4.4`** (`google-public-dns-b.google.com`, DNS público da Google).
> * **Justificação**: Foi especificado explicitamente como último argumento do comando `nslookup` e confirmado no cabeçalho da saída (`Server: google-public-dns-b.google.com` / `Address: 8.8.4.4`).
> * **Nota de referência**: [[Ferramentas Cliente DNS, Ficheiro hosts e Cache DNS]]

### b) Comente: *"O DNS é um dos serviços que simplesmente não pode ser bloqueado numa rede que visa o acesso à internet dos utilizadores."*
> [!success]- Ver Tópicos de Resposta
> * Sem resolução DNS, as aplicações (browsers, email, atualizações, APIs) não conseguem traduzir nomes de domínio em endereços IP, inviabilizando praticamente toda a navegação na Internet.
> * **Implicação de segurança**: Precisamente por ter de permanecer permitido (muitas vezes sem inspeção profunda), o DNS torna-se um vetor privilegiado para atacantes e malware (ex.: comunicação C2, *DNS tunneling* e exfiltração de dados).
> * **Nota de referência**: [[Ataques ao DNS e Abuso por Malware]]

### c) Porque existem tantos servidores de *root*? Justifique convenientemente.
> [!success]- Ver Tópicos de Resposta
> * Existem **13 identificadores lógicos** (`a.root-servers.net` a `m.root-servers.net`, limitados historicamente pelo tamanho de 512 bytes de um pacote DNS em UDP) replicados em **centenas/milhares de instâncias físicas** distribuídas globalmente via **Anycast**.
> * **Razões**: garantir **alta disponibilidade e redundância** (evitar ponto único de falha na Internet), **distribuição de carga** (*load balancing*), **baixa latência** (encaminhando o pedido para a réplica geograficamente mais próxima) e **resiliência a ataques DDoS**.
> * **Nota de referência**: [[Arquitetura DNS, Root Servers, Registos e Domínio Invertido]]

---

## Navegação

* [[00 ASSI]] · [[Correção - Prova Teórica 2023.11.22 (Diurno)]] · [[Correção - Exame Normal 2024.01.12 (D+PL)]]
