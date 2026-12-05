---
title: Correção - Prova Teórica 2023.11.22 (Diurno)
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
  - Prova Teórica ASSI 2023.11.22
  - Exame ASSI 2023-24 Diurno
fonte_aula: MCIF_ASSI_D_prova_TEORICA_2023.11.22---V1.pdf
atualizado: 2026-12-05
---

# Correção — Prova Teórica 2023.11.22 (Regime Diurno)

Resolução comentada da **1.ª Prova Escrita (Enunciado A, 2023/24 — Regime Diurno)** com ligações diretas às notas do vault onde cada resposta é fundamentada.

> [!NOTE] Estrutura e Cotação
> * **Grupo I (15 valores)**: 15 perguntas de escolha múltipla (`+1.00` certa, `-0.25` errada, `0.00` em branco).
> * **Grupo II (5 valores)**: 3 alíneas de resposta aberta sobre o **Windows Registry**.
> * **Aviso de Âmbito**: As questões `14` e `15` pertencem ao **Capítulo 5 (DNS)** (avaliado em Época Normal no ano atual).

> [!success]- Chave de Respostas Rápida (Grupo I)
> | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
> | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
> | **b)** | **d)** | **b)** | **a)** | **c)** | **a)** | **d)** | **d)** | **d)** | **a)** | **b)** | **b)** | **a)** | **d)** | **b)** |

---

## Grupo I — Escolha Múltipla (15 valores)

### 1. Gestão de passwords para funcionários
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Recorrer a um gestor de passwords (e.g., KeePass, 1Password, BitWarden) para todas as passwords.
> * Reutilizar uma única password (a) ou derivá-la do nome do serviço (c) são más práticas clássicas.
> * **Nota de referência**: [[Gestores de Passwords (Cloud vs KeePassXC), KeeShare e Copy-Paste Hijacking]]

### 2. Aplicação UWP
> [!success]- Ver Resposta
> **Opção correta**: **d) Todas as anteriores**
> **Resposta**: É um tipo particular de aplicação Windows (a), significa *Universal Windows Platform* (b) e executa numa *sandbox* para proteção da aplicação e do sistema (c).
> * **Nota de referência**: [[Aplicações UWP (Universal Windows Platform) - Visão Geral]]

### 3. SQLite3 e Extended Storage Engine (ESE)
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Sistemas de bases de dados (empregues em artefactos como *Windows Search*, *SRUM* e *Activity Timeline*).
> * **Notas de referência**: [[System Resource Usage Monitor (SRUM) - Arquitetura e Base ESE]] · [[Windows Activity Timeline - Arquitetura e Base SQLite]] · [[Windows Search]]

### 4. Designação *hive*
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Está associado ao Windows Registry (ficheiros físicos que compõem as árvores lógicas do Registry).
> * **Nota de referência**: [[Estrutura e Hives do Windows Registry]]

### 5. Elemento `WOW6432NODE` do Registry
> [!success]- Ver Resposta
> **Opção correta**: **c)**
> **Resposta**: Existe em sistemas de **64 bits** para dar suporte (redirecionamento de chaves) a aplicações de **32 bits**.
> * **Nota de referência**: [[Arquitetura 32 vs 64 bits no Registry e Executáveis (WOW6432Node)]]

### 6. Marca temporal `1694323298` no Windows 11
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: **UNIX TIMESTAMP (Epoch Time)** — inteiro de **10 dígitos** (segundos desde `1970-01-01`). Um `FILETIME64` teria **18 dígitos** e `ISO 8601` seria texto legível.
> * **Nota de referência**: [[Timestamps e Épocas Temporais (UNIX Epoch vs. Windows FILETIME)]]

### 7. O que é o `ShellBags`
> [!success]- Ver Resposta
> **Opção correta**: **d)**
> **Resposta**: Um artefacto forense associado ao **Windows Explorer** (guarda preferências visuais de pastas no hive `USRCLASS.DAT`).
> * **Nota de referência**: [[Artefacto Forense ShellBags]]

### 8. Serviço Background Activity Moderator (BAM)
> [!success]- Ver Resposta
> **Opção correta**: **d) Todas as outras opções**
> **Resposta**: É um artefacto forense do Windows (a), regista dados referentes à execução de aplicações (b) e guarda informação no Windows Registry indexada pelo **SID** do utilizador (c).
> * **Nota de referência**: [[Artefactos Forenses de Execução e Persistência no Registry]]

### 9. Entropia calculada com `ent`: `7.983401 bits per byte`
> [!success]- Ver Resposta
> **Opção correta**: **d) Todas as outras opções**
> **Resposta**: O máximo teórico é `8 bits/byte`, pelo que `7.98` representa **elevada entropia** (c), típica de ficheiros **compactados** (a) ou **cifrados** (b).
> * **Nota de referência**: [[Entropia de Passwords e Entropia de Ficheiros (ent e Detect It Easy)]]

### 10. Regra YARA compilada
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Uma regra YARA compilada (`yarac`) executa usualmente de forma **mais rápida** do que uma regra não compilada. Regras não compiladas também funcionam e varrem o ficheiro inteiro (b e c são falsas).
> * **Nota de referência**: [[Execução e Compilação no YARA (yara e yarac), Casos Reais (UPX, WannaCry) e LLMs]]

### 11. Principal função do Windows Event Log
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Registar eventos e atividades do sistema operativo e das aplicações.
> * **Nota de referência**: [[Windows Event Log - Arquitetura, Retenção e Event IDs Críticos]]

### 12. Comando Sysinternals `psloglist -i 1001 application`
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Lista, a partir do log `application`, todas as entradas cujo Event ID (`-i`) é `1001`.
> * **Nota de referência**: [[Ferramentas Nativas e CLI para EVTX (WEVTUtil, psloglist e PowerShell)]]

### 13. Aplicação das "SIGMA rules"
> [!success]- Ver Resposta
> **Opção correta**: **a)**
> **Resposta**: Na procura e análise de padrões (deteção de ameaças) existentes em **logs**.
> * **Nota de referência**: [[Threat Hunting em EVTX - Regras SIGMA, APT-Hunter, Chainsaw e Hayabusa]]

### 14. DNS Over HTTPS (DoH) *(Cap. 5)*
> [!success]- Ver Resposta
> **Opção correta**: **d) Nenhuma das anteriores**
> **Resposta**: Não garante privacidade total porque o servidor DoH de destino continua a conhecer os pedidos (a falsa); cifra e autentica o canal sobre HTTPS/TLS mitigando MITM tradicional (b falsa); exige **mais** recursos que o DNS sobre UDP (c falsa).
> * **Nota de referência**: [[Segurança e Privacidade no DNS (DNSSEC, DoT e DoH)]]

### 15. Servidor secundário no DNS *(Cap. 5)*
> [!success]- Ver Resposta
> **Opção correta**: **b)**
> **Resposta**: Um computador que atua como réplica do servidor principal (*primary*), copiando periodicamente o conteúdo da zona (transferência de zona). A opção (a) descreve o servidor principal e a (c) um servidor de cache.
> * **Nota de referência**: [[Arquitetura DNS, Root Servers, Registos e Domínio Invertido]]

---

## Grupo II — Desenvolvimento (5 valores)

### a) Cite três funcionalidades da aplicação Registry Editor (`regedit.exe`)
> [!success]- Ver Tópicos de Resposta
> Qualquer conjunto de três funcionalidades válidas:
> * **Visualizar / navegar** na estrutura hierárquica de chaves, subchaves e valores do Registry.
> * **Criar, editar ou eliminar** chaves e valores (respeitando tipos de dados como `REG_SZ`, `REG_DWORD`, `REG_BINARY`, etc.).
> * **Pesquisar** chaves, nomes de valores ou dados em todo o Registry.
> * **Exportar e importar** ramos do Registry (em formato `.reg` ou ficheiro binário de hive).
> * **Carregar/descarregar hives offline** (*Load Hive*) ou gerir permissões (*ACLs*) de chaves.
> * **Nota de referência**: [[Ferramentas de Análise e Extração do Registry]]

### b) O Windows Registry é considerado uma base de dados hierárquica. Porquê?
> [!success]- Ver Tópicos de Resposta
> * Está organizado numa **estrutura em árvore** (semelhante a um sistema de ficheiros com pastas e subpastas).
> * Parte de **chaves raiz** (*Root Keys*, ex.: `HKLM`, `HKCU`, `HKU`, `HKCR`, `HKCC`), que se ramificam em **chaves** e **subchaves** sucessivas até aos **valores** (pares nome-tipo-dados) que armazenam as configurações.
> * **Nota de referência**: [[Estrutura e Hives do Windows Registry]]

### c) Fisicamente, o Windows Registry está associado a um só ficheiro? Justifique convenientemente.
> [!success]- Ver Tópicos de Resposta
> * **Não.** Embora logicamente apareça unificado numa única árvore no `regedit`, fisicamente o Registry está **fragmentado em múltiplos ficheiros independentes chamados *hives***.
> * Exemplos de *hives* de sistema (em `%SystemRoot%\System32\config\`): `SYSTEM`, `SOFTWARE`, `SAM`, `SECURITY`, `DEFAULT`.
> * Exemplos de *hives* por utilizador: `NTUSER.DAT` (na pasta de perfil do utilizador) e `USRCLASS.DAT` (em `AppData\Local\Microsoft\Windows`), além de ficheiros de transação/log (`.LOG1`, `.LOG2`) e chaves voláteis criadas apenas em RAM no arranque (como `HARDWARE`).
> * **Nota de referência**: [[Estrutura e Hives do Windows Registry]]

---

## Navegação

* [[00 ASSI]] · [[Correção - Prova Teórica 2023.12.15 (Pós-Laboral)]] · [[Correção - Exame Normal 2024.01.12 (D+PL)]]
